# Debug Recorder integration

[Dxcufgb's Debug Recorder](https://github.com/dxcufgb/FoundryVTT-debug-recorder) is a GM tool that records debug data into one file you can attach to a bug report. This page lists what this module adds to that file.

This integration is optional. When Dxcufgb's Debug Recorder is installed and a GM records, Reminders adds a snapshot and breadcrumbs. Without the recorder nothing changes. The data holds only counts, true/false values, numbers, the dnd5e version number and the module's own fixed values (kinds, card types, results). It never contains creature, item or player names, the list's text, uuids, images, sounds or chat. Errors appear only as a built-in error class name, or as `other`.

**Snapshot**

- **General:** GM, responsible GM, active GMs, system (dnd5e or other) and dnd5e version
- **Reminder list:** list version; entries by kind (all twelve kinds: legendary, villain, lair, mythic, hit, death, turn, aura, bloodied, damage, save, spell), edition and match; custom entries; entries without an id; known defaults; cache state
- **Current combat:** started, round, combatants, eligible creatures, PCs; creatures with legendary actions, legendary resistance or a lair; reminders per kind (all twelve kinds); villain actions used
- **Other:** lair cards done, the number of combats, this module's cards in chat by type (turn, lair, resist, hit, death, death-save, turn-traits, bloodied, damage, save, spell), socket messages (sent, received, ignored), caught errors per hook

**Breadcrumbs:** `list.ensure`, `list.add`, `list.remove`, `list.import`, `list.export`, `list.reset`, `turn.change`, `card.post` (every card type, with its number of creatures, whether it was posted and whether it was whispered; the GM-only cards always count as whispered), `card.use`, `card.exclude`, `resist.save`, `resist.use`, `hit.check`, `deathSave.check` (how many creature groups a death saving throw card has), `socket.send` (type of message), `socket.receive` (type and what was done with it: recorded, posted or why it was ignored), `death.settings` (how many Death Trigger Alerts settings were copied), `villain.mark`, `item.configure`, `item.useFallback`, `api.remindNow`, `hook.error`
