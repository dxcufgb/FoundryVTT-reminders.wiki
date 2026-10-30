# The Reminder list

## What counts as a legendary, villain or lair action

- **dnd5e activation type:** every item whose activation is *Legendary Action* or *Lair Action* counts, whether or not it's in the list (setting *Also detect by activation type*). Its cost comes from the activation.
- **The Reminder list:** the module ships `data/reminders.json`, which holds every legendary and lair action in the **2014 and 2024 Monster Manuals**. That's 141 actions on 79 stat blocks, each with a short summary that is shown on the card. In dnd5e a listed legendary or lair name only counts when the item has that activation, so a monster's ordinary *Bite* doesn't count just because the vampire's legendary *Bite* is listed. The list also holds per-creature data (legendary action and resistance counts, in-lair counts, regional effects).
  Entries marked `"confirmed": false` come from secondary sources for non-SRD creatures; check them against the book.
- **Villain actions** (MCDM style): items with *Villain Action* in their name, list entries with `"kind": "villain"`, or items set to *Villain action* on their sheet.
- The first time a GM opens a world, the list is copied into that world. From then on each world has its own copy.

## Adding, removing and overriding

- **Right-click an item** in the Items sidebar, an Item compendium or a dnd5e actor sheet: **Add to Reminder list** / **Remove from Reminder list**.
- **Item sheet header → Reminder** (in the ⋮ menu on dnd5e sheets): *Automatic*, *Legendary action*, *Villain action*, *Lair action* or *Never remind*. This wins over everything else.
- **On a card**, the ban button next to an action: only this creature, all creatures made from this actor, or remove the name from the list.
- In dnd5e, removing a name from the list doesn't stop items that have a *Legendary Action* or *Lair Action* activation while *Also detect by activation type* is on: the activation still counts. To stop one of those, use *Never remind* (on the item sheet, or *only this creature* / *all creatures* on the card), or turn that setting off.
- **Module settings → Export / Import Reminder list** to move a list between worlds. Import warns before replacing the list.

The file format of the list is on the [API](API#data) page.
