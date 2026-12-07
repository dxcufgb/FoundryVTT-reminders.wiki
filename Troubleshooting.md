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

**No death trigger card.**
This card is for features that work at the drop to 0 HP; features that work on a death saving throw have their own card, see the next entry. Check that **Death trigger reminders** is on and that the creature went from above 0 HP to 0 HP or less (a creature already at 0 HP gets none, and it must go above 0 before it can get another). With **Only check non-player creatures** on, a player-owned creature's own death triggers are skipped. The item must count as a death trigger: it is in the list (*Death trigger* kind), or set to *Death trigger* on its sheet. If your game system keeps HP somewhere unusual, set **HP attribute path**. If the GM sees the permanent notice *"Death Trigger Alerts is part of Reminders now..."* when the world starts, the old module is still enabled and its cards stay with it until you disable it; see [Moving from Death Trigger Alerts](Moving-from-Death-Trigger-Alerts).

**No death saving throw card.**
It is dnd5e only and is posted when the death save is about to be rolled, not at 0 HP. Check that **Death trigger reminders** is on and that the creature (or, with **Death triggers of other creatures** on, an ally (same token disposition) within the entry's range) has an entry of the *Death trigger* kind that works on a death save (*Searing Vengeance*, *Durable*, *Circle of Mortality*). An entry for allies only (*Circle of Mortality*) isn't listed on the dying creature's own card. When a player rolls the death save, a GM must be logged in: the roll reaches the GM over the module's socket, and with no active GM nothing is posted. With **Only check non-player creatures** on, a player-owned creature's own death save features are skipped.

**Two death trigger cards.**
Reminders posts none while Dxcufgb's Death Trigger Alerts is enabled, so two cards usually mean two GMs' clients, a macro that calls `deathAlert`, or the old module's card next to a *Mythic trait?* card. See [Moving from Death Trigger Alerts](Moving-from-Death-Trigger-Alerts#running-both-at-once).

**No mythic actions on the legendary card.**
They are added after the creature's mythic trait has triggered: it came back above 0 HP in a started combat, or you pressed **Mythic trait used** on its Mythic trait? card. The creature also needs the dnd5e *Mythic Action* activation on its mythic actions, and **Mythic action reminders** on.

**No Turn traits card.**
The combat must be started and the turn must move forward. Own traits need an entry or a setting of the *Start / end of turn* kind and **Start and end of turn traits** on; recharge abilities (dnd5e) need **Recharge reminders**; auras need **Aura reminders** and both tokens on the current scene. Player-owned creatures are skipped while **Only check non-player creatures** is on. A trait with an HP limit (*Berserk*) is left out above that HP.

**No bloodied card.**
The creature must cross from above half its HP to half or less, with HP above 0, and have a bloodied trait: a list entry of the *While bloodied* kind, or a feature whose description says what changes while it is Bloodied. Its maximum HP is read next to the watched HP value, so a custom **HP attribute path** must end in `.value`.

**No damage, saving throw or spell reaction card.**
These are dnd5e only. The damage card needs damage applied through dnd5e's damage application by a GM (the type of damage comes from there; hand-edited HP gives only the threshold card, for example Swallow's 30 damage in one turn, in a started combat). The saving throw card is posted when a GM rolls the save (not for concentration saves), while the roll dialog is open. The spell card needs a creature with a *Spell* kind trait of the opposing side (one has a player owner, the other doesn't) within its range. Each one needs its own setting (**Damage reminders**, **Saving throw reminders**, **Spell reaction reminders**) on.

**Players see a card, or don't see one.**
Legendary, villain, mythic and lair action cards, legendary resistance cards and death trigger cards (also death saving throw cards) always go to the GMs only. The when-hit, turn trait, bloodied, damage, saving throw and spell cards are whispered to the GMs while **Whisper to the GM only** is on (the default) and shown to everyone when it is off. See [Who sees the cards](Reminder-Cards#who-sees-the-cards).

**The Mythic trait used button is disabled or warns that the combat is over.**
The button only works in the combat its card was posted in, while the creature is still in it. On a card from an earlier combat it only shows a notice; use `api.markMythicActive(actor, combat)` if you need to mark the trait in a later combat.

**Regeneration doesn't note the damage I applied.**
The types are recorded when a GM applies damage through dnd5e's damage application. With more than one GM, types applied on another GM's client are sent to the active GM over the module's socket, which needs a GM who is logged in and active.

**The reminder sound changed.**
The default sound is now the module's own alert chime (`modules/dxcufgbs-reminders/sounds/reminder-alert.ogg`). Worlds that chose their own **Reminder sound** keep it; to go back, pick Foundry's notification sound or any other file in the setting. Death trigger cards use **Death trigger sound**.

**I removed an action from the list, but it is still reminded.**
In dnd5e, items with a *Legendary Action*, *Lair Action* or *Mythic Action* activation still count while *Also detect by activation type* is on. Use *Never remind* (on the item sheet, or *only this creature* / *all creatures* on the card), or turn that setting off. See [The Reminder List](The-Reminder-List#adding-removing-and-overriding).

**The API is undefined in my module.**
The API is set in the `ready` hook. Look it up when you need it, not once at startup; see [API](API#from-another-module).

Still stuck? [Open an issue](https://github.com/dxcufgb/FoundryVTT-reminders/issues) with your Foundry and game system versions.
