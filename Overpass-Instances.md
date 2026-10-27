# Overpass Instances

All the map data Relatify shows (roads, stops, stop areas) comes from an
[Overpass](https://wiki.openstreetmap.org/wiki/Overpass_API) server. There are several
to choose from. Public ones are free but shared with everyone, so they're sometimes
busy. Keyed ones need a free sign-up but are used by fewer people, so they're usually
quicker.

For how Overpass is used, its limits, and the errors it can give, see
[Overpass](Overpass).

## The instances

| Instance | Type | Setting |
| --- | --- | --- |
| [overpass-api.de](https://overpass-api.de) | Public, the main one | On by default |
| [maps.mail.ru](https://maps.mail.ru/osm/tools/overpass/) | Public, backup | On by default |
| [NextGIS](https://overpass.nextgis.com) | Keyed | `OVERPASS_NEXTGIS_KEY` |
| [FairwayMapper](https://www.fairwaymapper.com) | Keyed, free for OSM contributors | `OVERPASS_FAIRWAYMAPPER_KEY` |

Keyed instances are only used once their key is set, and they're tried **before** the
public ones.

## Adding a key

Put the key in your `.env` file and restart Relatify.

**NextGIS** gives you a personal URL like
`https://overpass.nextgis.com/my-abc123/api/interpreter`. The key is the part after
`my-`:

```
OVERPASS_NEXTGIS_KEY=abc123
```

**FairwayMapper** hands out free keys to OSM contributors on its
[website](https://www.fairwaymapper.com):

```
OVERPASS_FAIRWAYMAPPER_KEY=your-key-here
```

If a key is wrong or has been revoked, Relatify skips that instance and moves on to the
next one.

## Choosing an instance in the app

When more than one instance is set up, a picker appears in the top bar:

- **Overpass: automatic** (the default) tries each instance in turn: keyed first, then
  the public ones. If one is busy or out of date, the next is used.
- **Picking one instance** uses only that one, with no fallback. Handy for checking
  whether a problem is down to a particular server.

The choice is remembered in your browser and applies from the next download. What's
already on the map stays as it is.

## Using other public instances

To change the public list, set `OVERPASS_API_INTERPRETER` to a comma-separated list of
URLs. Only use instances that cover the **whole world** and are kept up to date. See
[Overpass](Overpass#limitations) for why.
