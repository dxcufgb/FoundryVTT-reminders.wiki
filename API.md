# API

From a macro or another module:

```js
const api = game.modules.get("dxcufgbs-reminders").api;

// Any user
api.findReminders(actor);        // [{ item, kind, cost, entry }]: every reminder item on the actor, of every kind
api.kindOf(item);                // { kind, reason, entry, cost }: how the item is classified, and why
api.legendaryPoints(actor);      // { value, max } from system.resources.legact, or null
api.legendaryResistance(actor);  // { value, max } from system.resources.legres, or null
api.getList();                   // this world's Reminder list ({ version, features, creatures, … }), or null
api.isListed("Wing Attack");     // true if the name (or an item's name) matches an entry in the list
api.hpPathFor(actor);            // the path inside actor.system that the death / bloodied / damage checks watch ("attributes.hp.value")
api.mythicActive(actor, combat); // true if its mythic trait has triggered in that combat (default: the combat it is in)
api.rechargeInfo(item);          // { min, ready } for a dnd5e item with a recharge, or null

// Names kept from Dxcufgb's Death Trigger Alerts, so its macros keep working
api.findTriggers(actor);         // [Item]: the actor's items that count as death triggers
api.triggerStatus(item);         // { trigger, reason, detail? }: does the item count as a death trigger, and why

// GM only
await api.remindNow();                    // post the legendary / villain card now (default: game.combat)
await api.deathAlert(actor, items);       // post the Death trigger! card now → the chat message, or null (also as api.alert)
await api.markMythicActive(actor, combat); // put its mythic actions on the legendary card → true if newly marked
await api.addToList(item, "villain");     // add an item or a name; the kind is optional → true if added
await api.removeFromList("Wing Attack");  // remove a name or an item's name → true if removed
await api.configureItem(item);            // open the item's Reminder dialog
api.exportList();                         // download this world's list as reminders-<world id>.json
await api.importList();                   // pick a file, confirm, replace the list → true if replaced
await api.resetList();                    // replace this world's list with the default one, without asking → true if reset
```

- `kind` is `"legendary"`, `"villain"`, `"lair"`, `"mythic"`, `"hit"` (when-hit trait), `"death"`, `"turn"`, `"aura"`, `"bloodied"`, `"damage"`, `"save"`, `"spell"` or `null`. `reason` is `"flag"` (set on the item), `"never"`, `"villain"` (name or list), `"activation"`, `"list"`, `"text"` (a bloodied trait found by its description) or `"none"`. `cost` comes from the activation, then the list entry; `findReminders` uses 1 when neither has one (the passive kinds have no cost). `entry` is the matching list entry (its `effect` is the summary on the card), or empty when none matches.
- `findReminders` returns every kind, whether or not that kind's reminder setting is on (only *Also detect by activation type* applies), and doesn't check villain actions already used this combat, the points left, or whether a death trigger belongs to the creature itself or to another creature.
- GM-only calls do nothing for players: they return `false`, `null` (`remindNow`) or nothing.
- `deathAlert(actor, items)` posts the card for the actor's own 0 HP death triggers, not those for a death saving throw or another creature's death (or for `items`, an array of Items or of `findReminders` results) at once. It ignores the actor's HP, the *Death trigger reminders* setting, *Only check non-player creatures* and whether Death Trigger Alerts is enabled. `alert` is the same function.
- `findTriggers(actor)` returns the Items of the actor whose kind is `"death"`, including features that react to another creature's death. `triggerStatus(item)` returns `{ trigger: true, reason: "always" }` when the item itself is set to *Death trigger* (its Reminder setting, or the old Death Trigger Alerts item setting `true`), `{ trigger: true, reason: "list", detail }` when it counts through the list (`detail` is the matched entry's name), `{ trigger: false, reason: "never" }` when it is set to *Never remind* or has the old item setting `false` without a Reminder setting of its own, and `{ trigger: false, reason: "none" }` otherwise.
- `mythicActive` / `markMythicActive`: the mythic trait state lives in the combat's flags; `markMythicActive` returns `false` when it was already marked or there is no combat.
- `remindNow(combat)` follows the legendary / villain reminder settings but not *Only after player characters' turns*. It leaves out the current combatant unless that's a player character, and returns the chat message, or `null` when no NPC has an option left. With *Remove old reminder cards* on, it replaces the previous card.
- `addToList(item, kind)`: without `kind`, the kind comes from the item's activation, then *Villain Action* in its name, otherwise `"legendary"`. It returns `false` when the name is already listed.
- `getList()` returns the stored list: don't change it in place, use `addToList`, `removeFromList` or `importList`.
- `resetList()` doesn't ask first. Export the list before you reset it if it has changes you want to keep.

## Per item

