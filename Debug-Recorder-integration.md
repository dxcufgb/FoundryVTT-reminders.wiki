# Debug Recorder integration

[Dxcufgb's Debug Recorder](https://github.com/dxcufgb/FoundryVTT-debug-recorder) is a GM tool that records debug data into one file you can attach to a bug report. This page lists what this module adds to that file.

This integration is optional. When Dxcufgb's Debug Recorder is installed and a GM records, Reminders adds a snapshot and breadcrumbs. Without the recorder nothing changes. The data holds only counts, true/false values, numbers, the dnd5e version number and the module's own fixed values (kinds, card types, results). It never contains creature, item or player names, the list's text, uuids, images, sounds or chat. Errors appear only as a built-in error class name, or as `other`.

**Snapshot**

- **General:** GM, responsible GM, active GMs, system (dnd5e or other) and dnd5e version
- **Reminder list:** list version; entries by kind, edition and match; custom entries; entries without an id; known defaults; cache state
- **Current combat:** started, round, combatants, eligible creatures, PCs; creatures with legendary actions, legendary resistance or a lair; reminders per kind; villain actions used
- **Other:** lair cards done, the number of combats, this module's cards in chat by type, caught errors per hook

**Breadcrumbs:** `list.ensure`, `list.add`, `list.remove`, `list.import`, `list.export`, `list.reset`, `turn.change`, `card.post`, `card.use`, `card.exclude`, `resist.save`, `resist.use`, `hit.check`, `villain.mark`, `item.configure`, `item.useFallback`, `api.remindNow`, `hook.error`
