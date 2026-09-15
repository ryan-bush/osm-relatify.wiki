# U-Turns Without a Turning Circle

Some routes turn the bus around somewhere the router doesn't recognise as valid: a
road end, or a corner the bus simply swings round on. By default the router will only
turn a bus around at a node OSM tags `highway=turning_circle` - anywhere else, the way
the bus turns around on has nowhere to continue to, and it drops out of the
calculation as unused.

<img width="662" height="371" alt="Screenshot 2026-09-12 at 21 52 52" src="https://github.com/user-attachments/assets/cefe1bb1-072c-421b-88e4-5f03beb3b900" />

<img width="608" height="509" alt="Screenshot 2026-09-12 at 21 52 26" src="https://github.com/user-attachments/assets/d12b432a-79fc-49b9-a201-461d2987d2ca" />

## Allowing a U-turn

Right-click a member way near the end where the bus actually turns. The menu offers
one of three things, depending on the way end you clicked closest to:

- **Turning circle** (disabled) - this end is already tagged
  `highway=turning_circle` in OSM, so a U-turn here is already allowed and there's
  nothing to toggle.
- **No U-turn** (disabled) - this end of a `oneway` road. Turning around here would
  mean driving back the way it was entered, which a oneway doesn't allow, so this end
  can never be turned at.
- **Allow U-turn** / **Disallow U-turn** - otherwise. Click it to grant (or revoke)
  permission to turn around at that end.

Once allowed, a purple ring marks the node on the map, so the override is visible
rather than a silent change to the route. The way is then listed **twice** in the
relation - once for each direction the bus drives over it - which is what PTv2
requires when a route reuses the same stretch of road.

## Where the setting lives

The override lives in your browser tab only: **nothing is uploaded to OSM**, and nodes
never get a `highway=turning_circle` tag added by this feature. It's re-applied
automatically after every download that happens as you pan the map, so it survives
normal editing, but it's plain in-memory state - reloading the page clears it, and
you'd need to set it again.
