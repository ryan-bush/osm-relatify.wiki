# New Relations

Instead of entering an existing relation id, you can build a route relation from
scratch.

## Starting a new route

1. Pan the map to where the route **starts** - the visible area is what gets
   downloaded, since there's no existing relation to read an area from.
2. On the load screen, instead of typing a relation id, use **Create a new route from
   the visible area**: pick **Bus** or **Tram** from the dropdown, and click
   **Create**.

<img width="449" height="336" alt="Screenshot 2026-09-12 at 21 54 35" src="https://github.com/user-attachments/assets/15227969-90f1-408b-81f8-e914fcb3deef" />
<img width="824" height="596" alt="Screenshot 2026-09-12 at 21 55 49" src="https://github.com/user-attachments/assets/7c26eeb4-9c23-462d-bd35-8ec569e6a901" />

The view switches to editing, labelled **Creating relation** (it has no id yet - OSM
only assigns one once you upload), with a reminder of what to do next: click the ways
the route follows, then right-click one to set **START** and another to set **END**.

## Building the route

From here it works exactly like editing an existing relation:

- **Click ways** to add them to the route.
- **Right-click** a way near either end to set **START** or **END** - and, if the bus
  turns around somewhere without a `highway=turning_circle`, to
  [allow a U-turn there](U-Turns-Without-a-Turning-Circle).
- Fill in `name`, `ref`, `from` and `to` in the [tag table](Editing-Relation-Tags). The
  three structural PTv2 tags - `type=route`, `route=bus`/`route=tram`, and
  `public_transport:version=2` - are set for you and locked, the same as when editing
  an existing relation.
- **Pan** to download more of the map as you go, so you only need to start somewhere
  sensible rather than fit the whole route on screen at once.
- On a bus or trolleybus route, **right-click** anywhere a stop is missing to
  [add it](NaPTAN#adding-bus-stops) - either typed in manually, or picked up
  automatically if it's [suggested from NaPTAN](NaPTAN).

## Uploading

Nothing is written to OSM until you upload - the relation itself is created by that
upload, the same as its members, stops and tags. On success, the new relation's id is
shown as a link.