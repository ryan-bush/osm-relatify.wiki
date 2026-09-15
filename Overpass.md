# Overpass

[Overpass API](https://wiki.openstreetmap.org/wiki/Overpass_API) is where Relatify
gets everything about the map around a route: the roads (ways) a route can run over,
existing bus stops, stop positions and `stop_area` relations nearby, and which nodes
are tagged `highway=turning_circle`. It is **not** where the relation itself comes
from - the route's own tags and membership are read straight from the OSM API, so a
`404 Relation not found` is an OSM API problem, not an Overpass one.

Panning the map doesn't re-download everything: the visible area is split into a grid
(`DOWNLOAD_RELATION_GRID_SIZE`, roughly 1 km per cell) and only the cells you haven't
already fetched are queried, so a long route is built up incrementally rather than in
one very large request.

## Limitations

- **Regional extracts answer successfully with nothing.** An instance built from a
  country or regional extract (`overpass.osm.ch`, `overpass.osm.jp`, and similar)
  doesn't error outside its own coverage - it just returns an empty result, which
  looks exactly like "there's genuinely no data here." Only **worldwide** instances
  belong in the configured list.
- **A stale instance doesn't fail either.** One that has fallen behind live OSM
  answers every query successfully, just from an old snapshot. Editing from data like
  that would make the app think a stop or `stop_area` added since is still missing,
  and offer to recreate it - or miss a relation member someone else added. Two of the
  mirrors this fork used to default to, `overpass.kumi.systems` and
  `overpass.private.coffee`, both sat on the same snapshot from 2026-06-01 through
  September 2026 without ever returning an error. See
  [Refusing stale data](#refusing-stale-data) below for how this is now caught instead
  of silently trusted.
- **Not every instance can serve `out meta`.** Splitting a way that belongs to other
  relations needs the `@version` Overpass hands back for those relations, which OSM's
  API requires to accept the resulting edit. An instance built without metadata can't
  provide it. This is why the Britain & Ireland instance
  (`overpass.atownsend.org.uk`) isn't in the default list - it also happens to be
  reachable over IPv6 only, which rules it out on IPv4-only hosts as well.
- **Even a healthy instance lags live OSM** by anywhere from seconds to a couple of
  minutes. A stop, way or relation you just uploaded may not reappear immediately if
  you reload straight after.
- **Very large queries can time out or get truncated**, the same as with any Overpass
  instance. The relation query is capped at Overpass's own `[timeout:180]`, sent with
  a 360-second client-side timeout; lookups of existing parents/stop areas use a
  60-second Overpass timeout. Starting a **brand-new** relation is additionally capped
  to 256 grid cells of visible map - past that, the app asks you to zoom in rather
  than risk a query too big to answer at all (panning still downloads more as you go,
  once you've started).
- **Public instances are shared infrastructure.** Rate limiting and overload are
  normal, especially on the default main instance at busy times - this is exactly what
  the mirror list and retry logic below exist to absorb.

## Configuring mirrors

Two environment variables control this:

| Variable | Purpose | Default |
| --- | --- | --- |
| `OVERPASS_API_INTERPRETER` | Comma-separated Overpass endpoints, tried in order. | `https://overpass-api.de/api/interpreter,https://maps.mail.ru/osm/tools/overpass/api/interpreter` |
| `OVERPASS_API_ATTEMPTS` | Attempts on one endpoint before moving to the next. | `2` |

The default pair is deliberate: `overpass-api.de` is the main public instance, and
`maps.mail.ru`'s Overpass mirror was measured at only about a minute behind while
still covering the whole world, so it stands in when the main instance is overloaded.

If you'd rather point at something else, pick a **worldwide** instance from the
[wiki's public instance list](https://wiki.openstreetmap.org/wiki/Overpass_API#Public_Overpass_API_instances),
or run a dedicated one for heavy use. List as many as you like, comma-separated -
they're tried strictly in the order given.

## Refusing stale data

A third variable guards against the "answers fine, just wrong" failure mode above:

| Variable | Purpose | Default |
| --- | --- | --- |
| `OVERPASS_MAX_DATA_AGE` | How far behind live OSM a reply may be before it's refused. | `3600` seconds (1 hour); `0` disables the check |

Every Overpass reply says how current its data is - `timestamp_osm_base` in a JSON
reply, `osm_base` on the `<meta>` element in XML. Relatify reads that stamp; if it's
older than `OVERPASS_MAX_DATA_AGE`, the reply is treated as unusable and the app moves
on to the next configured mirror rather than trusting it. An hour is generous - a
healthy instance is normally seconds to a couple of minutes behind - so this should
essentially never trigger against a working mirror; it exists for exactly the
six-week-stale scenario mentioned above.

## How the retry and fallback logic works

For each configured URL, in order, the app makes up to `OVERPASS_API_ATTEMPTS`
attempts, waiting longer between each (1 s, 2 s, 4 s, …). Within one attempt:

1. **A network-level failure** (connection refused, DNS failure, TLS error, timeout)
   - retried, then the next mirror if attempts on this one run out.
2. **HTTP 429, 502, 503 or 504** - treated the same as a network failure: Overpass
   returns these for rate limiting, gateway timeouts and general overload, and they're
   almost always transient.
3. **HTTP 200, but the payload itself reports a failure** - retried exactly like the
   above. Overpass sometimes answers with success at the HTTP level while the *body*
   says otherwise: an HTML error page (typically when the instance is too busy to even
   start the query), or valid JSON/XML that stopped partway through and left a
   `remark` describing why. Two real examples this app recognises:
   - `runtime error: open64: 0 Success /osm3s_osm_base
     Dispatcher_Client::request_read_and_idx::timeout. The server is probably too busy
     to handle your request.` - an HTML page from an overloaded instance.
   - `runtime error: Query timed out in "recurse" at line 1` - a `remark` in an
     otherwise well-formed reply, meaning Overpass gave up partway through and handed
     back only whatever it had collected. Without this check, that partial reply would
     silently look like "an area with nothing in it" instead of an error.
   A harmless remark (e.g. `"considered 3 areas"`) is left alone - only one containing
   the word "error" counts as a failure.
4. **The reply is fresh data** - checked against `OVERPASS_MAX_DATA_AGE` as above. Too
   old, and the app gives up on this mirror entirely for this query (there's no point
   waiting and asking the same stale instance again) and moves to the next one.
5. **Any other status code** (e.g. 400, 401, 403, or a 500 outside the retry set) is
   treated as a hard failure: it's raised immediately, without retrying and without
   falling back to another mirror. A status like this usually means something
   structural - a malformed query or an authentication problem - that trying a
   different server won't fix.

If every mirror is exhausted this way, the app raises one of the two errors described
next.

## Errors you might see, and how to fix them

**"Overpass API is currently unavailable, please try again later"** *(HTTP 503)*
Every configured mirror failed every attempt - unreachable, rate-limited, overloaded,
or answering 200-with-an-error. The browser console shows `POST /query 503` with this
text as the response body (and the app's own message box shows it as
"❌ Relation load failed - 503"). The *actual* reason for each failed attempt is only
in the server's own console, as `[OVERPASS] ⚠️ ...` lines - one per attempt, saying
whether that mirror was unreachable, returned a bad status, or answered with an error
page.
*Fix:* wait a bit and retry, since busy public instances usually recover. If this
happens often, add more mirrors to `OVERPASS_API_INTERPRETER` so there's somewhere
else to fall back to, raise `OVERPASS_API_ATTEMPTS` if a particular instance is
usually fine but flaky, or run a dedicated instance for heavy use.

**"Every Overpass instance is out of date - the closest, `<url>`, is `<n>` minutes/hours/days
behind. Editing from data that old would recreate stops that already exist, so please
try again later."** *(HTTP 503)*
At least one mirror answered normally, but every one that did was older than
`OVERPASS_MAX_DATA_AGE`.
*Fix:* wait for the named instance (or another in your list) to catch up; add a mirror
that isn't affected; or, only if you deliberately want to accept the risk described
above, set `OVERPASS_MAX_DATA_AGE=0` to turn the check off.

**A bare `POST /query 500 (Internal Server Error)` with no useful message**
A mirror answered with a status code outside the retry set - its own `500`, or a `400`
because the query itself was malformed. This path is raised immediately rather than
retried or wrapped in a friendly message, so the browser gets a generic, unhelpful
error.
*Fix:* check the server's own console for the traceback and the `[OVERPASS] ⚠️` lines