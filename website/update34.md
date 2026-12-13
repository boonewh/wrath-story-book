# Session 34 — Gold Is Gold

**Date:** 2026-12-13 (pass written the day after the 2026-12-12 session)
**Driven by:** `chapters/34-gold-is-gold.md` (Caleth POV) and `sessions/session34.md`
**Live page:** `/wrath` (route served from `G:\Projects\games\src\app\wrath\page.tsx`)

**No level or tier change.** The party is still **Level 13, all four Mythic 5** (Will: no advancement in Session 34). The Vanguard header stays `Level 13 Gestalt · Mythic 5`; the footer stays `Book 4 of 6 · Mythic Tier 5 · Level 13`.

**Branch note:** the games repo was sitting on `codex/tracker-sonnet-5-5`, which matched `origin/main` exactly. It was fetched and switched to `main` (fast-forwarded to `origin/main`, `2fa5ddb`) before editing.

---

## What changed

### `G:\Projects\games\src\app\wrath\page.tsx`

**Campaign Arc Status — session header**
- Top label: `Session XXXIII — The Door Shut Behind Them` → **`Session XXXIV — The City That Is Not at War`**
- Gold title: `The Line of Dwarves` → **`Gold Is Gold`** (the chapter title)

**Campaign Arc Status — narrative paragraph**
- Replaced. It covers the way home in Caleth's bag, named so everyone knew and then left unused; the climb into the Vazglar jungle under the oversized moon, the footprints that would not hold still and the trail growing shut; the ruined shrine answering a blanket, a kiss, a little blood and a prayer; and Nocticula's city at peace. It ends on *"Gold, it turned out, was gold."* No inline spans.

**Campaign Arc Status — Terendelev card (refreshed)**
- New quote: she walked Kenabres's markets for years in a borrowed shape, paying what she was asked, never a stranger in a city that did not know what she was. Last clause: *"Her knights are strangers now, in a city that has never heard her name."*
- Checked against the card's hard rule: every sentence but the last clause is about her. Delete her name and it does not read as a Session 34 recap.

**Campaign Arc Status — four party cards (all replaced)**
- **Caleth, "The One Who Chose the Road":** splinted, with three words of magic left and one always ready; telling them about the way home and the mission; reading the shrine in old Abyssal; walking first into the city; dinner from a succubus; *bricks, a great many bricks*; his hands back, and a light.
- **Nageru, "The One Who Read It":** the jungle listening; horns in the back and seven blows; the kiss on the statue (*say nothing*); asking the way to Nocticula and being told to get in line; the pickpocket and the two pulled punches; reading the scroll that set Caleth's bones.
- **Thane, "Everybody's Pockets":** his cousin's footprints moving; the kalavakus knifed four times; blood on a statue; shoving Marr through the portal and sheathing his sword; the stolen purse taken back; one honest man in a demon's tavern; counting out the fortune and the two-holes grumble.
- **Korroc, "The One Who Carries Half":** the link laid on two more chests (written so it does not reveal that he had been holding off on Aravashnial); Fiendsplitter talking all the way, pleased only by vines; no heart to the Abyss to break; the succubus turned away in four words; the right scroll chosen and not readable by him; his own name in the register.
- **Kept off the page:** Marr's report and the Council's plan (the status box only says the paladin "had something to tell them about the Riftwardens"); the uncle; the long pause before the link; Caleth's small unease about Aravashnial's prayer; the gold figure; game terms (no "plane shift," "regeneration," "detect alignment").

**Campaign Arc Status — milestone box**
- Status title: `Stranded in the Abyss` → **`In the City of Nocticula`**
- Subtitle: → **`Alushinyrra · Caleth's hands mended · A way home, unused`**
- Summary replaced:
  - the four, Aravashnial and one young paladin in a third-floor inn room in **Alushinyrra** (inline span, `{" "}` both sides), at nearly twice Kenabres's prices for no reason anyone can find
  - the road to Nocticula runs through **Vellexia** (inline span, `{" "}` both sides) at the Rapture of Rupture in the high city; they've been told to get in line
  - a succubus in the street has marked them as newcomers
  - Thane has taken the elf out to see the city; the others stayed, and the young paladin had something to tell them about the Riftwardens
- Footer values unchanged. The comment above the tier span now reads "…Level 13 from Session 33; unchanged Session 34".

---

## Files NOT touched
- **The Vanguard header and cards.** No level or tier change; there are no per-card tiers.
- **Theater of War (map pins, sidebar briefing, Commander's Note).** Considered and left. They are written from what Drezen can know, and Drezen still has had no word of the knights: Session 34 happened entirely in the Abyss. The Session 33 follow-up text ("Drezen has had no word of the knights") is still true. There is no Abyss pin on this regional map.
- **`{/* FROM THE WAR CHRONICLE */}`** auto-loads the latest dispatch from the API; the Ch 34 entry gets posted there separately.
- **Hero, Worldwound divider, Kenabres section, Visions galleries:** static.
- **`.codex-remote-attachments/`:** untracked, left alone as before.

---

## Verification

1. Run the games site with the `games-dev` configuration (port 3000) and open `http://localhost:3000/wrath`.
2. The **Vanguard** header should still read **LEVEL 13 GESTALT · MYTHIC 5**.
3. **Campaign Arc Status** label: **SESSION XXXIV — THE CITY THAT IS NOT AT WAR**. Gold title: **Gold Is Gold**.
4. Cards: **THE ONE WHO CHOSE THE ROAD / THE ONE WHO READ IT / EVERYBODY'S POCKETS / THE ONE WHO CARRIES HALF**.
5. Milestone: **IN THE CITY OF NOCTICULA**. Footer: **BOOK 4 OF 6 | MYTHIC TIER 5 | LEVEL 13**.
6. Word-jam check: *"an inn in Alushinyrra that costs"* and *"a woman named Vellexia at a house"* should read with normal spacing.
7. **Results this pass:** the rendered text of the Vanguard header and the whole Campaign Arc Status section was read back from the running page and matches the source; steps 2–6 check out, with no word-jams. **No console errors.** `tsc --noEmit` reports nothing in `src/app/wrath/page.tsx`. ⚠ It does now report errors elsewhere that predate this pass: `@playwright/test` missing in `playwright.config.ts` and `tests/browser/upgrade.spec.ts`, and a `retry` option in `src/lib/supabase.ts`. The Session 23 note said tsc was clean, so these came in with later, unrelated work.

---

## Cross-references

- Design pattern: `wrath-story-book/memory/webpage-session-section.md`
- Chapter: `wrath-story-book/chapters/34-gold-is-gold.md`
- Session notes: `wrath-story-book/sessions/session34.md`
- Mission canon: `wrath-story-book/memory/midnight-fane-and-the-abyss-mission.md`
- The Council plot: `wrath-story-book/memory/riftwarden-council-in-drezen.md`
- Caleth's arms: `wrath-story-book/memory/caleth-hands-crushed.md`
- Level: `wrath-story-book/memory/mythic-tiers-personal-quests.md`
