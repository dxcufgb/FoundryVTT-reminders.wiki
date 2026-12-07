# Reminder cards

The module keeps legendary, villain and mythic actions, lair actions, legendary resistances and the traits GMs forget in the GM's chat at the right moments. Cards list each option with its cost and the points remaining. Every kind of card has its own setting in [Settings](Settings), and all of them play the reminder sound when they are posted (death trigger, death saving throw and Mythic trait? cards have their own sound).

| Card | Posted when | Setting |
| --- | --- | --- |
| Legendary actions available | after a player character's turn, for NPCs with points left | Legendary / Villain / Mythic action reminders |
| Lair actions | the turn order passes the lair's initiative count | Lair action reminders |
| Legendary resistance? | a creature fails a save and has uses left | Legendary resistance reminders |
| Hit in melee / Hit by an attack | an attack roll hits a creature with a when-hit trait | When-hit reminders |
| Death trigger! | a creature drops to 0 HP | Death trigger reminders, Death triggers of other creatures |
| Mythic trait? | a creature with mythic actions drops to 0 HP | Mythic action reminders |
| Death saving throw | a creature is about to roll a death saving throw (dnd5e) | Death trigger reminders, Death triggers of other creatures |
| Turn traits | the start or end of a creature's turn | Start and end of turn traits, Recharge reminders, Aura reminders |
| Bloodied | a creature drops to half its HP or less | Bloodied reminders |
| Damage trait | damage is applied to a creature with a damage trait | Damage reminders |
| Saving throw trait | a creature is about to roll a saving throw | Saving throw reminders |
| Spell reaction? | a creature casts a spell | Spell reaction reminders |

The active GM's client posts the turn, lair, when-hit, death, death saving throw, bloodied, spell and threshold cards, so you don't get copies when several GMs are connected. The legendary resistance, damage type and saving throw cards come from dnd5e's roll and damage hooks and are posted by the GM who rolled the save or applied the damage. A death saving throw is usually rolled by a player: their client tells the active GM over the module's socket, and the GM's client posts the card (an active GM must be logged in).

## Legendary, villain and mythic action cards

- **Legendary / villain reminder cards after a PC's turn when points remain.** One card per turn lists every NPC in combat that still has legendary action points, for example *"Adult Red Dragon: Legendary actions 2/3"*, with each option and what it costs.
- **Native Use buttons with cost / remaining labels.** Expand **Use an Action** on the card: each button runs the item's own Use (dnd5e: the activity pipeline, which spends the legendary points), shows *costs 2 · 1 left*, and is disabled when there aren't enough points left. The labels update live as points are spent.
- **Mythic actions** (dnd5e activation *Mythic Action*) are on the same card, but only once the creature's mythic trait has triggered in this combat; see [Mythic actions](#mythic-actions). The card is posted when any of the legendary, villain or mythic settings is on.

To post the card after any creature's turn, turn off **Only after player characters' turns** in [Settings](Settings).

## Villain actions

- **Villain actions are once per combat.** Once used (from the card, the sheet or a macro), a villain action is marked used: it is greyed out on the card already in chat and left off later cards in that combat. The module doesn't spend legendary points for it; its Use button runs the item's own Use, which spends points only if the item itself consumes them.

## Legendary resistance

- **Legendary resistance whisper when a boss fails a save and still has uses left.** It shows the roll and DC and has a **Use Legendary Resistance** button. The button uses the creature's *Legendary Resistance* item if it has one, otherwise it lowers the counter by one.

The whisper needs the save's DC and is posted only when a GM rolls the save; see [Rules Notes](Rules-Notes).

## Lair actions

- **Lair action cards (2014 rules)** when the turn order passes the lair's initiative count (20 by default). In dnd5e the creature's lair setting must be on (`system.resources.lair.value`); creatures without it get no lair card.

## When hit

