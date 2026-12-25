# Session 35 — What He Would Fetch

**Date:** 2026-12-24
**Driven by:** `chapters/35-what-he-would-fetch.md` (Nageru POV) and `sessions/session35.md`
**Live page:** `/wrath` (route served from `G:\Projects\games\src\app\wrath\page.tsx`)

**No level or tier change.** The Vanguard header stays `Level 13 Gestalt · Mythic 5`; the footer stays `Book 4 of 6 · Mythic Tier 5 · Level 13`.

---

## What changed

### `G:\Projects\games\src\app\wrath\page.tsx`

**Campaign Arc Status — session header**
- Top label: `Session XXXIV — The City That Is Not at War` → **`Session XXXV — Three Nights to Wait`**
- Gold title: `Gold Is Gold` → **`What He Would Fetch`** (the chapter title)

**Campaign Arc Status — narrative paragraph**
- Replaced: the nine collectors, Nocticula's invitation-only rule, the challenge at Battlebliss, and the Fleshmarkets. No inline spans.

**Campaign Arc Status — Terendelev card (refreshed)**
- New quote about her asking Kenabres for nothing, and standing in the road on the day without asking whether it would be enough. Only the last sentence touches the present (*"where to stand, and when to put a foot out"*), per the card's rule that it is always about her.

**Campaign Arc Status — four party cards (all replaced)**
- **Caleth, "The One Who Gave the Name":** playing the slaver along; the answered touch; the bounty; the false wand; *Knights of the Fifth Crusade*.
- **Nageru, "The Attraction":** being priced; one blow; the net; empty hands; the auction; the foot.
- **Thane, "The Knife in the Crowd":** vanishing on the stairs; six coats and no names; reading the champion; silence at the auction.
- **Korroc, "The One Who Woke First":** the half-share renewed each morning, this time in front of everyone; the tickets; the dwarf in the arena.

**Campaign Arc Status — milestone box**
- Status title: `In the City of Nocticula` → **`Three Nights to Battlebliss`**
- Subtitle: → **`Alushinyrra · A challenge accepted · A square in ruins`**
- Summary replaced. Inline spans on **Gelderfang** and **Battlebliss**, with `{" "}` between them and the next words.
- Footer values unchanged. The comment above the tier span now reads "unchanged Sessions 34 and 35".

**Kept off the page:** the Riftwarden Council's plan (Thane and Aravashnial still have not been told); that Aravashnial is Caleth's uncle; Nageru's private thoughts about the doppelganger and the caravan; Korroc's extra breath over Aravashnial; game terms. That Aravashnial cast the monkeys is only implied.

---

## Files NOT touched
- **The Vanguard header and cards.** No level or tier change.
- **Theater of War (pins, briefing, Commander's Note).** Written from what Drezen can know, and Drezen still has no word of the knights.
- **`{/* FROM THE WAR CHRONICLE */}`** auto-loads the latest dispatch from the API; the Ch 35 entry gets posted there separately.
- **Hero, Worldwound divider, Kenabres section, Visions galleries:** static.

---

## Verification

1. Run the `games-dev` configuration (port 3000) and open `http://localhost:3000/wrath`.
2. Vanguard header: **LEVEL 13 GESTALT · MYTHIC 5**.
3. Label: **SESSION XXXV — THREE NIGHTS TO WAIT**. Gold title: **What He Would Fetch**.
4. Cards: **THE ONE WHO GAVE THE NAME / THE ATTRACTION / THE KNIFE IN THE CROWD / THE ONE WHO WOKE FIRST**.
5. Milestone: **THREE NIGHTS TO BATTLEBLISS**. Footer: **BOOK 4 OF 6 | MYTHIC TIER 5 | LEVEL 13**.
6. Word-jam check: *"against Gelderfang, the eight-foot"* and *"champion of Battlebliss. It is"* read with normal spacing.
7. **Results this pass:** the rendered text was read back from the running page and steps 2–6 check out. No console errors. `tsc --noEmit` is clean across the whole repo.

---

## Cross-references

- Design pattern: `wrath-story-book/memory/webpage-session-section.md`
- Chapter: `wrath-story-book/chapters/35-what-he-would-fetch.md`
- Session notes: `wrath-story-book/sessions/session35.md`
- Mission canon: `wrath-story-book/memory/midnight-fane-and-the-abyss-mission.md`
- Korroc's half-share: `wrath-story-book/memory/korroc-half-share-renewed-each-morning.md`
- Level: `wrath-story-book/memory/mythic-tiers-personal-quests.md`
