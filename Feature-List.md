# Feature List

Everything Relatify can do, and where each feature came from. **Original** means it was
in the [original project](https://github.com/Zaczero/osm-relatify) by Kamil Monicz. A
version number means this fork added it in that
[release](https://github.com/ryan-bush/osm-relatify/releases).

- [Features](#features)
- [In progress](#in-progress)
- [Planned](#planned)

## Features

### Routes

| Feature | Added in |
| --- | --- |
| Load a route relation by id or OSM URL | Original |
| Click ways to add them to the route or take them out | Original |
| Route worked out from a start way to an end way through the chosen ways | Original |
| Bus and tram routes tagged `public_transport:version=2` | Original |
| One-way roads and roundabouts | Original |
| Right-hand traffic | Original |
| U-turns at a `highway=turning_circle` | Original |
| Circular routes (`roundtrip=yes`) | Original |
| Left-hand traffic | 1.0.0 |
| Creating new route relations from scratch - see [New Relations](New-Relations) | 1.0.0 |
| U-turns where OSM has no turning circle - see [U-Turns Without a Turning Circle](U%E2%80%90Turns-Without-a-Turning-Circle) | 1.0.0 |
| Detours added for member ways the route skipped, and loops driven for nothing cut out | 1.0.0 |
| Loops driven the right way round for the side traffic keeps to, with per-road direction overrides | 1.1.0 |
| A circular route's first stop only repeated at the end when the route really comes back to it | 1.2.0 |
| The bus turns around where the route says it did | 1.2.0 |
| Routes through parking aisles | 1.2.0 |
| Routes onto private roads | 1.3.0 |
| Starting a new route as a copy of an existing one | 1.3.0 |
| Reordering stops, serving a stop twice, and pick-up or set-down only stops | 1.4.0 |

### Stops

| Feature | Added in |
| --- | --- |
| Platforms and stop positions found along the route and given their roles | Original |
| `ref` and `local_ref` on stops | Original |
| Existing `public_transport=stop_area` relations read | Original |
| Adding new bus stops from the map | 1.0.0 |
| Stop positions placed on the road for new and existing stops, one for each side of the road, paired with the platform beside them - see [Stop Location & Area](Stop-Location-&-Area) | 1.0.0 |
| Grouping the stops of one place into a new `stop_area` relation | 1.0.0 |
| Seeing every tag on a stop | 1.0.0 |
| Zooming the map to a stop from the route summary | 1.1.0 |
| Stops tagged only `highway=bus_stop` loaded, and offered `public_transport=platform` and the other missing platform tags | 1.2.0 |
| A new stop put in a stop area as soon as it is placed | 1.2.0 |
| Editing every tag of a bus stop | 1.3.0 |

### NaPTAN (Great Britain)

See [NaPTAN](NaPTAN).

| Feature | Added in |
| --- | --- |
| Stops in NaPTAN but missing from OSM suggested on the map | 1.0.0 |
| Missing NaPTAN tags filled in on stops already in OSM | 1.0.0 |
| Reviewing tags where NaPTAN and OSM disagree | 1.0.0 |
| Warnings for route stops NaPTAN has retired, or that face the other way | 1.0.0 |
| NaPTAN stops matched to unnamed and misnamed OSM stops, and twin stops told apart by direction | 1.1.0 |
| Names that differ only in capitals ignored, and stops matched up to 150 m away | 1.3.0 |
| Stops placed from a grid reference when NaPTAN has no coordinates | 1.4.0 |
| Hail-and-ride stops suggested | 1.4.0 |

### Route masters

See [Route Masters](Route-Masters).

| Feature | Added in |
| --- | --- |
| Seeing which route master a route belongs to | 1.1.0 |
| Linking routes into route masters, creating them, and editing their tags | 1.1.0 |
| Working through a line's variants side by side from its route master | 1.1.0 |

### Tags and uploading

| Feature | Added in |
| --- | --- |
| Warnings before upload: ways not used, stops not reached or far from the route, fewer than two stops, a circular route that does not close, nothing changed | Original |
| Downloading the change as an `.osc` file, or uploading it straight to OSM | Original |
| Editing the route's tags - see [Editing Relation Tags](Editing-Relation-Tags) | 1.0.0 |
| Custom changeset comment | 1.0.0 |
| The route left out of the changeset when it has not changed | 1.0.0 |
| Choosing the OSM server to upload to, such as the dev server | 1.0.0 |
| Changesets stamped with the release and build in `created_by` | 1.1.0 |
| A colour swatch beside the `colour` tag | 1.3.0 |
| Uploading a route when only its tags changed | 1.5.0 |
| `check_date` set to today on every uploaded route | 1.5.0 |

### Map and downloads

| Feature | Added in |
| --- | --- |
| Map data downloaded around the relation, and more as you reach the edge | Original |
| Zooming in two steps further | 1.0.0 |
| A wider first download around a relation's ways | 1.2.0 |
| The whole map view downloaded for long routes | 1.2.0 |
| The map shaded outside the downloaded area | 1.3.0 |
| Esri World Imagery, with `imagery_used` on changesets - see [Satellite Imagery](Satellite-Imagery) | 1.4.0 |
| Mapbox Satellite imagery, when a token is set | 1.5.0 |
| Downloading along a line drawn on the map | 1.5.0 |

### Overpass

See [Overpass](Overpass) and [Overpass Instances](Overpass-Instances).

| Feature | Added in |
| --- | --- |
| Retrying, then moving on to another Overpass instance | 1.0.0 |
| Passing over an instance that has fallen behind live OSM | 1.0.0 |
| Fewer, smaller Overpass queries, and saying why Overpass could not be reached | 1.1.0 |
| NextGIS and FairwayMapper instances, and a picker in the navbar | 1.4.0 |

### The app

| Feature | Added in |
| --- | --- |
| Signing in with an OSM account | Original |
| The running version in the navbar, and a notice when a newer one is released | 1.1.0 |

## In progress

These are on the [`dev-2.0`](https://github.com/ryan-bush/osm-relatify/tree/dev-2.0)
branch, for version 2.0.0. They are not in a release yet.

- **A new look**: Tailwind CSS in place of Bootstrap, and a left sidebar in place of the
  floating menu.
- **Stops in the sidebar**: right-clicking a stop shows its tags, its NaPTAN record (with
  nearby records to relink to, missing tags and differences), its stop position and stop
  area, and links to OSM and iD.
- **New stops placed and edited in the sidebar**, with a ring on the map where the stop
  goes.
- **Stop tags as text**: switch between rows and a block of `key=value` lines to paste in.
- **NaPTAN Viewer**: stops and routes link to it, issues dismissed there are not raised
  again, and every NaPTAN tag it suggests is offered, such as
  `naptan:ShortCommonName`, `naptan:Landmark` and `naptan:BusStopType`.
- **Route summary in the sidebar**, and the upload confirmed in a dialog with the
  changeset comment.
- **Find route between two stops**: picks a second stop up to 10 km away within the
  downloaded area and adds the drive a bus would most likely take. Undo takes it back.
- **Route tags checked before upload**: `name`, `ref`, `from` and `to` are required.
  A missing `operator` or `opening_hours`, or no route master, is warned about.
- **Circular routes that start on a one-way way** start with the traffic.
- **Ways split only where the route gets on or off them**, not at every junction along
  them.

## Planned

_To be added._
