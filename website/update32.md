# Session 32 — No Longer Mine

**Date:** 2026-11-28 (session Saturday)
**Driven by:** `chapters/32-no-longer-mine.md` (Caleth POV) and `sessions/session32.md`
**Live page:** `/wrath` (route served from `G:\Projects\games\src\app\wrath\page.tsx`)

**No level or tier change.** Still **Level 12, all four Mythic 5**: the Vanguard header stays `Level 12 Gestalt · Mythic 5`, no per-card `tier`, footer `Mythic Tier 5 · Level 12`. Still **Book 4 of 6**.

**Story date:** dates on the site are now taken as entered (the off-by-one fix of 2026-11-22). If a War Chronicle entry is posted for this chapter, date it **Saturday 2026-11-28**, the real session day.

---

## What changed

### `G:\Projects\games\src\app\wrath\page.tsx`

**Campaign Arc Status — session header**
- Top label: `Session XXXI — The Midnight Fane` → **`Session XXXII — The Sword Given Back`**
- Gold title: `The Face I Wear` → **`No Longer Mine`** (the chapter title)

**Campaign Arc Status — narrative paragraph**
- Replaced: the woman in Iomedae's armor and her pitch (Baphomet, the goddess's visit "a dream", dozens of heroes); the serpent; the demon behind the fall of Kenabres walking in, and demons dying by the rift instead of going home; the real Yaniel in the cupboard; the sword given away. Inline span `Yaniel` with `{" "}` on both sides.
- **Yaniel is now named on the page.** Last week she was kept off it to protect the cliffhanger; the chapter resolves it. Minagho is described here and named in the status box.

**Campaign Arc Status — Terendelev card**
- **Considered and left unchanged.** The quote (a century as a plain woman; *"she was better than she looked, not worse"*) is about faces that are not what they seem, and this session's enemy wore a hero's face. It still passes the card's hard rule. A refresh toward "a gift given away" (her scales, Yaniel's sword) was considered and dropped because it would drift into a Yaniel recap.

**Campaign Arc Status — four party cards (all replaced)**
- **Caleth — "The One It Answered"**: the lie in a dead man's name, the still face at *"a dream"*, naming Minagho, cold to fire, the incubus on the glaive, the gentle no to the demon, and Radiance handed back: *it is yours.*
- **Nageru — "The One Who Held the Door"**: the hill giant in five blows, the doorway with the demon at his shoulder, the incubus off the glaive, the step that would not come near the rift, and carrying the paladin out before the argument ended.
- **Thane — "The One Who Knew Her Face"**: the Welcomer's blessing, the serpent-woman's throat, the knife in Minagho's back (she died rather than went home), the second portable hole, and the husk in the cupboard he knew by the bones of her face.
- **Korroc — "The One Who Woke Her"**: the axe in his cousin's belt, "no demon" (and he was right), the punishment he took, the serpent pinned, the flat of the hammer, and the curse prayed off so Yaniel opened her eyes.
- Lengths in line with the Session 31 set. **Kept off the page:** Caleth's Ch 15 wound under *"probably a dream"* and under the cambion decision, the uncle, Korroc's Kenabres cellar and the unlaid life link, and Radiance's game statistics.

**Campaign Arc Status — milestone box**
- Status title: `Inside the Midnight Fane` → **`The Laboratory Taken`**
- Subtitle: → **`Minagho dead · Yaniel freed · Radiance given`**
- Summary replaced: the elixir room taken, the bowl burst, the brewer dead and Minagho beside him (inline span, `{" "}` on both sides), bodies where demons should have vanished; incubi fled to warn the mistress; Yaniel at the Queen's camp with the Queen beside her; the party healed, the rift still ahead.
- **Footer unchanged:** `Book 4 of 6 | Mythic Tier 5 | Level 12`.

---

## Files NOT touched

- **Theater of War — Citadel Drezen pin, sidebar briefing and Commander's Note.** Considered and left alone: nothing in Session 32 happens at Drezen, and Irabeth does not yet know Yaniel is alive. *(When she learns it — she is wearing Yaniel's armor — the Commander's Note is the natural place.)* The other six pins are unchanged; no Midnight Fane pin (off this regional map, as noted in update31).
- **The Vanguard section (~lines 115–160)** — no level or tier change; header and sync comment still correct.
- **`{/* FROM THE WAR CHRONICLE */}`** — auto-loads the latest dispatch from `/api/stories?campaign=wrath&limit=1`.
- **Hero, Worldwound divider, Kenabres section, Visions galleries** — static.
- **`.codex-remote-attachments/`** — untracked, left alone as before.

---

## Verification

1. Run the games site with the `games-dev` configuration (port 3000) and open `http://localhost:3000/wrath`.
2. **The Vanguard** header: **LEVEL 12 GESTALT · MYTHIC 5**.
3. **Campaign Arc Status** label **SESSION XXXII — THE SWORD GIVEN BACK**; gold title **No Longer Mine**.
4. Cards: **THE ONE IT ANSWERED / THE ONE WHO HELD THE DOOR / THE ONE WHO KNEW HER FACE / THE ONE WHO WOKE HER**.
5. Milestone **THE LABORATORY TAKEN**; footer **BOOK 4 OF 6 | MYTHIC TIER 5 | LEVEL 12**.
6. Word-jam check: *"was the real Yaniel — dried to a husk"* and *"on the floor Minagho — with bodies"* read with normal spacing.
7. **Results this pass:** the rendered text of the whole Campaign Arc Status section was read back from the running page and matches the source; steps 3–6 check out; **no console errors.** `npx tsc --noEmit` reports one error, in the generated `.next/dev/types/validator.ts` (the dev server's own output), none in `page.tsx`.

---

## Cross-references

- Design pattern: `wrath-story-book/memory/webpage-session-section.md`
- Chapter: `wrath-story-book/chapters/32-no-longer-mine.md`
- Session notes: `wrath-story-book/sessions/session32.md`
- Mission canon: `wrath-story-book/memory/midnight-fane-and-the-abyss-mission.md`
