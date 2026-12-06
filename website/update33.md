# Session 33 — The Line of Dwarves

**Date:** 2026-12-05 (session Saturday)
**Driven by:** `chapters/33-the-line-of-dwarves.md` (Korroc POV) and `sessions/session33.md`
**Live page:** `/wrath` (route served from `G:\Projects\games\src\app\wrath\page.tsx`)

**⚠ LEVEL CHANGE: the party is Level 13.** Mythic tiers are unchanged: all four are still **Mythic 5**. The Vanguard header is now `Level 13 Gestalt · Mythic 5`, there is still no per-card `tier`, and the footer reads `Mythic Tier 5 · Level 13`. Still **Book 4 of 6**.

**Andrew was absent** (Nageru's player). Nageru's beats on the page come from the chapter, where he was written in for continuity.

**Story date:** the War Chronicle entry for this chapter is already posted, dated **December 5, 2026**, which matches the session day.

---

## What changed

### `G:\Projects\games\src\app\wrath\page.tsx`

**The Vanguard — level line**
- Header span: `Level 12 Gestalt · Mythic 5` → **`Level 13 Gestalt · Mythic 5`**
- Sync comment updated to "As of Session 33 … (Level 13, Mythic 5)".

**Campaign Arc Status — session header**
- Top label: `Session XXXII — The Sword Given Back` → **`Session XXXIII — The Door Shut Behind Them`**
- Gold title: `No Longer Mine` → **`The Line of Dwarves`** (the chapter title)

**Campaign Arc Status — narrative paragraph**
- Replaced. It now covers clearing the rest of the Fane (the barracks, the potion stores, the slide nobody took), the self-mending machine grinding crystal to dust, the trip through to the Abyss and back for the Queen, the two plates read across the rift, the attack on both casters, and the rift closing badly. No inline spans.

**Campaign Arc Status — Terendelev card (refreshed)**
- New quote: she could have flown; she stayed between the wardstone and what came down on it, and held that place until nothing was left of her. The last clause ties to the knights learning what holding a place like that costs. This echoes Korroc as a wall and Caleth holding the rift, without naming either.
- Checked against the card's hard rule: every sentence is about her except the last clause. Delete her name and it does not read as a Session 33 recap.

**Campaign Arc Status — four party cards (all replaced)**
- **Caleth, "The One Who Held It Shut":** the fire ward against his own fire, Radiance's ring of light breaking the silence and the machine, the lake fumes, reading the plate in step with a frightened stranger and dragging him back, and the rift closing on his hands.
- **Nageru, "The One Who Kept the Back Door":** the giant that looked at him and went home, the bebilith alone ("very fast"), holding the back passage and letting two vrocks pass, and holding Caleth still ("breathe, my friend").
- **Thane, "The One Who Stood in Front":** the silent giant, the false door's runes, being insulted by the machine, standing in front of the nalfeshnee and blinking out of its jaws, the vrock from behind, digging out the survivors. Ends on "Welcome to the Abyss."
- **Korroc, "The One the Stone Answered":** bait in the doorway and enjoying the giants, standing on dead stone, the shield still coming up while his mind was taken, the shield across Caleth's belly ("the stone said no"), and setting the arms in the dark.
- **Kept off the page:** what Korroc saw in the vision (the clean faces, the Kenabres cellar); the unlaid life link; the uncle; Ostrane's name; the paladins' details beyond the status box; game terms.

**Campaign Arc Status — milestone box**
- Status title: `The Laboratory Taken` → **`Stranded in the Abyss`**
- Subtitle: → **`The rift closed · Caleth's hands crushed · Aravashnial on the wrong side`**
- Summary replaced:
  - the rift gone and plain stone where it burned, with the four on the far side
  - Caleth's hands, and the bones set by hand because no prayer sets a bone
  - what came through: a paladin who lived, one who did not, part of a third, and **Aravashnial** (inline span with `{" "}` on both sides)
  - Arueshalae left behind with the Queen; Yaniel in Drezen
  - one passage up toward the Midnight Isles
- Footer: `Level 12` → **`Level 13`**. The comment above the tier span now notes Level 13 from Session 33. Book (4 of 6) and Mythic Tier (5) are unchanged.

---

### Follow-up (same day, at Will's request): Theater of War

The first pass left these alone. Will pointed out that they still described Session 31, so they are now updated:

- **Citadel Drezen map pin (hover tooltip):**
  - Before: the impostor in the cell; the Queen came and went west.
  - Now: the impostor still in the cell; the knights went west with the Queen to the **Midnight Fane**; the first one back was one of her wizards, alone, bringing **Yaniel** to the infirmary.
- **Sidebar briefing, "Citadel Drezen":**
  - Before: the impostor caught; the Queen arrived and left.
  - Now: the knights are 240 miles west at the Midnight Fane, where the Queen meant to close a door into the Abyss, and went in wearing the enemy's marks. A Tolland folded into the courtyard with Yaniel, alive and in the infirmary. **Drezen has had no word of the knights.**
- **Commander's Note (Irabeth):** rewritten. A wizard she can't tell from his brother brings in a woman in a blanket and tells her the name. *"I am wearing her armor."* She hasn't decided what to say to Yaniel when she wakes, and hasn't taken the armor off. The wizard only knows the knights were inside the Fane and going deeper. *"So I wait, and I keep their fortress, and I keep her."*
- **Kept to what Drezen can know.** The Tolland left the Queen's camp while the party was still clearing the Fane, so the closing of the rift, the stranding and Caleth's hands are not mentioned here.
- **The map image and the other six pins:** unchanged. There is no Fane or Abyss pin; both are off this regional map.

---

## Files NOT touched
- **The Vanguard cards.** Only the header line changed; there are no per-card tiers.
- **`{/* FROM THE WAR CHRONICLE */}`** auto-loads the latest dispatch. It already shows *The Line of Dwarves*, December 5, 2026.
- **Hero, Worldwound divider, Kenabres section, Visions galleries:** static.
- **`.codex-remote-attachments/`:** untracked, left alone as before.

---

## Verification

1. Run the games site with the `games-dev` configuration (port 3000) and open `http://localhost:3000/wrath`.
2. The **Vanguard** header should read **LEVEL 13 GESTALT · MYTHIC 5**.
3. **Campaign Arc Status** label: **SESSION XXXIII — THE DOOR SHUT BEHIND THEM**. Gold title: **The Line of Dwarves**.
4. Cards: **THE ONE WHO HELD IT SHUT / THE ONE WHO KEPT THE BACK DOOR / THE ONE WHO STOOD IN FRONT / THE ONE THE STONE ANSWERED**.
5. Milestone: **STRANDED IN THE ABYSS**. Footer: **BOOK 4 OF 6 | MYTHIC TIER 5 | LEVEL 13**.
6. Word-jam check: *"part of a third, and Aravashnial — dug out alive"* should read with normal spacing.
7. **Results this pass:** the rendered text of the Vanguard header and the whole Campaign Arc Status section was read back from the running page and matches the source. Steps 2–6 check out. **No console errors.**

---

## Cross-references

- Design pattern: `wrath-story-book/memory/webpage-session-section.md`
- Chapter: `wrath-story-book/chapters/33-the-line-of-dwarves.md`
- Session notes: `wrath-story-book/sessions/session33.md`
- Mission canon: `wrath-story-book/memory/midnight-fane-and-the-abyss-mission.md`
- Caleth's arms: `wrath-story-book/memory/caleth-hands-crushed.md`
- Level: `wrath-story-book/memory/mythic-tiers-personal-quests.md`
