# The Reminder list

## What counts as a reminder

Every item on a creature has one kind (or none). The kinds are *Legendary action*, *Villain action*, *Lair action*, *Mythic action*, *When hit*, *Death trigger*, *Start / end of turn*, *Aura (others' turns)*, *While bloodied*, *When damaged*, *On a saving throw* and *When a spell is cast nearby*; [Reminder Cards](Reminder-Cards) says when each one posts.

- **dnd5e activation type:** every item whose activation is *Legendary Action*, *Lair Action* or *Mythic Action* counts, whether or not it's in the list (setting *Also detect by activation type*). Its cost comes from the activation.
- **The Reminder list:** the module ships `data/reminders.json`, which holds every legendary and lair action in the **2014 and 2024 Monster Manuals**. That's 141 actions on 79 stat blocks, each with a short summary that is shown on the card. In dnd5e a listed legendary or lair name only counts when the item has that activation, so a monster's ordinary *Bite* doesn't count just because the vampire's legendary *Bite* is listed. The list also holds per-creature data (legendary action and resistance counts, in-lair counts, regional effects).
  Entries marked `"confirmed": false` come from secondary sources for non-SRD creatures; check them against the book.
- **Villain actions** (MCDM style): items with *Villain Action* in their name, list entries with `"kind": "villain"`, or items set to *Villain action* on their sheet.
- **Mythic actions:** items with the dnd5e *Mythic Action* activation, or items set to *Mythic action* on their sheet. The creature's *mythic trait* (an item with "mythic" in its name or a description that mentions the mythic trait) is what the Mythic trait? card lists at 0 HP.
- **Passive traits** need no activation. They are list entries of the matching kind, or items set to that kind on their sheet, and some entries also check the item's activation or description to tell the 2014 and 2024 versions apart. An item with a *Legendary Action* or *Lair Action* activation stays a legendary or lair action (the 2014 Mummy Lord's legendary *Whirlwind of Sand*). The default list has:
  - **When hit:** *Heated Body*, *Fire Aura* (2014), *Fire Form* (2014), *Mucous Cloud*, *Parry*, *Riposte* (2024), *Corrosive Form*, *Corrode Metal*, *Rust Metal*, *Reflexive Antennae* (2024), *Whirlwind of Sand* (2024), *Damage Transfer* and the *Shield* spell (its entry covers attack hits only, not *Magic Missile*).
  - **Death trigger:** 71 features, among them *Undead Fortitude*, *Relentless Endurance*, *Death Burst*, *Dark One's Blessing*, *Great Weapon Master*, *Hunter's Mark*, *Hex* and *Keeper of Souls*. Some work on a death saving throw (*Searing Vengeance*, *Durable*, *Circle of Mortality* for allies); see [Death saving throws](Reminder-Cards#death-saving-throws). These are the ones from Dxcufgb's Death Trigger Alerts; see [Moving from Death Trigger Alerts](Moving-from-Death-Trigger-Alerts).
  - **Start / end of turn:** *Regeneration*, *Berserk*, *Multiple Heads*.
  - **Aura:** *Stench*.
  - **When damaged:** *Lightning Absorption*, *Acid Absorption*, *Fire Absorption*, *Absorb Elements*, *Split* and *Swallow*.
  - **On a saving throw:** *Magic Resistance*, *Evasion*, *Gnome Cunning*, *Turn Resistance*, *Turning Defiance*.
  - **When a spell is cast nearby:** *Counterspell*.
  - **While bloodied** has no default entries: 2024 stat blocks are found by their description (*"While Bloodied..."*), and you can add entries of your own.
- **Recharge abilities** (dnd5e) aren't list entries: any item with a recharge shows up on the Turn traits card, also when the recharge is set on one of its activities (dnd5e 5.x). Items set to *Never remind* are left off.
- The first time a GM opens a world, the list is copied into that world. From then on each world has its own copy.
- **New actions after a module update:** when the world starts, actions that are new in the module's default list are added to the world's list (setting *Add new actions from the default list*). Each default action is offered once: actions you removed are not added back, and your own changes are kept. Entries that share a name, such as the several *Swallow* entries, are all added when you update.

## Adding, removing and overriding

- **Right-click an item** in the Items sidebar, an Item compendium or a dnd5e actor sheet: **Add to Reminder list** / **Add to Reminder list as a death trigger** / **Remove from Reminder list**.
- **Item sheet header → Reminder** (in the ⋮ menu on dnd5e sheets): *Automatic*, *Legendary action*, *Villain action*, *Lair action*, *Mythic action*, *When hit*, *Death trigger*, *Start / end of turn*, *Aura (others' turns)*, *While bloodied*, *When damaged*, *On a saving throw*, *When a spell is cast nearby* or *Never remind (excluded)*. This wins over everything else. The dialog also shows what *Automatic* would give.
  An item that still has the old Death Trigger Alerts item setting counts as set to *Death trigger* (or, for the old *never*, isn't a death trigger by the list). Saving the dialog with another choice removes the old setting. For the old *never*, the dialog shows a note and a **Clear the old setting** checkbox: saving on *Automatic* keeps the old *never* unless you tick it, and then *Automatic* follows the list for death triggers again.
- **On a card**, the ban button next to an action: only this creature, all creatures made from this actor, or remove the name from the list.
- In dnd5e, removing a name from the list doesn't stop items that have a *Legendary Action*, *Lair Action* or *Mythic Action* activation while *Also detect by activation type* is on: the activation still counts. To stop one of those, use *Never remind* (on the item sheet, or *only this creature* / *all creatures* on the card), or turn that setting off.
- **Module settings → Export / Import Reminder list** to move a list between worlds. Import warns before replacing the list.

The file format of the list is on the [API](API#data) page.
