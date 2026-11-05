# Reminder cards

The module keeps legendary actions, villain actions, lair actions, legendary resistances and when-hit traits in the GM's chat at the right moments. Cards list each option with its cost and the points remaining.

## Legendary and villain action cards

- **Legendary / villain reminder cards after a PC's turn when points remain.** One card per turn lists every NPC in combat that still has legendary action points, for example *"Adult Red Dragon: Legendary actions 2/3"*, with each option and what it costs.
- **Native Use buttons with cost / remaining labels.** Expand **Use an Action** on the card: each button runs the item's own Use (dnd5e: the activity pipeline, which spends the legendary points), shows *costs 2 · 1 left*, and is disabled when there aren't enough points left. The labels update live as points are spent.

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
- Which traits count is set in [the Reminder list](The-Reminder-List#what-counts-as-a-legendary-villain-or-lair-action).

## Who sees the cards

- **GM-only whisper by default.** Only the GM can press the buttons, even if the cards are made public.
- The previous legendary or lair card of the same combat is removed when a new one of that kind is posted, so chat stays tidy (setting **Remove old reminder cards**).

## Turning cards off

The ban button next to an action on a card stops it for only this creature or for all creatures made from this actor, or removes the name from the list; see [The Reminder List](The-Reminder-List#adding-removing-and-overriding). Each kind of card can be turned off in [Settings](Settings).
