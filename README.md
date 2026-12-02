# TT Planner

A small web app to plan your Uma Musume Team Trials team: five distances (Sprint, Mile, Medium, Long, Dirt) with three slots each.

## Use

Open the page, tap a slot and pick a character, or drag a character from the list onto a slot. Drag one slot onto another to swap them. Your team is saved in your browser.

## Files

- `index.html`: the whole app (layout, styles, logic)
- `characters/`: one PNG per character plus `manifest.json` with names and file names

## Adding characters

Put the new PNG into `characters/` and add an entry to `characters/manifest.json`:

```json
{"id": "special-week-summer", "name": "Special Week (Summer)", "file": "special-week-summer.png"}
```

Character artwork belongs to Cygames. This is a fan project without any commercial purpose.
