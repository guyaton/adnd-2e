---
title: "Floors 26–30: Gruber's Vault"
system: AD&D 2nd Edition
type: floor
part: 8
floors: 26-30
status: drafting
tags:
  - adnd2e
  - christmas-event
  - floor
---

# Floors 26–30: Gruber's Vault

**← Back:** [[7 - Floors 21-25 - Elevator Shaft]] · **Next →** [[9 - Floors 31-34 - Krampus's Workshop]]

> [!abstract] At a glance
> - **Theme:** The last act of *Die Hard*: the vault, the hostages, Karl, and Hans's fall from the 30th floor
> - **Table time:** About 2 hours
> - **Game time:** About **9 turns**
> - **Mood:** The most *Die Hard* section of the adventure. Big, loud and personal.
> - **Big moments:** The vault opens, **Santa** joins the fight, **Hans** is unmasked, **Karl** duels McClane, **Hans falls** holding **Serah**, and **Sgt. Al Powell** finally walks in.
> - **Ends at:** The vault's fireplace, and the chimney up into **Krampus's Workshop**

| Floor | Beat | Mostly |
|---|---|---|
| **[[#Floor 26 The Vault Opens\|26]]** | **The vault opens.** Theo cracks the last lock just as the party arrives. Marco is under the table. | Bargaining, and an ambush |
| **[[#Floor 27 Santa\|27]]** | **Santa**, mid-brawl with Hans's men | A big fight, alongside Santa |
| **[[#Floor 28 The Hostages\|28]]** | **The hostages.** Serah, Lerdo, Nartiik and Stavros... and Hans, pretending to be one of them. Holly isn't there. | Talking, then a reveal. Hans grabs **Serah** and runs. |
| **[[#Floor 29 Karl\|29]]** | **Karl**, alone, covering Hans's escape | A duel |
| **[[#Floor 30 The Window\|30]]** | **The window.** Hans, Serah, and a golden ticket. Then Karl comes back, and **Powell** arrives. | A standoff, then the movie's ending |

---

## Vault Rules

- **Kevin's taunts** come over the vault's PA system, through Theo's console speakers.
- **McClane's last charge:** Whatever happens, **McClane keeps one charge** in the Beretta for Floor 30. He's been counting. If the party has somehow used them all, he has one he "forgot about."
- **The Sending Stone:** **Powell** keeps talking McClane through it. He's been on the radio all night, and he sounds worried.

---

## Floor 26: The Vault Opens

> The doors at the top of the shaft open into a long, sleek counting-room:
> glass walls, a huge meeting table, and at the far end, a round steel
> vault door taller than a man, with seven heavy locks running down it.
>
> Six of them are already open.
>
> Beside the vault, at a desk crowded with glowing glass panels, a man in
> a sweater has his feet up, eating a candy cane, tapping at a board of
> little lettered keys with one hand.
>
> "And... the final lock," he says, to nobody. "Ladies and gentlemen,
> the Nakatomi vault."
>
> There's a deep CLUNK, and the vault door swings slowly open. Somewhere,
> a choir starts to sing "Ode to Joy." Inside, stacked on steel shelves,
> are bundles and bundles of bearer bonds.
>
> He sees you. He swallows the candy cane.

> [!bug] Elf on the Shelf: on the vault's console
> - **Where:** Sitting on Theo's console, between the monitors, watching the vault door swing open
> - **If it was still watching when they left Floor 25:** Hans's men are **waiting for them**. No surprise round on this floor, and Marco is already in position.

### Theo
- **Theo,** the tech, from [[Hans's Crew]]. He isn't a fighter, and he knows it.
- **He bargains immediately.** For his life, he'll tell them:
  - **Hans** "is upstairs, with the hostages." (He's careful not to say *as* a hostage. If asked directly, he grins: *"Ask him yourself."*)
  - **Karl** is "around, looking for the cowboy." (McClane.)
  - The **bonds** are worth 640,000 gp, and Hans doesn't care about them anymore. "He wants a ticket."
- **Morale 5.** He surrenders at the first sign of a weapon.

### Marco
- **Marco,** the ambusher, is **under the conference table**. See [[Hans's Crew]].
- **Anyone who walks past the table** gets attacked from below (+2 to hit), with a **surprise round** unless someone thought to check under it.
- **In the movie,** McClane gets the better of him from below the table. A PC who drops flat and attacks back gets the same advantage.

```encounter
name: Floor 26 - Marco
party: Friends
players: true
creatures:
  - [[Hans's Henchman, Marco], 18, 15]
  - [[John McClane], 44, 12, 0, ally]
```

### The bearer bonds
- **640,000 gp** on paper. But every greedy NPC goes after whoever carries them. See [[Treasure & Magic Items]].
- **Hans doesn't care about them anymore.** He wants a golden ticket.

### Why Hans isn't here
**Hans saw them coming.** He expected the party might make it this far, so he's gone **two floors up** to hide among the hostages, dressed as one of them. He'll be on **Floor 28**.

> [!example] The way up: the executive stairs
> - **Where:** A glass door behind the vault leads to a curving **executive staircase**
> - **In the way:** Theo and Marco
> - **Leads to:** Floor 27, where somebody is fighting very loudly

---

## Floor 27: Santa

> The executive stairs open into a boardroom that's being taken apart.
> Furniture is everywhere. A henchman flies across the room and through a
> glass partition. Three more are circling someone in the middle of the
> room.
>
> He's huge. A battered red suit, blood and snow in his white beard, a hip
> flask in one hand and a sledgehammer in the other.
>
> He swings, and another henchman goes down. Then he sees you, takes a
> swig from the flask, and sighs.
>
> "Ho. Ho. Ho." He doesn't sound like he means it. "You must be the help."

> [!bug] Elf on the Shelf: under the boardroom table
> - **Where:** Hiding under the boardroom table, watching the fight between the chair legs
> - **If it was still watching when they left Floor 26:** Kevin's voice comes over the PA, delighted: *"Ooh, MONEY! Is that all for me?"*

### Santa
- **[[Santa Claus]]**, the real one, played like *Violent Night*: tired, cynical, very dangerous. His sledgehammer is called **Skull-Crusher**.
- **He's fighting 4 of Hans's men:** Franco, Kristoff, Alexander and James (see [[Hans's Crew]]).
- **After the fight,** he joins the party for the hostages on Floor 28.
- **He knows things:** *"Your boy Hans is upstairs. Hiding with the hostages, the coward."*

```encounter
name: Floor 27 - Santa's Brawl
party: Friends
players: true
creatures:
  - 4: [[Hans's Henchman], 18, 15]
  - [[Santa Claus], 60, 16, 0, ally]
  - [[John McClane], 44, 12, 0, ally]
```

> [!example] The way up: the boardroom stairs
> - **Where:** A service staircase at the back of the boardroom
> - **In the way:** Hans's men
> - **Leads to:** Floor 28, and the hostages

---

## Floor 28: The Hostages

> A dim storeroom, cleared of everything but a row of chairs. Tied to
> them, gagged, frightened and very much alive, are faces you know: your
> hirelings, Serah, Lerdo, Nartiik and Stavros, who were asleep at the inn
> when you left.
>
> There's a fifth chair, too. A well-dressed man with a neat beard is tied
> to it, his eyes wide. He spits out his gag.
>
> "Thank God. Thank God you're here. Please, untie me. They took the
> woman, the cowboy's wife. Children took her. Little monsters in masks.
> I couldn't stop them."

> [!bug] Elf on the Shelf: on Serah's shoulder
> - **Where:** Perched on the back of **Serah's** chair, right by her shoulder. She can feel it there, and she's terrified to move.
> - **If it was still watching when they left Floor 27:** Kevin's voice over the PA: *"Santa's on MY list now. The naughty one."*

### The hostages
- **Serah, Lerdo, Nartiik and Stavros,** the party's own hirelings. Kevin pulled their spirits into the tower. **Serah** (torchbearer or porter, whichever the party chose for the day) is a mother of three (**Addie, Maddie and Will**), and the party knows her well.
- **Holly isn't here.** McClane searches the room twice. Then he asks the man in the fifth chair where she is.
- **Once they're ungagged,** the real hostages back up his story. Serah is still shaking: *"Children. Three of them, in masks. They came down the chimney, and they had a bathtub... and it had **feet**."*

### How Holly was taken
*DM only. The party pieces it together on Floor 32.*
- **Earlier tonight,** before the party reached the vault, **Lock, Shock and Barrel**, [[Oogie Boogie]]'s three trick-or-treaters from *The Nightmare Before Christmas*, came **down the storeroom's chimney** in their walking bathtub.
- **They were sent for holly.** **Jack Skellington**, "making Christmas" in the Workshop above, wanted holly to decorate. They heard Hans's men calling the woman in the red dress "Holly," grabbed her, and the bathtub clattered back up the chimney before anyone could stop it.
- **Oogie was delighted:** *"Boys, you've outdone yourselves."* He strapped her to his roulette wheel as a prize worth playing for.
- **Hans is embarrassed.** Three children robbed him in his own vault. His story to the party is true, which makes his act more convincing.
- **It's the same chimney** Santa takes the other hostages up later, and the one the party climbs to the Workshop. They're following Holly's trail.

### Hans
The well-dressed man is **[[Hans Gruber]]**, posing as a hostage. He's charming, frightened and very convincing.

**How the party can catch him:**
- **Umana's *Know Alignment*** exposes him instantly.
- **Theo's grin** on Floor 26, if anyone remembers it.
- **The ropes:** His knots are fake. Anyone who unties him notices they come apart far too easily.
- **McClane:** Hans's accent slips. McClane has heard that voice on Tony's Sending Stone all night: *"...Hans?"*
- **He doesn't know the hostages' names.** The hirelings have never seen him before.

**When he's exposed:**

> The man's fear vanishes like a mask coming off. He sighs, almost
> amused.
>
> "Ah. Well. It was worth a try." He shrugs at McClane. "Your wife? Ah.
> Trick-or-treaters. Even I didn't see that coming."
>
> Then he's moving. A knife from his sleeve, an arm around Serah's throat,
> and he's backing toward the door, dragging her with him.
>
> "Nobody follow me."

- **He takes Serah** and flees up the stairs to Floor 30. Karl covers his escape on Floor 29.
- **McClane** goes cold and quiet. Holly is somewhere up that chimney, and Hans couldn't even keep her safe.

### Santa takes the hostages
Once Hans is gone, Santa gathers up the other hostages.

> Santa crouches by the storeroom's little fireplace, sticks his head up
> the chimney, and grunts. "Still works." He looks back at you. "I'll take
> these ones up to my sleigh. Safest place in this whole cursed tower.
> You get the lady back."
>
> He scoops up Lerdo under one arm and Nartiik under the other, beckons
> Stavros, and
> they're gone up the chimney in a puff of soot.

- **He doesn't make it.** On the way, **Krampus's Workshop** catches him, and he **loses the hostages** there. He meets the party again in the Workshop. See [[9 - Floors 31-34 - Krampus's Workshop]].

> [!example] The way up: after Hans
> - **Where:** The stairs Hans fled up, at the back of the storeroom
> - **In the way:** Karl, on Floor 29
> - **Leads to:** Floor 29

---

## Floor 29: Karl

> The stairs open into a long, dark hallway hung with chains, where
> half the ceiling has come down. At the far end, a door stands open, and
> beyond it you can hear Serah crying out.
>
> Between you and the door, a tall man with long blond hair steps out of
> the shadows. He's holding a two-handed sword, and his eyes are fixed on
> McClane.
>
> "You killed my brother."
>
> He doesn't wait for an answer.

> [!bug] Elf on the Shelf: on a hanging chain
> - **Where:** Swinging gently on one of the chains hanging from the broken ceiling
> - **If it was still watching when they left Floor 28:** Kevin's voice over the PA, giggling: *"Ooh, Hans is SNEAKY."*

### Karl
- **[[Karl]]**, alone, as always. He's here to kill McClane, and to buy Hans time.
- **He targets McClane** first. Grommond can step in for the **duel** they've been building to.
- **The chains:** The hallway is full of hanging chains. A clever fighter can tangle Karl's sword in them, or swing on one.

```encounter
name: Floor 29 - Karl
party: Friends
players: true
creatures:
  - [[Karl], 40, 16]
  - [[John McClane], 44, 12, 0, ally]
```

### Karl "dies"
When Karl drops to 0 HP:

> Karl goes down hard, tangled in the hanging chains, swinging slowly
> above the floor. He doesn't move.

- **He isn't dead.** He'll be back on **Floor 30**, at the worst possible moment. Don't tell the players.

> [!example] The way up: the open door
> - **Where:** The open door at the end of the hallway
> - **In the way:** Karl
> - **Leads to:** Floor 30, where Hans has Serah

---

## Floor 30: The Window

> The 30th floor. A wide, empty study fit for a lord, with a wall of tall
> windows looking out over the snowy street. One of them has been smashed
> out, and the wind and snow are pouring in.
>
> Hans stands beside it, one arm around Serah, a knife at her throat.
> Behind him, past the broken glass, there's nothing but falling snow and
> mist.
>
> "Stop there. Thank you." He smiles. "Now. Let's make a trade. One of
> those golden tickets of yours, for her. That's all. One ticket, and you
> all go home happy."

> [!bug] Elf on the Shelf: on the windowsill
> - **Where:** Sitting on the sill of the smashed window, legs dangling over the drop, snow blowing past it
> - **If it was still watching when they left Floor 29:** Kevin's voice over the PA, uncertain for once: *"Is Karl... okay?"*

### The standoff
- **What Hans wants:** A **golden ticket**. He knows he's an echo. A ticket is the only way he'll ever be real.
- **He won't take a fake.** He knows exactly what a ticket looks like. *Change Self* or an illusion might work for a moment (he's an illusionist himself, so he gets a save at +2).
- **Giving him a ticket is a terrible idea.** That PC can't go home. (The Conductor's spares are only for those brought here against their will.)
- **Let the players try things.** Then McClane steps forward.

### McClane's move
This is the end of *Die Hard*, with McClane's Beretta in place of his gun.

> McClane raises his hands slowly, and walks forward, empty-handed. He's
> laughing, a little. Hans relaxes, just slightly, and smiles.
>
> "And what now, cowboy? Just another American who saw too many movies
> as a child? John Wayne? Rambo? Roy Rogers?"
>
> On McClane's back, stuck between his shoulder blades with a strip of
> sticky Christmas ribbon, is his little iron wand.
>
> "I was always kinda partial to Roy Rogers, actually," says McClane.
> "Happy trails, Hans."
>
> In one move, he rips the wand off his back and levels it.
>
> "Yippee-ki-yay, m—"
>
> The crack of lightning swallows the last word.

- **The line:** The thunder cutting off his last word keeps it table-friendly. If your table's happy with the full line from the movie, let McClane finish it.
- **The lightning bolt** hits Hans square in the chest. *(Use McClane's last charge. It's the only shot in the adventure that's guaranteed to hit.)*
- **Hans staggers back** through the smashed window, and as he goes, he grabs **Serah's wrist**.

### The fall
> Hans hangs out of the window over nothing, the snow whipping past him,
> one hand locked around Serah's wrist. Serah is braced against the
> window frame, sliding toward the edge.
>
> His eyes are wide. For the first time all night, he looks afraid.

- **Serah is being dragged out.** Somebody has to act fast.
- **Hans's grip is on her bracelet**, a little bracelet of painted wooden beads, one for each of her three children: **Addie, Maddie and Will**.
- **The way to save her** is the movie's: **unclasp the bracelet**. A PC (or McClane) gets one try: a Dex check, or a Pick Pockets roll for Ambrosis.

> The clasp gives. The bracelet slides off Serah's wrist, and Hans goes
> with it, still holding it, falling slowly backward into the snow and the
> mist.
>
> On his wrist, his watch flares with pale light, for a moment. Then it
> fades. It won't save him.
>
> He's gone.

- **Hans is lost in the Deep Ethereal,** forever, still reaching for a ticket.
- **Hans's watch** is a *Ring of Feather Falling* that won't work for a villain. It goes with him.
- **Serah lost her bracelet.** That's a real loss, and it's set up for later: see Payoff, below.

### Karl comes back
Give everyone one breath. Then:

> The study door bangs open. Karl staggers in, bloody, half-strangled,
> still alive, and he's already raising his sword over McClane's back.
>
> A sharp CRACK, and a flash.
>
> Karl drops.
>
> In the doorway of the elevator stands a heavyset man in the dark-blue
> uniform of the city watch, his old service crossbow still raised, hands
> shaking.
>
> "Hey, John," says Sergeant Al Powell. "Sorry I'm late."

- **Powell** saw the fire on **Floor 22** and decided he was done sitting in his car (see [[7 - Floors 21-25 - Elevator Shaft]]). He came into the tower and up the **express elevator**. He's an echo from *Die Hard*, and echoes follow their movie's script: in the movie, this is Powell's moment, so the plane lets him in for it.
- **His arc:** He hasn't drawn his weapon in years, not since a terrible mistake. He drew it for McClane.
- **McClane and Powell meet face to face** for the first time. McClane grins: *"Twinkies?"* Powell hands him one.
- **Powell stays behind** when the party moves on. *"Somebody's gotta watch the store."*
- **Serah stays with him.** She's had enough of the tower. The Midnight Express stops for her on its way up to the roof, and she's asleep aboard when the party boards (see [[10 - Floor 35 - Roof]]).

### Payoff: Serah's bracelet
In the [[11 - Epilogue - The Ride Home|Epilogue]], **Santa** can give it back: Serah wakes up on Christmas morning with the little bracelet of painted beads back on her wrist. *(Suggested; it's a small, lovely moment.)*

> [!example] The way up: the vault's fireplace
> - **Where:** Back down on Floor 28, the **storeroom's fireplace**, where Santa went. Its chimney climbs all the way up. *(Or the party can find a fireplace on this floor; every executive office has one.)*
> - **In the way:** Soot, and the cold coming down the chimney from above
> - **Leads to:** [[9 - Floors 31-34 - Krampus's Workshop]]. The chimney comes out in a corrupted version of Santa's own workshop.

---

# Appendix: Floors 26–30

> [!note] Reference material
> Everything below is reference for Gruber's Vault: the Elf's hiding spots, treasure, time, stat blocks and open items. The floor-by-floor play is above.

## The Elf on the Shelf

| Floor | Hiding spot |
|---|---|
| 26 | On Theo's console, between the monitors |
| 27 | Under the boardroom table |
| 28 | On the back of Serah's chair |
| 29 | Swinging on a hanging chain |
| 30 | On the sill of the smashed window |

- **Kevin's taunts** come over the vault's PA system.
- **Carries into the Workshop:** If the Elf on **Floor 30** is still watching when they leave, Kevin knows Hans is gone, and he's **frightened**. That goes in Floor 31's Elf box.
- **Rules:** See [[Elf on the Shelf]].

## Treasure

| Item | Where | What it does |
|---|---|---|
| **Bearer Bonds of Nakatomi** | Floor 26, in the vault | 640,000 gp on paper, but every greedy NPC goes after whoever holds them. Kevin escapes with them in the *Pure Action* ending. |
| **Hans's watch** | Lost, with Hans | A *Ring of Feather Falling* that won't work for a villain. It falls with him. |
| **Serah's bracelet** | Lost, with Hans | Painted wooden beads, one for each of her children (Addie, Maddie and Will). Santa can return it in the Epilogue. |

## Time Tracker

| Floor | Time |
|---|---|
| 26: The vault opens | 2 turns |
| 27: Santa | 2 turns |
| 28: The hostages | 2 turns |
| 29: Karl | 1 turn |
| 30: The window | 2 turns |
| **Total** | **About 9 turns** |

## Stat Blocks

- **Theo, Marco, and the rank and file:** [[Hans's Crew]], built on [[Hans's Henchman]]
- **Hans:** [[Hans Gruber]]
- **Karl:** [[Karl]] · stat block: [[Karl (Stat Block)]]
- **Santa:** [[Santa Claus]]
- **McClane:** [[John McClane]]

### Sgt. Al Powell
**No stats needed.** His one shot at Karl is scripted: it always hits. See [[Sgt. Al Powell]].
