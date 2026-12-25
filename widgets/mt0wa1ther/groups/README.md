# группы (desktop groups)

Desktop groups on the home screen: each group keeps its own layout of widgets, apps and folders, while the wallpaper and theme stay the same.

The tile shows the groups and a `+` button. Tap a group to switch the home screen to its layout; tap empty space on the tile or `+` to open the screen for creating groups and for removing widgets from or adding widgets back to the current group.

## How it works

- Groups are copies of `~/.config/omalauncher/home/layout.toml` kept in `~/.config/omalauncher/home/groups/<name>.toml`; `~/.cache/omalauncher-groups.active` remembers the current group. Group names are restricted to 1-60 characters, no `/` or `\`, and not starting with a dot.
- The Python helper is bundled inside `widget.owl` and written by the widget itself to `~/.cache/owl-groups/desktop-groups.py` (updated when the embedded copy changes). It uses only the Python standard library and makes no network requests. The widget runs it with `python3`.
- When switching groups or pressing **remove**, widgets that are not in the group are hidden: their original file is kept in `~/.config/omalauncher/home/groups/.hidden/<file>` and the file in `~/.config/omalauncher/widgets/` is replaced with an invisible `keybar` stub of the same name. Keeping the same filename lets the launcher keep that widget's `state ... persist` values; **add** restores the original file under the same name. Deleting a group moves its hidden copies to `~/.config/omalauncher/widgets/.removed/` and leaves the stub in place. The groups widget itself is never hidden.
- Progress protection: the launcher's own long-press removal moves a widget file to `.removed/` and forgets its persisted values after its 6-second undo. To protect against that, while this widget is live on screen a small watcher (`desktop-groups.py watch`) runs every 0.5 seconds and keeps a local backup of every widget's persisted values in `~/.cache/owl-groups/state/<file>.json`, reading and restoring them through the launcher's `omalauncher link state self get|put <file>`. When a widget is restored from `.hidden` or `.removed`, its backup is put back before/as it starts. Backups stay on the phone and are never sent anywhere. The watcher runs only while the widget's page (or a neighbour) is on screen, as with any OWL source.
- Files it writes: `~/.config/omalauncher/home/groups/` (group layouts and `.hidden/`), `~/.config/omalauncher/widgets/.removed/` (only when deleting a group), `~/.cache/omalauncher-groups.{json,active,request,lock}`, `~/.cache/owl-groups/` (helper, tag, watch lock and `state/` backups), and a temporary `/tmp/owl-groups-state-*.json` while restoring persisted values.

Needs Linux. Packages: `python` (declared in `requires`).