- **When-hit whisper (dnd5e) when an attack roll hits a creature with a when-hit trait or reaction**, such as *Heated Body*, *Parry* or *Rust Metal*. The card says who hit whom, with the roll and AC, and lists each trait with its effect and *on a melee hit* or *on any hit*. Most traits trigger on melee hits only; a thrown weapon counts as a ranged attack.
- The attacker must target the creature, so the roll is checked against its AC (a natural 20 always hits, a natural 1 always misses). Untargeted attacks get no card.
- Which traits count is set in [the Reminder list](The-Reminder-List#what-counts-as-a-reminder).

## Death triggers

- **Death trigger! whisper when a creature drops to 0 HP and has a death-triggered feature** such as *Undead Fortitude*, *Death Burst* or *Relentless Endurance*. It names the creature, lists each feature with its effect and a **Use** button, and plays the **Death trigger sound**. Works in any game system: the HP comes from the **HP attribute path** setting, or the system's main token bar.
- This card is for features that work when the creature drops to 0 HP. Features that work on a death saving throw come on their own card, see [Death saving throws](#death-saving-throws).
- It is posted once per drop: a creature that was already at 0 HP doesn't get one, and it must go above 0 HP before it can get another.
- **Death triggers of other creatures** (setting *Death triggers of other creatures*): the same card also lists the creature that killed it (its last attacker in the last two minutes, not counting attacks that missed, or the creature whose turn it is) with *Great Weapon Master* or *Dark One's Blessing*; the caster of a mark on it (*Hunter's Mark*, *Hex*); a companion's owner; and opposing creatures within range of it (*Keeper of Souls*). These include player characters' features, even with *Only check non-player creatures* on. Range is measured on the current scene; when it can't be measured the creature is listed anyway.
- With *Only check non-player creatures* on, a player-owned creature's own death triggers are skipped.
- The card always goes to the GMs only, whatever *Whisper to the GM only* says; see [Who sees the cards](#who-sees-the-cards).
- While Dxcufgb's Death Trigger Alerts is still enabled, Reminders posts no death trigger cards; see [Moving from Death Trigger Alerts](Moving-from-Death-Trigger-Alerts).

## Death saving throws

- **Death saving throw whisper (dnd5e) when a creature is about to roll a death saving throw** and has a feature that works on it, such as *Searing Vengeance* or *Durable*. It is posted when the roll starts, not when the creature drops to 0 HP. It plays the **Death trigger sound**.
- **Allies' features:** with *Death triggers of other creatures* on, the card also lists features of allies within the entry's range of the dying creature, such as *Circle of Mortality*. An ally is a creature whose token has the same disposition (friendly with friendly, hostile with hostile, neutral with neutral); a secret token is nobody's ally. When either creature has no token on the current scene, the same player ownership decides (both with a player owner, or both without). Each death-save entry says whose death save it is for: the creature's own, allies', or both (field `whose`, own by default). An item named *Searing Vengeance* counts as the 2024 feature (own or an ally's death save within 60 ft) when its description says "ally within 60", otherwise as the 2014 feature (own death save only). Range is measured on the current scene; when it can't be measured the creature is listed anyway.
- **Player rolls:** a player's death save reaches the GM over the module's socket, so a GM has to be logged in; with no active GM no card is posted. The GM's client checks that the creature is at 0 HP and the sender owns it (or is a GM).
- With *Only check non-player creatures* on, a player-owned creature's own death save features are skipped (allies' features still count). The card needs *Death trigger reminders* and isn't posted while Dxcufgb's Death Trigger Alerts is enabled.
- The dnd5e *Saving throw trait* card isn't posted for death saves.

## Mythic actions

- **Mythic trait? whisper (dnd5e) when a creature with mythic actions drops to 0 HP** and its mythic trait hasn't triggered in this combat yet. It lists the creature's mythic trait and has a **Mythic trait used** button. When the creature comes back above 0 HP in a started combat, the module marks the trait as triggered by itself (and shows a notification). You can also press the button. The button only works in the combat the card was posted in, while the creature is still in it; on an older card it shows a notice instead.
- Once the trait has triggered, the creature's mythic actions are added to the legendary action card for the rest of the combat. If the creature also has a death trigger, both are on the same card.
- Skipped for player-owned creatures while *Only check non-player creatures* is on.

## Start and end of turn: traits, recharges and auras

One **Turn traits** card is posted per turn change (forward only, during a started combat). It can hold:

