# Troubleshooting

**No legendary card after a monster's turn.**
By default the card is posted only after a player character's turn, and only for NPCs that still have legendary action points. Turn off **Only after player characters' turns** in [Settings](Settings) to post it after any creature's turn (the creature whose turn just ended is left out).

**A Use button on the card is disabled.**
It is disabled when there aren't enough legendary points left for its cost.

**A villain action is greyed out or missing from the card.**
Villain actions are once per combat. A used one is greyed out on the card already in chat and left off later cards in that combat.

**No lair action card.**
In dnd5e the creature's lair setting must be on (`system.resources.lair.value`); creatures without it get no lair card. The card is posted when the turn order passes the lair's initiative count (20 by default), and only while **Lair action reminders** is on.

**No legendary resistance whisper.**
The whisper needs the save's DC. Saves rolled from a chat card with a DC have one; a plain save from the sheet doesn't, so no whisper is posted. The whisper is posted only when a GM rolls the save, and only when the creature still has uses left.

**No when-hit whisper.**
The attacker must target the creature, so the attack roll can be checked against its AC; the card is posted only when the roll hits, and only while **When-hit reminders** is on (dnd5e only). Most when-hit traits trigger on melee hits only, and a thrown weapon counts as a ranged attack. With **Only check non-player creatures** on, player-owned creatures are skipped.

**I removed an action from the list, but it is still reminded.**
In dnd5e, items with a *Legendary Action* or *Lair Action* activation still count while *Also detect by activation type* is on. Use *Never remind* (on the item sheet, or *only this creature* / *all creatures* on the card), or turn that setting off. See [The Reminder List](The-Reminder-List#adding-removing-and-overriding).

**The API is undefined in my module.**
The API is set in the `ready` hook. Look it up when you need it, not once at startup; see [API](API#from-another-module).

Still stuck? [Open an issue](https://github.com/dxcufgb/FoundryVTT-reminders/issues) with your Foundry and game system versions.