Per item: `item.setFlag("dxcufgbs-reminders", "kind", "legendary" | "villain" | "lair" | "mythic" | "hit" | "death" | "turn" | "aura" | "bloodied" | "damage" | "save" | "spell" | "none")`, or `item.unsetFlag("dxcufgbs-reminders", "kind")` for automatic.

The old Death Trigger Alerts item setting, `flags.dxcufgbs-death-trigger.trigger` (`true` or `false`), is still read when `kind` isn't set: `true` makes the item a death trigger, `false` keeps the list from making it one. Read it with `item.flags["dxcufgbs-death-trigger"]?.trigger` (`getFlag` throws once that module is disabled).

## From another module

The API is set in the `ready` hook, so it isn't there during `init` or `setup`, and your own `ready` handler may run before it. Get it when you need it, not once at startup:

```js
function bossActions(actor) {
  const api = game.modules.get("dxcufgbs-reminders")?.api;
  if (!api) return [];   // Reminders not installed, not enabled or not ready yet
  return api.findReminders(actor).filter(r => r.kind === "legendary");
}
```

Add `{ "id": "dxcufgbs-reminders", "type": "module" }` to `relationships.recommends` in your `module.json`. The module calls no hooks of its own. It also uses a socket (`module.dxcufgbs-reminders`) to send a player's death save, and damage applied on another GM's client, to the active GM; those messages are internal and not part of the API.

## Data

- `flags.dxcufgbs-reminders.kind` on Items: see [Per item](#per-item) above.
- `flags.dxcufgbs-reminders.villainUsed` on a Combat: `{ "<item uuid with . replaced by _>": true }` for each villain action used in that combat. Read it; the module writes it.
- `flags.dxcufgbs-reminders.mythicActive` on a Combat: `{ "<actor uuid with . replaced by _>": true }` for each creature whose mythic trait has triggered in that combat. Use `api.mythicActive` / `api.markMythicActive` instead of writing it.
- The list file (Export / Import, and the default `data/reminders.json`): `{ "version": 1, "features": [ … ], "creatures": [ … ], … }`. Import needs a `features` array in which every entry has a `name`. An entry has `id`, `name`, optional `aliases`, `kind` (`legendary` / `villain` / `lair` / `mythic` / `hit` / `death` / `turn` / `aura` / `bloodied` / `damage` / `save` / `spell`), `cost`, `match` (`exact` ignores case, apostrophe style and text in parentheses; `contains` matches anywhere in the item's name), `effect` (the summary on the card), `limit`, `creatures`, `edition`, `source` and `confirmed`. When several entries match, the one whose `creatures` names the actor wins.
- All the kinds except `legendary`, `villain`, `lair` and `mythic` are passive: their entries need no activation, and the `activation` / `requires` fields described below apply to them too. Fields by kind:
  - `turn`: `phase` (`start`, the default, or `end`), `stopTypes` (damage types that stop the trait, for Regeneration) and `hpAtMost` (only at or below this many HP, for Berserk).
  - `aura` and `spell`: `rangeFt` (the range in feet; an aura without one counts as 5 ft).
  - `damage`: `damageTypes` (the types that trigger it) or `threshold` (damage in one turn).
  - `save`: `abilities` (ability keys such as `con`; empty or missing for every save).
  - `death`: `whose` (only for `death_save`: `self`, the default, `allies` or `both`) and `trigger`, one of `self_would_drop_to_0`, `self_dies`, `death_save`, `you_kill`, `creature_dies_nearby`, `marked_target_dies`, `ally_or_enemy_zero_hp_nearby` or `companion_dies`, and `rangeFt` for the nearby ones. The last five belong to another creature than the one at 0 HP, so they are listed when that other creature is the killer, the mark caster, the companion's owner or in range; `self_would_drop_to_0` and `self_dies` are listed for the creature that dropped. `death_save` is checked when a dnd5e death saving throw is about to be rolled, not at the drop: with `whose` `self` (or `both`) for the creature rolling it, with `allies` (or `both`) for an ally within `rangeFt` of it (same token disposition, or the same player ownership without tokens; see [Reminder Cards](Reminder-Cards#death-saving-throws)), which also needs the setting *Death triggers of other creatures*.
- `hit` entries need no activation and have three optional fields: `attack` (`melee`, the default, or `any` to trigger on ranged hits too), `activation` (a dnd5e activation type the item must have, such as `reaction`) and `requires` (text the item's description must contain). A legendary or lair activation on the item wins over a `hit` entry.
- The messages the module posts carry `flags.dxcufgbs-reminders.card` (`turn`, `lair`, `resist`, `hit`, `death`, `death-save`, `turn-traits`, `bloodied`, `damage`, `save` or `spell`) and `actorUuids`.
- `knownDefaults` in a world's list holds the `id`s of the default entries already offered to it, so the merge on world start doesn't add removed entries back. Default entries need a stable, unique `id`.
