# Sessions 36 and 37 — A True Shot / Ten Thousand a Head

**Date:** 2026-12-27
**Driven by:** `chapters/36-a-true-shot.md` (Thane POV), `chapters/37-ten-thousand-a-head.md` (Korroc POV) and their session notes
**Live page:** `/wrath` (route served from `G:\Projects\games\src\app\wrath\page.tsx`)

**This pass covers two sessions.** Session 36 had no web pass of its own because the next game was the following day. There is no `update36.md`.

**No level or tier change.** The Vanguard header stays `Level 13 Gestalt · Mythic 5`; the footer stays `Book 4 of 6 · Mythic Tier 5 · Level 13`.

---

## What changed

### `G:\Projects\games\src\app\wrath\page.tsx`

**Campaign Arc Status — session header**
- Top label: `Session XXXV — Three Nights to Wait` → **`Session XXXVII — A Price on Four Names`**
- Gold title: `What He Would Fetch` → **`Ten Thousand a Head`** (the chapter title)

**Campaign Arc Status — narrative paragraph**
- Replaced: the Rapture of Rupture and Vellexia's good word, the bounty, the eight hunters, and the walk to Battlebliss. No inline spans.

**Campaign Arc Status — Terendelev card (refreshed)**
- New quote about her last act, catching four strangers and leaving each a scale. Only the end touches the present: someone has asked for all four, and they are not for sale.

**Campaign Arc Status — four party cards (all replaced; each carries one beat or more from both sessions, except Korroc's, which is all Session 37)**
- **Caleth, "The One Who Said No":** inventing his friends' talents; refusing the scales; the dome; *fall down*.
- **Nageru, "The Target":** the caught arrow; Vellexia's offer; the bolts thrown back; the man nobody else sees.
- **Thane, "The True Shot":** the arrow; ink on his thumb; the shroud; the arena's rules.
- **Korroc, "The One Who Stood Still":** rooted in the street; the demon he could not hold; last words for eight; the incense; the axe.

**Campaign Arc Status — milestone box**
- Status title: `Three Nights to Battlebliss` → **`At the Gates of Battlebliss`**
- Subtitle: → **`Alushinyrra · Four gates · Four groups of five`**
- Summary replaced with the arena's rules and the loose threads. Inline spans on **Gelderfang** and **Minagho**.
- Footer values unchanged. The comment above the tier span now reads "unchanged Sessions 34 to 37".

**Kept off the page:** whether Minagho lived; the Riftwarden Council's plan and the silence between Korroc and Thane about it; what Korroc prayed about; why Thane wanted the shroud; Caleth acting strangely; how the last hunter died; game terms.

---

## Files NOT touched
- **The Vanguard header and cards.** No level or tier change. The "Character Sheet" links open PDFs from the vault, which this pass did not check or replace.
- **Theater of War (pins, briefing, Commander's Note).** Written from what Drezen can know, and Drezen still has no word of the knights.
- **`{/* FROM THE WAR CHRONICLE */}`** auto-loads the latest dispatch from the API; chapters are posted there separately.
- **Hero, Worldwound divider, Kenabres section, Visions galleries:** static.

---

## Verification

1. Run the `games-dev` configuration (port 3000) and open `http://localhost:3000/wrath`.
2. Vanguard header: **LEVEL 13 GESTALT · MYTHIC 5**.
3. Label: **SESSION XXXVII — A PRICE ON FOUR NAMES**. Gold title: **Ten Thousand a Head**.
4. Cards: **THE ONE WHO SAID NO / THE TARGET / THE TRUE SHOT / THE ONE WHO STOOD STILL**.
5. Milestone: **AT THE GATES OF BATTLEBLISS**. Footer: **BOOK 4 OF 6 | MYTHIC TIER 5 | LEVEL 13**.
6. Word-jam check: *"meet Gelderfang. Aravashnial"* and *"signed Minagho. The gates"* read with normal spacing.
7. **Results this pass:** the rendered text was read back from the running page and steps 2–6 check out. No console errors. `tsc --noEmit` is clean.

---

## Cross-references

- Design pattern: `wrath-story-book/memory/webpage-session-section.md`
- Chapters: `wrath-story-book/chapters/36-a-true-shot.md`, `37-ten-thousand-a-head.md`
- Session notes: `wrath-story-book/sessions/session36.md`, `session37.md`
- Mission canon: `wrath-story-book/memory/midnight-fane-and-the-abyss-mission.md`
- The bounty: `wrath-story-book/memory/minagho-bounty.md`
- Level: `wrath-story-book/memory/mythic-tiers-personal-quests.md`
