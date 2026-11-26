# The Mine Under the Keyboard

Narration script for the 8088 Boot Mine animation.

- Narration length: about 430 words, roughly 3 minutes at a relaxed pace
- Current video length: 65 seconds (see "Timing" at the end)
- Style: short sentences and plain words, easy to follow for viewers whose first language is not English

## Cast

| Animal | Stands for | Made by | Job |
|---|---|---|---|
| Mole | 8088 CPU | Intel | The only one who digs |
| Gopher | BIOS in ROM | IBM | Tests the machine, fetches the first crate |
| Rat | DOS | Microsoft | Keeps the storeroom, loads files |
| Mouse | WordPerfect | Satellite Software International | The only one you see |

## Mine key

| In the mine | In the machine |
|---|---|
| Lantern | Control: who is running right now (the instruction pointer) |
| Elevator | One layer handing over to the next |
| Inclines | Interrupts: requests sliding down a layer |
| Stone room | ROM |
| RAM chamber | Working memory, empty at power-on |
| Storeroom and crates | The floppy disk and its files |

---

## Cold open

On screen: the full mine, dark, before the power comes on. Video 0:00, hold or freeze.

> It is 1982. You sit down at an IBM PC and flip the big red switch.
> About a minute later you are typing a letter in WordPerfect.
> What happened in that minute? To see it, we have to go underground.
> Think of the computer as a mine with four levels. One animal lives on each level.

## Scene 1: Power on

On screen: the lights come up, the mole wakes, the lantern rides the elevator up one level. Video 0:00 to 0:06.

> At the very bottom lives the mole. The mole is the processor, the Intel 8088.
> He is the only one in the mine who can dig. But he is blind.
> He knows one rule. When the power comes on, go to one fixed address and do what is written there.
> He lights a lantern and sends it up. Remember the lantern. Whoever holds it is giving the orders.

## Scene 2: Self test

On screen: the gopher runs to the RAM chamber, then to the disk storeroom. "memory OK", "drive OK", then a beep. Video 0:06 to 0:15.

> The lantern arrives one level up, in the gopher's room. The gopher is the BIOS.
> His room is carved in stone. That is ROM. It never forgets, even with the power off.
> The gopher checks the mine. Is the memory there? Is the disk drive there?
> One short beep means everything is fine.

## Scene 3: The first crate

On screen: the gopher carries the BOOT crate from the storeroom, up the elevator, into RAM, and leaves the lantern on it. Video 0:15 to 0:22.

> Now the gopher goes to the storeroom. The storeroom is the floppy disk.
> He takes only the first crate. It is called the boot sector, and it is tiny: 512 bytes.
> He carries it into the big empty chamber called RAM and leaves the lantern on top.
> His main job is finished. From now on he only answers calls.

## Scene 4: The rat wakes

On screen: the lantern crosses to the rat. The rat fetches the DOS crate and the prompt appears on the monitor. Video 0:22 to 0:33.

> The boot crate has one instruction inside: wake the rat.
> The rat is DOS, the operating system, written by Microsoft.
> The rat knows the storeroom. He knows which crate is which file and where each one sits.
> He hauls his own gear into RAM. Then he puts a prompt on the screen and waits for you.

## Scene 5: You type WP

On screen: "A>WP" appears on the monitor. The rat fetches the WP crate and sets the lantern on it. Video 0:33 to 0:43.

> You type W, P, and press Enter.
> The rat runs to the storeroom, finds the crate marked WP, and hauls it into RAM.
> Look at the storeroom. The outlines of the crates are still there.
> Loading a program means copying it. The original stays on the disk.

## Scene 6: The mouse takes over

On screen: the lantern rides to the top level and the mouse wakes. A blue request slides down all three inclines to the mole. Video 0:43 to 0:53.

> The lantern rides to the top level, and the mouse wakes up. The mouse is WordPerfect.
> She wants to draw a blank page on your screen. But she cannot dig.
> So she sends a request down the incline to the rat. The rat sends it down to the gopher.
> The gopher sends it down to the mole. And the mole does the work.

## Scene 7: Every keystroke

On screen: "Hello" appears letter by letter while requests slide down the inclines and the mole digs. Video 0:53 to 1:05.

> Now you type. Every key sends another request down the inclines, and the mole digs it out.
> That is the whole machine. One digger at the bottom. Three layers above him, deciding what he digs next.
> And here is the secret. The gopher, the rat, and the mouse are not really diggers at all.
> They are lists of instructions. The mole carries out every single one.

## Outro

On screen: hold the final frame.

> More than forty years later, your computer still starts the same way.
> The mine is deeper now and there are many more animals.
> But at the bottom there is still a mole, digging one instruction at a time.

---

## Timing

The narration runs about 3 minutes and the current video runs 65 seconds. Two ways to fit them:

1. Pause the video at the start of each scene while you speak, then let the scene play.
2. Re-render the video with each scene stretched to match the narration. Approximate targets:

| Scene | Now | Narration needs |
|---|---|---|
| Cold open | none | 20 s |
| 1. Power on | 6 s | 25 s |
| 2. Self test | 9 s | 22 s |
| 3. The first crate | 7 s | 24 s |
| 4. The rat wakes | 11 s | 24 s |
| 5. You type WP | 10 s | 20 s |
| 6. The mouse takes over | 10 s | 24 s |
| 7. Every keystroke | 12 s | 26 s |
| Outro | none | 14 s |

## Two simplifications, for the description or a pinned comment

- Keystrokes really travel upward. The keyboard interrupts the processor and the key is passed up to the program. The animation only shows requests going down.
- WordPerfect often skipped DOS and the BIOS and wrote directly to video memory for speed. In mine terms, the mouse dug her own shortcut to the screen.
