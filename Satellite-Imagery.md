# Satellite Imagery

Satellite imagery helps you put stops in the right place: which side of the road the
pole is on, and where the bus actually pulls in. Pick a layer from the layers button in
the top right of the map.

| Layer | Needs setup? |
| --- | --- |
| **Esri World Imagery** | No, always available. |
| **Mapbox Satellite** | Yes, a free Mapbox token (see below). |

Both providers allow their imagery to be traced into OpenStreetMap.

## How it behaves

- Imagery only shows from **zoom 17** upwards. Further out you see the normal OSM map,
  so the overview stays readable.
- Your choice of layer is remembered next time you open Relatify.
- When you upload, the changeset records which imagery you used (`imagery_used`), as
  OSM asks.

Imagery can be a few years old and slightly offset. If it disagrees with what you know
is on the ground, trust the ground.

## Setting up Mapbox Satellite

Mapbox is often sharper or more recent than Esri, so it's worth having both to compare.
It needs a token from your own Mapbox account. The tokens built into iD and JOSM can't
be reused.

1. Sign up for a free account at [mapbox.com](https://www.mapbox.com).
2. Go to **Tokens** in your account and click **Create a token**.
3. Leave the default public scopes as they are.
4. Under **URL restrictions**, add the address you open Relatify at (for example
   `https://relatify.example.org`). Every visitor's browser is sent the token, so this
   stops anyone else using it on their own site.
5. Create the token and copy it. It starts with `pk.`.
6. Add it to your `.env` file and restart Relatify:

   ```
   MAPBOX_TOKEN=pk.your-token-here
   ```

**Mapbox Satellite** then appears in the layers list. Leave `MAPBOX_TOKEN` empty to
hide it again.

Mapbox includes a free monthly allowance of tiles, which is plenty for a personal or
small shared server. Check [Mapbox pricing](https://www.mapbox.com/pricing) if you
expect heavy use.

Never use a secret token (starting `sk.`) here.

See also: [Stop Location & Area](Stop-Location-and-Area).
