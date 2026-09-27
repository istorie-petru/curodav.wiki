# Export & backup

Reachable from Settings > Data & Maintenance.

## Standard formats

- Events as `.ics` (iCalendar VEVENT)
- Tasks as `.ics` (VTODO) or `.csv`
- Contacts as `.vcf` (vCard) or `.csv`

These are the same open formats any other calendar or contacts app can read, so they're a genuine escape hatch — your data isn't locked into Curodav.

## Full backup

A single JSON file with everything: events, tasks, contacts, labels, schedule classes and holidays, and settings. This is what Settings' Backup/Restore/Verify actions work with, and it's also what a command-line backup script produces, so there's exactly one backup format used everywhere.

## Import

Events and tasks import from `.ics`, contacts from `.vcf`, and a full backup restores from its own JSON format. Restoring always takes a fresh safety snapshot of your *current* data first, and aborts without touching anything if that safety snapshot itself fails verification — so a bad restore can't leave you with neither the old nor the new data intact.