- **At the end of the previous creature's turn:** its own turn traits set to the end of its turn, such as the hydra's *Multiple Heads*. A lone combatant gets this card too when its round ends.
- **At the start of the next creature's turn:** its own turn traits (*Regeneration*, *Berserk*), its recharge abilities, and the auras of other creatures it starts its turn in.
- **Notes on a trait:** *Regeneration* says *"It took fire damage since its last turn: this doesn't work now"* when the creature took one of the damage types that stop it (the module records the types dnd5e applied since the creature's last turn, also when another GM applied the damage; a type the creature is immune to doesn't count). *Berserk* and similar traits are listed only when the creature has the entry's HP or fewer, with the HP shown.
- **Recharge abilities (dnd5e):** every item with a recharge, for example a *Breath Weapon*, shows *Recharge 5–6: ready* or *spent*, with a dice button that rolls the recharge. This includes a recharge set on one of the item's activities (dnd5e 5.x). Recharge items are found on the creature itself; they don't need a list entry. Items set to *Never remind* are left off.
- **Auras:** when a creature starts its turn within the range of another creature's aura (*Stench*, 5 ft unless the entry says otherwise), the card says *From &lt;creature&gt;'s aura*. This needs both tokens on the current scene, and player-owned auras are skipped with *Only check non-player creatures* on.
- Own traits and recharges are for non-player creatures only while *Only check non-player creatures* is on. The previous Turn traits card of the combat is removed when a new one is posted (setting *Remove old reminder cards*).

## Bloodied

- **Bloodied whisper when a creature drops to half its HP or less** (from above half, and still above 0 HP) and has a trait for that: list entries of kind *While bloodied*, or features whose description says what changes while the creature is Bloodied (2024 stat blocks, for example *"While Bloodied, the dragon..."*). Descriptions about a target being Bloodied don't count. The creature's maximum HP is read next to the watched HP value, so this needs an HP path ending in `.value` (dnd5e: `attributes.hp.value`).

## Damage

- **Damage trait whisper (dnd5e) when damage is applied** to a creature with a trait that reacts to its type, such as *Lightning Absorption* or *Split*. The card lists the types the creature just took.
- **Swallow-style thresholds:** when the damage a creature takes in one combat turn reaches an entry's threshold (30 for the behir's *Swallow*), the card says *"took N damage this turn"*.
- The type card comes from dnd5e's damage application, so it is posted when a GM applies the damage. With more than one GM, damage types applied on another GM's client are sent to the active GM over the module's socket, so *Regeneration* notes them whoever applied the damage; the card itself is still posted once, by the active GM. Skipped for player-owned creatures while *Only check non-player creatures* is on.

## Saving throws

- **Saving throw trait whisper (dnd5e) when a creature is about to roll a saving throw** and has a trait that changes it (*Magic Resistance*, *Evasion*, *Turn Resistance*), while the roll dialog is still open. An entry can be limited to some abilities; without any it counts for every save. Concentration saves don't get a card. It is posted when a GM rolls the save, and never more than once in a moment for the same creature and ability.

## Spell reactions

- **Spell reaction? whisper (dnd5e) when a creature casts a spell** and an opposing creature (one has a player owner, the other doesn't) within range has a reaction for that, such as *Counterspell* (60 ft). The card names the caster and the spell. Range is measured on the current scene; when it can't be measured the creature is listed anyway.

## Who sees the cards

Some cards always go to the GMs only; the others follow **Whisper to the GM only** in [Settings](Settings).

| Card | Who sees it |
| --- | --- |
| Legendary / villain / mythic actions | GMs only, always |
| Lair actions | GMs only, always |
| Legendary resistance? | GMs only, always |
| Death trigger! (own, other creatures', and the Mythic trait? prompt) | GMs only, always |
| Death saving throw | GMs only, always |
| When hit, Turn traits (traits, auras, recharges), Bloodied, Damage trait, Saving throw trait, Spell reaction? | GMs only while *Whisper to the GM only* is on (default); everyone when it is off |

- With *Whisper to the GM only* off, players see the creature names and the effects on the cards that follow it. Only the GM can press the buttons, whoever sees a card.
- The previous legendary, lair or Turn traits card of the same combat is removed when a new one of that kind is posted, so chat stays tidy (setting **Remove old reminder cards**).

## Turning cards off

The ban button next to an action on a card stops it for only this creature or for all creatures made from this actor, or removes the name from the list; see [The Reminder List](The-Reminder-List#adding-removing-and-overriding). Each kind of card can be turned off in [Settings](Settings).
