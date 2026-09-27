# Settings

A hub page linking out to each settings category — see the [UI Design Guide](UI-Design-Guide) for the two layout patterns every settings page follows.

## Categories

- **General** — your display name (used in the Dashboard greeting), week start day, 12h/24h time format, and profile picture.
- **Appearance** — theme (System/Light/Dark) and whether labels show their icon.
- **Labels** — links to the label management page (see [Labels and Spaces](Labels-and-Spaces)).
- **Holidays** — named, reusable holiday calendars: a list of date ranges you can attach to any recurring calendar event or schedule block so it skips those dates automatically. See [Calendar](Calendar).
- **Sleep & Leisure Time** — recurring weekly time blocks (which days, which hours) that render as a soft visual hint on the Calendar's Week and Day views, and get a heads-up warning (not a hard block) if you schedule something on top of them.
- **Data & Maintenance** — the single hub for anything about your data's safety: unresolved sync conflicts and failed checks (shown first, visually urgent), overall health status, backup/restore/verify/repair actions, export and import, and — at the very bottom, clearly separated — the destructive purge actions. See [Export and Backup](Export-and-Backup).
- **Published Lists** — links to the Published Lists management page (see [Published Lists](Published-Lists)).

## Backups from the command line

Every maintenance action Settings offers (backup, verify, restore, integrity check, repair) is also available as a script, so backups can be automated outside the browser if you want that — both the UI and the script call the exact same underlying functions, so there's only ever one implementation of each to trust.
