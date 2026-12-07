# Settings

The settings are in the module settings. All settings are world settings, changed by the GM.

## Kinds of reminders

Each kind of card can be turned on or off. All are on by default; see [Reminder Cards](Reminder-Cards) for when each one is posted.

- **Legendary action reminders**, **Villain action reminders**, **Legendary resistance reminders**, **Lair action reminders**.
- **Mythic action reminders**: the Mythic trait? card at 0 HP, and mythic actions on the legendary action card once the trait has triggered.
- **When-hit reminders** (dnd5e).
- **Death trigger reminders** (any system): the Death trigger! card when a creature drops to 0 HP and, in dnd5e, the Death saving throw card when a creature is about to roll a death save and has a feature for it (*Searing Vengeance*, *Durable*). Both always go to the GM only. Waits while the old Death Trigger Alerts module is still enabled.
- **Death triggers of other creatures**: also list the killer's, a mark caster's, a companion owner's and nearby creatures' death triggers on that card and, in dnd5e, allies in range with a feature for a death saving throw (*Circle of Mortality*, *Searing Vengeance*) on the Death saving throw card (needs *Death trigger reminders*).
- **Start and end of turn traits**: Regeneration, Berserk and similar.
- **Recharge reminders** (dnd5e): recharge abilities on the start-of-turn card, with a roll button.
- **Aura reminders**: auras of other creatures on the start-of-turn card. Needs both tokens on the current scene.
- **Bloodied reminders**.
- **Damage reminders** (dnd5e): traits that react to damage types or to a lot of damage in one turn.
- **Saving throw reminders** (dnd5e): traits that change a saving throw, while its roll dialog is open.
- **Spell reaction reminders** (dnd5e): Counterspell and similar when a spell is cast nearby.

## Legendary and lair cards

- **Only after player characters' turns** (on by default): post the legendary / villain card only after a player character's turn. Turn off to post it after any creature's turn (the creature whose turn just ended is left out).
- **Remove old reminder cards** (on by default): when a new legendary, lair or Turn traits card is posted, delete the previous one of the same combat so only the current one stays in chat.

## Detection

- **Also detect by activation type** (on by default): count dnd5e legendary / lair / mythic activations that aren't in the list.
- **Add new actions from the default list** (on by default): when the world starts, add actions that are new in the module's default list to this world's list. Actions you removed are not added back; see [The Reminder List](The-Reminder-List#what-counts-as-a-reminder).
- **HP attribute path** (empty by default): path inside `actor.system` to the current HP that the death trigger, bloodied and damage checks watch, for example `attributes.hp.value`. Leave empty to use the game system's main token bar (dnd5e: `attributes.hp.value`).
- **Only check non-player creatures** (on by default): skip actors that have a player owner (player characters, companions) for the legendary, mythic, death (including a player-owned creature's own death save features), turn, recharge, aura, bloodied, damage, saving throw and spell reminders.

## Who sees the cards, and the sound

- **Whisper to the GM only** (on by default): whisper the when-hit, turn trait (auras and recharges), bloodied, damage, saving throw and spell cards to the GM. Turn off to post those for everyone: players then see the creatures and the effects (only the GM can press the buttons). Legendary, villain, mythic and lair action cards, legendary resistance cards and death trigger cards (including death saving throw cards) always go to the GM only, whatever this says; see [Who sees the cards](Reminder-Cards#who-sees-the-cards).
- **Reminder sound**: played for the GM when a reminder card is posted. The default is the module's own alert chime (`modules/dxcufgbs-reminders/sounds/reminder-alert.ogg`); worlds that picked another sound keep it. Leave empty for no sound.
- **Death trigger sound** (default `sounds/drums.wav`): played instead of the reminder sound when a Death trigger!, Death saving throw or Mythic trait? card is posted. Leave empty for no sound.
- **Reminder volume** (0 to 1, default 0.5): the volume of both sounds.

## Reminder list

- **Export Reminder list** / **Import Reminder list**: see [The Reminder List](The-Reminder-List#adding-removing-and-overriding).

Worlds that used Dxcufgb's Death Trigger Alerts get its *HP attribute path*, *Only check non-player creatures*, alert sound and volume copied once; see [Moving from Death Trigger Alerts](Moving-from-Death-Trigger-Alerts#settings-that-were-copied).
