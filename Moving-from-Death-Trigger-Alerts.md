# Moving from Death Trigger Alerts

Dxcufgb's Death Trigger Alerts (`dxcufgbs-death-trigger`) is deprecated: it is part of Reminders now and gets no more updates. When a creature with a death-triggered feature (*Undead Fortitude*, *Death Burst*, *Relentless Endurance*...) drops to 0 HP, the GM gets the same kind of card, with a sound and a **Use** button, from Reminders. It works in any game system, like the old module did, and like the old module's cards it always goes to the GM only (the *Whisper to the GM only* setting doesn't change that). See [Death triggers](Reminder-Cards#death-triggers).

## What moved over

- **The Death Trigger list.** The first time a GM starts the world with Reminders, your old list is moved into the Reminder list once, as entries of the *Death trigger* kind. Your own entries (added from items or imported) come over; default entries you had removed in the old module are removed here too, and aren't added back later. Default entries you kept come over even when *Add new actions from the default list* is off. When anything was added or left out, a notice tells you how many. The old list stays untouched in the world, and the Reminder list already has the old module's default death triggers.
- **Worlds from before the list.** Old versions of the module only had a comma-separated *Keywords* setting. Those names come over as death triggers that match anywhere in an item's name.
- **Item settings.** An item you set to always or never count as a death trigger keeps working: Reminders reads the old setting as it is (*always* is the same as *Death trigger* on the item's Reminder dialog). Nothing has to be redone. Saving an item's **Reminder** dialog with another choice removes the old setting from that item. An item set to *never* keeps that setting when you save the dialog on **Automatic**, so it still isn't a death trigger even if the list names it; the dialog says so and has a **Clear the old setting** checkbox, which lets Automatic follow the Reminder list again.
- **More than the old module did.** Reminders also lists other creatures' death triggers on the card (the killer's, a mark caster's, a companion owner's, creatures in range; setting *Death triggers of other creatures*) and the mythic trait of creatures with mythic actions. In dnd5e, death triggers that work on a death saving throw (*Searing Vengeance*, *Durable*, an ally's *Circle of Mortality*) come on a **Death saving throw** card when the creature is about to roll the save, not when it drops to 0 HP; a player's roll reaches the GM over the module's socket, so a GM must be logged in. See [Death saving throws](Reminder-Cards#death-saving-throws).

## Settings that were copied

Four settings are copied once, from the old module's saved values, and only when you had changed them there:

| Death Trigger Alerts | Reminders |
| --- | --- |
| HP attribute path | **HP attribute path** |
| Only check non-player creatures | **Only check non-player creatures** |
| Alert sound | **Death trigger sound** |
| Alert volume | **Reminder volume** (also used by the other cards) |

A setting is copied only if its Reminders counterpart hasn't been saved yet, so nothing you set in Reminders is overwritten. If you never changed one in the old module, Reminders keeps its own default (the death trigger sound is `sounds/drums.wav`, the volume 0.5). The old default alert volume was 0.8, so raise **Reminder volume** if the cards sound quieter. The old module's settings are not removed.

## What to do

1. Install and enable Reminders (see [Installation](Installation)), then open the world as a GM. The list and the settings are moved at that start.
2. Check that **Death trigger reminders** is on in [Settings](Settings), and look at the list and the sound if you like.
3. Disable Dxcufgb's Death Trigger Alerts in **Manage Modules**, and reload. You can uninstall it afterwards. Its list and settings stay in the world's data, which does no harm. It is safe to do this later too: the move has already happened and doesn't repeat.

If you disable the old module before the first start with Reminders, the list and the settings are still moved: they are read from what the world saved.

## Running both at once

Reminders checks for the old module. While Dxcufgb's Death Trigger Alerts is **enabled**:

- Reminders posts **no death trigger cards** (the cards for the creature's own death triggers, for other creatures' death triggers and for death saving throws), so you don't get two cards for the same drop. The old module's card is the one you see.
- The GM gets a permanent notice when the world starts, saying that Death Trigger Alerts is part of Reminders now and that its cards stay with the old module until you disable it.
- Everything else in Reminders works as usual, including the list move and the settings copy at the first start. The **Mythic trait?** card for creatures with mythic actions is not part of the old module, so it is still posted, and a creature with both gets that card and the old module's card.

Once the old module is disabled (reload the world), Reminders posts the death trigger cards.

## API names that keep working

Macros that used `game.modules.get("dxcufgbs-death-trigger").api` need to look the API up on `dxcufgbs-reminders` instead. The names are kept there:

| Death Trigger Alerts | In Reminders |
| --- | --- |
| `findTriggers(actor)` | `api.findTriggers(actor)`: the actor's items that are death triggers |
| `alert(actor, items)` | `api.alert(actor, items)`, the same as `api.deathAlert` |
| `triggerStatus(item)` | `api.triggerStatus(item)`: `{ trigger, reason, detail? }`; `reason` is `always`, `never`, `list` or `none`, and `detail` is the matched list entry's name for `list` |

Details are on the [API](API) page. The item setting `flags.dxcufgbs-death-trigger.trigger` is still read; new code should use `flags.dxcufgbs-reminders.kind` set to `"death"` (or `"none"`).
