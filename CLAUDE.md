# CLAUDE.md — Wrath of the Righteous Campaign Blog

## ⚠ WHO IS YOUR USER? (check this first)

This repo has two kinds of contributor and they get different instructions.

- **The author (Will).** Everything below this section is for you. Proceed.
- **The GM (campaign Game Master, repo contributor).** **Stop and read [CLAUDE-GM.md](CLAUDE-GM.md) instead, and follow it — it overrides this file wherever they conflict.** She does not write chapters; she supplies session notes, settles the canon questions this project has deliberately left open, and corrects the game-world facts. The chapter-writing pipeline below is **not** her workflow.

If you do not know which one you're talking to, **ask before writing anything.** The clone is identical either way; only the person differs.

---

## Model Architecture Rule

**ONE agent does everything. Opus reads, researches, decides, and writes. No hand-offs.**

- The main agent is **Opus**. It does the session-note reading, the canon research, the POV decision, the continuity checking, the chapter prose, the canon updates, and the web updates — all of it, in one continuous context. *(Image prompts and songs used to be on this list and are now deprecated — see steps 13 and 14 below.)*
- **Do NOT spawn sub-agents for creative work.** Do not spawn a "chapter-writer," a "song-writer," a "canon-keeper," or a "continuity-checker." The hand-off was the problem: the writing agent arrived with less context than the agent that did the reading, and the prose paid for it.
- Only use the Agent tool if the user explicitly asks for it.

*(Changed 2026-08-09. The project previously ran Sonnet-orchestrates / Opus-writes. Briefing a fresh Opus with a summary of research it did not itself do lost too much — the researching agent knows which details matter and why, and that knowledge does not survive being compressed into a prompt. One agent, whole context, start to finish.)*

## Project Overview

Long-running creative writing project adapting weekly Pathfinder *Wrath of the Righteous* RPG sessions into novel-style fantasy prose. Each chapter is published as a blog entry on a separate web project (see Cross-Project Relationship below). Final length: approximately 60 chapters across the Wrath of the Righteous adventure path.

Party plays Saturdays. Blog gets written between sessions.

**Read [README.md](README.md) and [style-guide.md](style-guide.md) at the start of every session for the full project brief.**

## Repository Layout

```
wrath-story-book/
├── CLAUDE.md                    # This file
├── README.md                    # Project brief + chapter-writing process
├── style-guide.md               # Prose rules (READ BEFORE writing creative prose)
├── chapters/                    # Published chapters (NN-short-title.md; interludes are NN.5-)
├── characters/                  # PC + NPC reference files (canon source-of-truth)
│                                #   + chapter19-letters.md (the Ch 19 letters, full text)
├── lore/                        # factions.md, items.md, kenabres.md, worldwound.md, timeline.md
├── sessions/                    # Raw GM session notes (input to chapters)
├── character_sheets/            # The four PCs' sheets as PDFs (Level 13, Dec 2026)
├── songs/                       # Suno song lyrics (record only — songs deprecated after Session 23)
├── images/                      # Image generation prompts per session
├── website/                     # Per-session changelog of live-site updates
└── memory/                      # Claude memory system (persistent notes)
```

## Cross-Project Relationship

The live blog lives in a **separate repository** at `G:\Projects\games\`. Built with Next.js + TipTap. The relevant page is `src/app/wrath/page.tsx` (route: `/wrath`). The page has a section labeled `{/* CAMPAIGN ARC STATUS — REPLACE-NOT-APPEND ... */}` that must be updated per session.

When the blog page is updated, a matching `website/updateN.md` changelog file is written in *this* repo. Pattern set by `website/update4.md` — top matter, what changed (grouped by file path), files NOT touched, verification steps, cross-references.

⚠ **As of Session 24 tiers have DIVERGED again, so the page is back in the per-card shape:** the Vanguard header shows **level only** ("Level 11 Gestalt"), **each Vanguard card carries its own `tier`**, and the milestone footer shows a **range** ("Mythic Tier 4–5 · Level 11"). *(Sessions 22–23 had level and tier together in the header, "Level 10 Gestalt · Mythic 4".)* The Campaign Arc Status milestone footer shows **Book / Mythic Tier / Level**. **The two must stay in sync**; an inline code comment marks both. *(Session 21 briefly split tier onto the individual Vanguard cards because tiers had diverged; Session 22 brought all four level again and the per-card field was removed. If they ever diverge again, restore the per-card `tier` and a footer range.)* **As of the Session 24 pass: Level 11; Nageru, Thane and Korroc Mythic 5; Caleth Mythic 4.** **✔ Session 29 web pass DONE: all four Level 12, Mythic 5 — the page is back to the single header ("Level 12 Gestalt · Mythic 5"), no per-card `tier`, footer "Mythic Tier 5 · Level 12".** See `memory/mythic-tiers-personal-quests.md`. Changelogs exist for sessions 4, 7, 9, 10, 11, 12, 13, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34 and 35. **Session 34 and 35 web passes DONE** (no level/tier change). **⚠ Session 36: NO WEB PASS, by Will's choice (2026-12-26)** — played again the next day; the next web pass covers both sessions. **Session 37: canon pass done, web pass still to do (covers 36 and 37).** **Session 31 web pass DONE: footer now Book 4 of 6** (Book 4, The Midnight Isles). **Session 32 web pass DONE** (no level/tier change; Yaniel now named on the page). **✔ Session 33 web pass DONE: LEVEL 13** — header "Level 13 Gestalt · Mythic 5", footer "Mythic Tier 5 · Level 13".

## Canon Hierarchy

When facts conflict, this is the priority order:

1. **The latest chapter file in `chapters/`** — published prose is canon
2. **The character files in `characters/`** — source-of-truth for PC/NPC details
3. **The lore files in `lore/`** — factions, items, places, the Worldwound
4. **Memory files in `memory/`** — supplementary context and do-not-reveal flags
5. **README.md and style-guide.md** — project rules

If any of these contradict each other, **flag it to the user**; do not silently choose.

## Memory System

**The project's canon memory lives in this repo, at `memory/`**, indexed by `memory/MEMORY.md`. It is committed to git and survives machine failures. **Always read `memory/MEMORY.md` early in a session**, then read the files it points at.

There is also a machine-local Claude memory store at `C:\Users\boone\.claude\projects\G--Projects-wrath-story-book\memory\`. It is NOT backed up and was wiped by the August 2026 Windows reinstall — treat it as scratch. **Anything that matters to the campaign goes in the repo's `memory/`.**

Current repo memory files (48, plus the index). **`memory/MEMORY.md` is the authoritative index and is kept current — read it, not this list, for the live wording.**

*Character and craft:*
- `aravashniel-riftwarden.md` — **⚠ Interlude 3: Aravashnial is a Riftwarden FIELD AGENT, and it is public. The old "elder" rank is retired.** Family from Kyonin. *(Filename misspells his name; the file's content is correct.)*
- `korroc-stonelord.md` — Korroc's Stonelord paladin archetype + literal stone-in-veins
- `nageru-not-golden-skin.md` — Nageru's skin is bronze, NOT golden (recurring image-prompt error)
- `chapter-1-origin.md` — Ch 1 predates the POV-by-stakes system; quirks are intentional
- `webpage-session-section.md` — Design pattern for the live blog Campaign Arc Status section
- `session-4-prep.md` — Notes from the May 2026 character-file canon-correction pass

*The Stonevein family (read all five together — they supersede each other in sequence):*
- `stonevein-family-question.md` — **superseded:** the cousins DO share the Stonevein name; all four parents named in Ch 11 (Thorek + Helja are Thane's, Borin + Dagna are Korroc's)
- `thane-father-timeline.md` — the sons KNEW their fathers; the blueprints predate the sons' births. **⚠ PARTLY SUPERSEDED — its "died in the Fourth Crusade" framing is wrong: captured (Ch 19), escaped, died afterward (Ch 24).**
- `the-fathers-survived.md` — **(Ch 19)** Thorek and Borin were captured, not killed; Staunton arranged the ambush; they dug twenty feet out over a year and escaped into the riverbed. **⚠ Its "where they went is open" rule is RETIRED by Ch 24.**
- `the-fathers-are-buried.md` — **⚠ (Ch 24) BOTH FATHERS ARE DEAD, buried at Sesker's Gully.** Borin died of his wounds there and Thorek buried him; Thorek went on, died somewhere unknown, and **two unknown humans carried him back.** Dagna ruled they stay. **The GM closed the thread** — the two humans are a question, not a hook.
- `stonevein-mothers-status.md` — Ch 19 settles both, and both files were wrong in opposite directions: **Helja is DEAD** (how and when is NOT established — do not invent it); **Dagna is ALIVE, in Drezen since Ch 23.** Drezen was the family's home.

*Open threads that must STAY open — do not explain, do not resolve off-screen:*
- `whisper-below-drezen.md` — NOT Chorussina's ritual. **Stopped in Ch 18 when the Banner went up — a coincidence in time, not a cause.** Source unknown. Nobody gets retroactive credit for stopping it.
- `joran-vhane-lost-healing.md` — four live causes (claw / ritual / crystal / Droskar); the GM left all four open. Do not pick one. *(Filename is `joran-vhane-lost-healing.md`; the front-matter `name:` inside still reads `jordan-`.)*
- `thane-unspoken-possession.md` — Thane has **never told anyone** he was possessed in Ch 18. Ch 19 walked him to the door and he could not open it. Must cost him something to say.
- `fane-of-irori.md` — Sister Lyra's charge to Nageru; its founders *"were waiting for something. Or perhaps someone."* **✔ FOUND in Ch 21, and the table made Nageru the answer: he is literally the Son of Irori, and the whole party heard it.** Still open: what it means for his parents, what "work" remains, what becomes of the fane.
- `nageru-went-for-the-atonement.md` — **⚠ Nageru's Ch 20 absence was Jesker's atonement, NOT the fane.** Do not credit that trip to the Irori quest. *(His POV drought ended with Ch 21.)*
*Workflow:*
- `songs-deprecated.md` — **no more Suno songs** (2026-10-23). Don't write, offer, or flag them unless asked.
- `image-prompts-deprecated.md` — same for image prompts (2026-09-06).

*New in Session 37:*
- `minagho-bounty.md` — **⚠⚠ GM SECRET: Minagho survived. Never confirm it in prose.** The bounty (10,000 a head), and the nameless demon who wants Terendelev's scales.
- `character-sheets.md` — **the sheets are in `character_sheets/`; check them before suggesting gear. Cold resistance does not work on Korroc.**
- *(`midnight-fane-and-the-abyss-mission.md`: **the arena's rules; the fight has not started.** `thane-unspoken-possession.md`: **Korroc suspects something.** `mythic-tiers-personal-quests.md`: **S37 no advancement.**)*

*New in Session 36:*
- `caleth-acting-off.md` — **⚠ Caleth is a little off and Thane is watching. Richard's playing: a story thread, NOT a conspiracy, NOT an impostor.** Never hint otherwise.
- `aravashnials-tokens.md` — **⚠ six linked tokens; all six people in the Abyss carry one** (direction, distance, condition, speech). Account for them whenever the party is separated.
- *(`midnight-fane-and-the-abyss-mission.md`: **Vellexia's good report, NOT an invitation; the Rapture is in the FLESHMARKETS; a day here is sixteen hours.** `riftwarden-council-in-drezen.md`: **everyone in the Abyss knows now; Aravashnial knew all along.** `mythic-tiers-personal-quests.md`: **S36 no advancement.**)*

*New in Session 35:*
- `nageru-understands-all-speech.md` — **⚠ Nageru understands and speaks ANY SPOKEN LANGUAGE: a monk's gift, never study.** Not writing, not spells. The party knows as of Ch 35.
- `korroc-half-share-renewed-each-morning.md` — **⚠ the thin link is permanent; the HALF lasts 13 hours and Korroc renews it every morning** (daily only since after the Ivory Sanctum, **not** since Kenabres). On five people as of Ch 35.
- *(`midnight-fane-and-the-abyss-mission.md`: **the challenge to Gelderfang at Battlebliss; Nocticula is the invitation-only one.** `aravashnial-taken.md`: **the storm of monkeys; still untold about the Council.** `mythic-tiers-personal-quests.md`: **S35 no advancement.**)*

*New in Session 34:*
- *(No new memory file.)* `aravashnial-taken.md`: **✔ Korroc's life link IS LAID on the real Aravashnial (and on Paladin Marr), at half, on the page.** `riftwarden-council-in-drezen.md`: **⚠⚠ the three ruled Irabeth's orders invalid and meant to take Aravashnial once the four were through; Aron set two paladins on him (Marr's report).** `caleth-hands-crushed.md`: **✔ healed by a bought scroll Nageru read; his folds and force dome are verbal-only.** `midnight-fane-and-the-abyss-mission.md`: **Vazglar, the Nocticula shrine portal, ALUSHINYRRA; Vellexia at the Rapture of Rupture; Caleth's plane-shift scroll is a way home and they chose the mission.** `legendary-items-and-the-axe.md`: **Fiendsplitter picked up.** `mythic-tiers-personal-quests.md`: **S34 no advancement.**

*New in Session 33:*
- `caleth-hands-crushed.md` — **✔ HEALED in Ch 34 (a bought scroll, Nageru reading).** *(S33:)* **the closing rift crushed both of Caleth's arms; Korroc set the bones by hand. Useless arms, no casting; how long is OPEN. Table rule: healing cannot set bones.**
- *(`midnight-fane-and-the-abyss-mission.md`: **the rift CLOSED; the four stranded in the Abyss with Aravashnial and one living paladin; passage to Vazglar; Arueshalae on the Material side; Master Ostrane.** `aravashnial-taken.md`: **he is in the Abyss; the life link still not laid — Will: next session, on the page.** `legendary-items-and-the-axe.md`: **Fiendsplitter on the cave floor.** `demons-banished-a-hundred-years.md`: **in the Abyss too, demons die.** `mythic-tiers-personal-quests.md`: **S33: LEVEL 13, tiers unchanged (Mythic 5).**)*

*New in Session 32:*
- `caleth-energy-aura-not-mythic.md` — **Caleth's cold-to-fire aura is his own wizard craft, never a wardstone gift.** **Nor is his spell inversion** — both are wizard craft (Exploiter archetype; Will, 2026-12-03).
- *(`demons-banished-a-hundred-years.md`: **⚠ EXCEPTION — near an Abyssal rift demons DIE; Minagho was killed there (⚠ but see `minagho-bounty.md`).** `midnight-fane-and-the-abyss-mission.md`: **the lamia, Minagho dead, the real Yaniel alive and with the Queen, Radiance at full power, Arueshalae stayed; the Yaniel timeline flag.** `mythic-tiers-personal-quests.md`: **S32 no advancement.**)*

*New in Session 31 (Book 4 opens):*
- `midnight-fane-and-the-abyss-mission.md` — **the Queen's mission: close the Midnight Fane rift with copper plates from the Lexicon of Paradox, powered by the four; someone must hold a plate in the Abyss with no way back; end the crystal pipeline; Nocticula.** The party is inside the Fane; **a woman with Yaniel's face.** The mistress is unnamed.
- *(`aravashnial-taken.md`: **✔ the impostor is CAUGHT — a doppelganger mercenary after Arueshalae's bounty; anti-magic cell; how it beat every check stays OPEN.** `nahyndrian-elixir-and-crystals.md`: **Vang's journal decoded — fossilized blood of murdered demon lords, mined on Nocticula's Midnight Isles; a golem.** `legendary-items-and-the-axe.md`: **Fiendsplitter is back with Korroc** (in Thane's portable hole at the Fane). `mythic-tiers-personal-quests.md`: **S31 no advancement.**)*

*New in Interlude 3 (Ch 30.5):*
- `riftwarden-council-in-drezen.md` — **three Council representatives tried to take Aravashnial for interrogation; Irabeth refused.** They oversee the Drezen safehouses now; one may stay. **They do NOT know who Caleth is.**
- `npc-speech-is-gm-canon.md` — **an NPC's words are the GM's ruling, over published lore; a reveal is not a conflict; lore follows the story — only flag contradictions with chapter prose.**
- *(`aravashniel-riftwarden.md` is rewritten: **FIELD AGENT, public; "elder" retired; family from Kyonin.** `the-three-moon-mark.md`: **✔ resolved — family crest; the book is Aelariel's spellbook.** `caleth-parents-and-uncle.md`: **Caleth told him, in front of Korroc, Thane and Nageru.** `nahyndrian-elixir-and-crystals.md`: **a neh-thalggu implanted the crystals.** `aravashnial-taken.md`: **recovery, debriefing, the impostor's gray featureless shape.**)*

*New in Session 30:*
- **⚠⚠ `aravashnial-taken.md` is rewritten from the top.** It now carries the impostor, the rescue, and the failed soul transfer. **Read it before writing Aravashnial, any Drezen scene, or anything that leans on Chs 24–30.**
- `nahyndrian-elixir-and-crystals.md` — **crystals can hold the souls of demon lords and are destroyed by crushing; the elixir is "a way of dying" for a mortal; and Minagho's two unnamed people have PERFECTED the recipe.**
- *(`mythic-tiers-personal-quests.md`: **Session 30, no advancement.** `the-three-moon-mark.md`: **the "my book" remark came from the impostor.** `arueshalae-and-the-bell-of-mercy.md`: **she named the crystals and the elixir, and Desna's name is what calmed the rescued elf.**)*

*New in Session 29:*
- `demons-banished-a-hundred-years.md` — **table rule: a "killed" demon is banished home and cannot return for a hundred years.** Jerribeth (glabrezu) is banished, not dead. Vang (not a demon) is **destroyed**.
- *(`xanthir-vang-and-the-note.md` now carries **Vang destroyed** and *"You killed my father. You killed my mother."* `the-drake-and-jerribeth.md` carries **the glabrezu reveal**. `mythic-tiers-personal-quests.md`: **Level 12, all Mythic 5.**)*

*New in Session 28:*
- `the-three-moon-mark.md` — **Aravashnial's mark is three crescent moons in a row; a book from Vang's study bears it with the middle moon FULL.** Caleth took it silently; Thane read it as a second son's mark. **Whose it is and what is in it are OPEN** (Aelariel's is the obvious guess and is NOT established).
- *(`thane-unspoken-possession.md` now carries **"That's twice" / "Yes. Twice."** `aravashnial-taken.md` carries **his spellbook recovered from Vang's desk**.)*

*New in Session 27:*
- `legendary-items-and-the-axe.md` — **Korroc's shield, Thane's punch dagger and Nageru's amulet of mighty fists are legendary items** (no visible sign; not a tier change). **Fiendsplitter is LENT to Irabeth in Drezen**; Korroc fights with the warhammer.
- `ap-spellings-win.md` — **always use the published AP spelling** over the notes' (Hepzamirah, not "Hepvamirah"). If a lookup finds nothing, the notes stand (Jaruunicka).
- *(`arueshalae-and-the-bell-of-mercy.md` now carries **the Sanctum's location: the Green Gate, southwest of Drezen**. `aravashnial-taken.md` carries **his posting to the bell fortress and the collar**.)*

*New in Session 26:*
- `caleth-enduring-armor.md` — **Caleth does NOT use mage armor any more.** He has mythic **enduring armor**: an uncast, always-on skin of force that re-forms if broken. Never write "mage armor" for him from Ch 26 on.
- *(`arueshalae-and-the-bell-of-mercy.md` carried the Ch 26 state (location since established in Ch 27 — see above): **she is in Drezen under Caleth's protection, and she knows where the Ivory Sanctum is** (location NOT established). `aravashnial-taken.md` carries **the night talk at the Gray Road**.)*

*New in Session 25:*
- `arueshalae-and-the-bell-of-mercy.md` — **Arueshalae reached Nageru in a dream and called him by name**; hunted by an annis hag in a ruined fortress far west, **the Bell of Mercy** in its SE tower. What sent the dream and what "answered" her stay OPEN.
- *(`aravashnial-taken.md` now carries the Ch 25 state: **he cannot cast with the collar off, a dispel found nothing, and three of four noticed something wrong in his manner.**)*

*New in Session 23:*
- `caleth-parents-and-uncle.md` — **Caleth's parents were Aelariel (Spireborn elf) and Talia Aranor (human), both Riftwardens, both killed by Vang. Aelariel was Aravashnial's brother — ARAVASHNIAL IS CALETH'S UNCLE.** Only Caleth knows. Why the elf never told him, and what the Spiral means, stay open. **⚠ Ch 24: he showed the party the Spiral (not what it means), and Thane suspects there is more.**

- `the-drake-and-jerribeth.md` — Ch 20's three open items: **Jerribeth** (the party believes she is an elf and must keep believing it), the **drake that flew west**, and the **language Marhevok screamed that nobody knew**. Do not resolve any of them.

*Timeline:*
- `campaign-elapsed-time.md` — **about ONE year has passed since Armasse (as of Ch 21).** Never write "two years" for the party's time together; the whole Fifth Crusade lasts ~2 years.

*New in Session 21:*
- `mythic-tiers-personal-quests.md` — **party Level 11; tiers per character — Caleth 4 (next; Will expects Vang), Nageru 5 (since S22), the cousins 5 (the fathers, S24).** Personal quests grant tiers; don't invent the unstated ones.
- `aravashnial-taken.md` — **⚠⚠ NOW THE IMPOSTER FILE.** A dragon carried him off (Ch 21) and Vang held him (Ch 22) — **and he never came home. The elf who "walked home" in Ch 24 and lived in Drezen for two months was a COPY, and it walked out in Ch 30 and was not found.** The real man was rescued from a cell in the Ivory Sanctum in Ch 30. **What the copy was, how it passed every check, and where it went are ALL OPEN.**

*New in Session 20:*
- `grunhuld-wintersun-bone-spikes.md` — **the clan's bone spikes are WORN, not grown.** Only Marhevok grew them, and only raging. **Jestak was Grunhuld-Wintersun.** Korroc is now their clanliege.
- `caleth-chose-the-hammer.md` — Terendelev's charge inverted on Caleth in Ch 20 and he told nobody; he now carries the party's one true resurrection. **Radiance's working is *spell storing*.**

**Lost in the August 2026 reinstall** (referenced by older docs, never committed, not recoverable): `drezen-geography-session12.md`, `staunton-sv-delayed-reveal.md`, `suno-song-constraints.md`, `korroc-thane-stonevein.md`. Their substance survives in `style-guide.md` (Suno rules) and the character files (Stonevein parents, Staunton reveal). Do not go looking for them.

## Critical Continuity (Do Not Forget)

### POV-by-Stakes

Each chapter uses **Joe Abercrombie's POV-by-stakes structure** — written in deep third-person limited from whichever character has the most at stake in a given session. NOT strict rotation. POV decisions live in chapter craft, not in a calendar.

Established POVs so far:
- Chapter 1: **Korroc** (accidental — predates the POV system)
- Chapter 2: **Caleth**
- Chapter 3: **Thane**
- Chapter 4: **Korroc** (his first true mythic awakening — the Life Oracle fire-elemental form)
- Chapter 5: **Nageru** (*The Patient Thunder / The Open Fist* — his first POV, the Gwerm Manor defense / reunion)
- Chapter 6: **Caleth** (*The Blade That Chooses* — Radiance chooses him)
- Chapter 7: **Thane** (*The Threshold and the Bar / No Honest Tenants* — the Gray Garrison breach)
- Chapter 8: **Korroc** (*The Stone Remembers* — the wardstone, the mythic explosion, Staunton at the fathers' table)
- Chapter 8.5: **Ensemble interlude** (*The Breathing Space* — downtime)
- Chapter 9: **Nageru** (*The Voice That Answers* — the Queen, the knighting, the march begins)
- Chapter 10: **Caleth** (*The House That Beauty Built* — the Chapel of Shelyn, the sabotage surfaces)
- Chapter 11: **Thane** (*The Latch That Held / What the Stone Remembers* — the traitor hunt, the Stonevein letter)
- Chapter 12: **Korroc** (*The Strain the Smith Takes / Half Your Wounds* — the foothold on Drezen's edge)
- Chapter 13: **Nageru** (*The Sound the Thunder Makes* — the cemetery, the Ahari, the stillness breaking)
- Chapter 14: **Thane** (*Who Has Business Inside / The False Credential* — Nurah caught, the watchtowers, into the citadel)
- Chapter 15: **Caleth** (*Beauty Has Teeth / What Wore the Inheritor's Face* — the false Iomedae, "knowing wasn't enough")
- Chapter 16: **Korroc** (*Two Brothers of the Same Forge / The Price of Working with Demons* — Staunton dies, Joran kneels)
- Chapter 17: **Thane** (*Every Name But Two* — Staunton's ledger, the butterfly cell, Chorussina, Joran's hands stop working)
- Chapter 18: **Korroc** (*The Mark It Chose* — Eustoyriax, Thane possessed, the true Sword of Valor, the armor takes Torag's mark)
- Interlude 2 / Ch 18.5: **Korroc** (*He Wouldn't Have to Ask* — the Purity Forge, Joran at the anvil, the working laid into Radiance)
- Chapter 19: **Thane** (*Twenty Feet of Stone* — the fathers survived, the letters from home, Jesker Helton in Delamere's tomb)
- Chapter 20: **Caleth** (*The Kind One / Three Attempts* — the Wintersun clan, the broken duel, Korroc inherits a tribe, and the charge Terendelev actually gave him)
- Chapter 21: **Nageru** (*What Was Lost / The Fane That Waited* — Fiendsplitter, the fane restored, "Son of Irori," Aravashnial taken)
- Chapter 22: **Caleth** (*The Shadow That Cast None / What the Water Showed* — the note in Aravashnial's study, the failed rescue, and the name of the man who killed his parents)
- Chapter 23: **Caleth** (*Children Are Not Equations / Runs in the Blood* — the locked journal, the letters in the cover, Aravashnial is his uncle; Dagna arrives; the tunnel and the dead prisoner; north toward the Khar-Zadûn graveyard)
- Chapter 24: **Thane** (*The Graves at Sesker's Gully / Two Humans Came Back* — the specter, the fathers' graves, Dagna's ruling, the Spiral shown, the Pauper's Thighbone, Aravashnial walks home)
- Chapter 25: **Nageru** (*The Bell of Mercy / Someone Who Might Listen* — the dawn attack and the second glabrezu, Aravashnial's story and the cantrip that will not light, Arueshalae's dream, the fane, and three men noticing something wrong at a fire)
- Chapter 26: **Caleth** (*The Hallowed Tower / Under My Protection* — a week west, the night talk at the Gray Road, the Bell of Mercy rung, the hunt broken and the hag dead, the hallowed tower and Arueshalae's story, and a succubus in Drezen under his protection)
- Chapter 27: **Korroc** (*False Stone / What the Hand Remembers* — the briefing and the Green Gate on the map, the straps mended with Joran and their first handclasp, the legendary-item sitting, the axe left with Irabeth, the back way into the Ivory Sanctum through false stone, the retrievers, and three doors) — **his first POV since the Ch 18.5 interlude**
- Chapter 29: **Caleth** (*The Center of the Fire / No More Games* — the lead room and the thanadaemon, Yaniel's armor and the Blackwing books on invisible shelves, the Spiral burning on the landing, Jerribeth revealed as a glabrezu and banished by Nageru, and Vang destroyed in Caleth's fire: *"You killed my father. You killed my mother"*)
- Chapter 28: **Thane** (*Strangers' Faces / The Worm's House* — Vang's study and the three-moon book, the sarcophagus smashed, the templars, the coloxus's confusion and Thane's knives in Nageru and Korroc, *"Because you're on it,"* the inked runes, the forge, and *"That's twice"*) — **his first POV since Ch 24**

- Chapter 30: **Korroc** (*What Came Back Clean / The Thread He Did Not Lay* — the Circle of the Abyss broken with a cold chisel, the crab-things in the webs, last rites over two dissected strangers, the real Aravashnial found in a silenced cell, five Nahyndrian crystals cut out and crushed, Caleth's vision of the failed transfer, the impostor gone out of Drezen without a trace, and a paladin who cannot make himself lay the life link: *"I'm sorry. Give me a day"*) — **his first POV since Ch 27**

- Interlude 3 / Ch 30.5: **the GM's interlude, multi-POV** (*The Hands That Made It / Repaired, Not Recovered · The Broken Moons* — Aravashnial's recovery, the staff, the forge reversed, the debriefing and the Council, Caleth tells his uncle he knows)
- Chapter 31: **Nageru** (*The Face I Wear / The Midnight Fane* — Vang's journal decoded, Fiendsplitter back, the portable hole, the doppelganger caught wearing his face, the Queen and the copper plates, the mission into the Abyss, and a woman with Yaniel's face) — **his first POV since Ch 25; Book 4 opens**
- Chapter 32: **Caleth** (*No Longer Mine / The Shape It Remembers* — the bluff in Vang's name, *"probably a dream,"* the lamia in Yaniel's face, Minagho killed by Thane, demons dying by the rift, the cambion refused to Arueshalae, the real Yaniel in the armoire, and Radiance given: *"It is yours"*)
- Chapter 34: **Caleth** (*Gold Is Gold / The Lady Unseen* — Korroc lays the link on the real Aravashnial, the dead paladins vanish, the plane-shift scroll set aside for the mission, Vazglar's jungle, two kalavakus, the shrine of Nocticula and its four-statue portal, Alushinyrra at peace, Vellexia and the Rapture of Rupture, *"Bricks. A great many bricks,"* Nageru reads the scroll that heals Caleth's hands, and Marr's report: the Council meant to take Aravashnial — *"I would hate to have to go on crusade against the Riftwardens"*)
- Chapter 35: **Nageru** (*What He Would Fetch / Battlebliss* — Korroc renews the half-share in the open, nine cambion collectors, *"Since when do you have Dwarven?"*, Gelderfang, *"My fists,"* *Knights of the Fifth Crusade*, the slave auction, a storm of monkeys, and a foot, placed) — **his first POV since Ch 31.**
- Chapter 36: **Thane** (*A True Shot / The Rapture of Rupture* — the headless doves, Caleth in a man's face, the coloxus at the door, a true arrow at Nageru's chest, the key turned, the lillends, one blow short of killing Vellexia, *Knights of the Fifth Crusade* again, six tokens and a letter, the Council's plan told at last, *"I've known all along,"* and Thane watching Caleth) — **his first POV since Ch 28**
- Chapter 37: **Korroc** (*Ten Thousand a Head / Be Patient* — borrowed languages, a man nobody else can see, the visitor who slips his hold, Minagho's name in fresh ink, *"Those are not available,"* eight hunters in a street, *"Oh, fall down,"* last rites through the paving, a shroud, eight hours of prayer and no answer, four gates, *"Not you"*) — **his first POV since Ch 33**
- Chapter 33: **Korroc** (*The Line of Dwarves / What the Stone Would Not Let Go* — the giants at the door, the self-mending machine, Radiance's light, through the rift, *"That's for the straps,"* Arueshalae's *"I can't,"* the nalfeshnee split across the rift, a room of clean faces, the shield across Caleth's belly, the rift closed on his hands, and Aravashnial on the wrong side of the door) — **his first POV since Ch 30; Nageru written in (Andrew absent)**

POV remains a stakes decision, not a rotation — choose whoever has the most at stake in a given session.

**✔ NAGERU'S POV DROUGHT ENDED WITH Ch 21.** ✔ **AND HE HAS A CHARACTER SONG — `songs/character-nageru.md`, "The Thunder Wakes."** *(Older notes across this file, README.md and two memory files claimed he was the only PC without one. That was stale; corrected 2026-09-20. **All four PCs now have character songs.**)* *(Historical note, pre-Ch 21:)* **NAGERU IS SEVEN CHAPTERS OVERDUE — AND HE WAS ABSENT FROM SESSION 20 ENTIRELY** (player out; in fiction he went back to Drezen to see Jesker Helton's atonement performed, **not** to pursue the fane). His last POV was Ch 13. He is also the only PC without a character song. `memory/fane-of-irori.md` flags the Irori fane as his chapter — but note its own warning: **receiving a summons is not the same as answering it.** A POV chapter about getting a letter is a chapter about waiting. Spend him when they actually go.

### Secrets Matrix

Who knows what. The POV character can only narrate what they know — never let a POV character's interior reveal a secret they don't share.

| Secret | Who Knows | Who Doesn't |
|---|---|---|
| Caleth's Spireborn lineage | Caleth, Aravashnial | The party reads it as background, not as identity |
| Caleth's Riftwarden Orphan status / Seeker's Spiral on his shoulder | Caleth, Aravashnial. **⚠ Ch 24: Korroc, Thane and Nageru have SEEN the mark** and heard him call it *"the mark of the Seeker's Spiral… I have been told"* | **What it means, that it is a Riftwarden mark, and who told him** — still Caleth's alone. Anevia, Horgus, Klarah know nothing. |
| Aravashnial is **a Riftwarden** | **PUBLIC to the whole party as of Ch 11** (he closed the Abyssal rift and said so) | Public NPCs / the wider army |
| **Aravashnial's rank: FIELD AGENT** (Interlude 3; *the old "elder" rank is retired*) | **✔ PUBLIC** — said at the debriefing before the PCs, the command and the Council | — |
| **Aravashnial is Caleth's uncle; Caleth's parents were Aelariel and Talia Aranor, Riftwardens** | **✔ Interlude 3: Caleth, Aravashnial, Korroc, Thane, Nageru** (the study scene); **✔ Ch 36: Paladin Marr** (no longer kept from him) | **The Riftwarden Council's representatives** — ⚠ *"those who are here do not know who you really are."* Irabeth, Anevia and the rest of Drezen. The letters' text, the Ch 22 note and the Lantern Seer vision are still Caleth's |
| The fate of Caleth's biological parents | No one in the party knows | Caleth seeks it |
| Caleth's Terendelev recognition / dream | Caleth | The rest of the party |
| Thane + Anevia's Eagle Watch contract | Thane, Anevia, Caleth (Ch 3 reveal), Korroc (partial) | Nageru |
| Anevia + Irabeth are married | Party learned in Ch 4 (Anevia knew always) | Public NPCs |
| Nageru's Lawbringer / Sunken Fist origin | Mostly internal to Nageru | Party doesn't have the full shape |
| **Thane was possessed by Eustoyriax in Ch 18 — and was conscious inside it the whole time** | The party saw the possession; **NOBODY knows he was awake in there, because he has never said one word about it** | Everyone. He made himself unaskable on purpose, in about four seconds. **Ch 28: after the coloxus's confusion he told Nageru *"That's twice"* (the pulled punches); Nageru said *"Yes. Twice"* and did not push.** |
| **Caleth's Ch 15 wound** (the succubus wore Iomedae's face and compelled him past his own correct judgment) | Happened in front of the party | **No one has ever spoken of it, including him.** Refrain: *"knowing wasn't enough."* |
| Nageru's charge from Sister Lyra (the lost fane of Irori) | Nageru; **the fane itself is now public** (Ch 21), since they were all in it | The party knows the temple was Irori's and that it welcomed Nageru. **The letter and Lyra's instructions are still his alone.** Thane never asked; his offered hands came anyway. |
| **Nageru is literally the Son of Irori** (Ch 21, GM-confirmed) | **The whole party heard the monk say it**, and got a strong hint of what he is | **Nobody has spoken of it**, including Nageru. What it means for his parents is unknown to everyone. |
| ~~**Aravashnial is Caleth's UNCLE** (Ch 23)~~ **⚠ SUPERSEDED by Interlude 3 — see the row above** | **Caleth only** (and Aravashnial) | Everyone. Nageru found the letters and does not know what they say. **⚠ Ch 24: Thane SUSPECTS** — he heard *"I have been told"* and saw Caleth's face at the sleeping elf's bedside (*"not a student's"*). He does not know what it is and has not asked. |
| **Caleth's Spiral dreams and visions** (Ch 23–24) — a shadowless man; Aravashnial behind an iron door; a waking *"Interesting"*; Vang with Caleth's shadow touching the mark | **Ch 24: the party saw him freeze and wake screaming, saw the mark, and heard *"Whatever took Aravashnial has been watching me"* / *"Vang is finding me through it."*** | **The content of the dreams.** Nobody knows of the first dream. |
| Caleth can push charge back into spent items | **Now semi-public** — demonstrated on a forge floor in front of Korroc, Nageru and Aravashnial (Interlude 2) | Nobody understands the mechanism, **Caleth least of all** |
| **Arueshalae's dream (Ch 25)** — she called Nageru by name and asked him to find her at the Bell of Mercy | **The whole party** (Nageru told it in detail, in Aravashnial's study); Aravashnial heard it too | **The inner experience** — the frozen moonlight, the bell going through him, and his private fear that he knows what *"answered"* her — is **Nageru's alone** |
| **Something is wrong with Aravashnial's manner (Ch 25)** — **✔ Ch 30: THEY WERE RIGHT. IT WAS AN IMPOSTER.** | **Nageru, Korroc, Caleth** each noticed at the fane fire and exchanged looks. **Ch 30: Korroc and Nageru finally said it aloud to each other in the gorge** — *"We were right." / "Yes." / "And we said nothing." / "We had nothing to say."* | **Thane** still does not know the other three saw anything, and **Caleth does not know they named it in the gorge.** ⚠ **There was never a tell. Do not invent one retroactively** — Nageru's own verdict is *"We did everything there is to do, brother. There was nothing to find."* |
| **The night talk at the Gray Road (Ch 26)** — *"He still has my book"* and the pressure to doubt Nageru. **⚠⚠ Ch 30: THAT WAS THE IMPOSTER TALKING** | **Caleth only.** Nobody overheard. **And Caleth has now had the rug pulled out from under the whole conversation and has still said nothing about it.** | Everyone, including Nageru, whom it was about — **and including the real Aravashnial**, who never said any of it. ⚠ **What the copy actually wanted out of that talk is OPEN.** |
| **Nageru's private talk with Arueshalae (Ch 26)** — she chose him because she could not trust the dwarves (Staunton) | **Nageru only** (and her) | **Caleth heard only the last line**: *"Desna may have had something to do with that."* The dwarves do not know she distrusted them. |
| **Caleth's third dream (Ch 27)**: Vang at a table of Nahyndrian crystals studying *"four living examples"* of *"what the Wardstone accomplished"*; a chained man with a familiar voice; *"Another interesting specimen"*; the Spiral glowing | **Caleth only** | Everyone. **Korroc felt something (heat, fear) down the life link** and did not ask (*"Sleep?" / "Some."*). ⚠ Whose voice, and whether the man is real, is NOT known. |
| **The three-moon book (Ch 28)** — **✔ Interlude 3: AELARIEL'S SPELLBOOK; the three moons are the family crest; Aravashnial has it.** Known to the four PCs and Aravashnial | **Caleth** (took it; his read is offstage) · **Thane** saw the mark and read it as a second son's house mark | Korroc, Nageru. **Nobody has said a word.** ⚠ Whose book it is is NOT established, for anyone. |
| **The weight under Caleth's "I understand" (Ch 28)** — his Ch 15 wound | **Caleth only** | **Thane heard weight and cannot place it.** The two unspoken demon-wounds are still unknown to each other. |
| **Vang killed Caleth's parents (Ch 22 note)** | **⚠ PUBLIC AS OF Ch 29** — Caleth said it aloud to Vang in front of Korroc, Thane, Nageru and Arueshalae | **Who the parents were** (names, Riftwardens), the note, the letters, and the uncle are still Caleth's alone. |
| **The Blackwing was the Riftwardens' library; its stolen books are in the bag (Ch 29)** | **Caleth only** knows what the Blackwing was | The party knows only that the books were *"taken from the Blackwing Library."* |
| **Jerribeth's true nature** | **✔ PUBLIC (Ch 29): a glabrezu**, revealed in front of everyone and banished | — the old "party believes succubus" rule is retired |
| **✔ Ch 31: THE IMPOSTOR IS CAUGHT — a DOPPELGANGER, a mercenary (not a demon), after Arueshalae's bounty. PUBLIC.** How it beat every check is still unknown **to everyone** |  | |
| **⚠⚠ THE ARAVASHNIAL OF Chs 24–30 WAS AN IMPOSTER (Ch 30)** | **✔ PUBLIC.** All four PCs, Arueshalae, Anevia, Aron, Irabeth, Sosiel, and by nightfall the whole citadel, which searched itself all night | **The real Aravashnial.** ⚠ **Nobody has told him a copy of him has been living his life.** Korroc and Caleth decided it silently across the table. Also unknown **to everyone**: what it was, how it passed every check, and where it went |
| **What was done to the real Aravashnial — the laboratory, the elixir, the failed transfer (Ch 30)** | **✔ PUBLIC to the party.** Caleth saw it in the Spiral vision and **told all of them aloud, in two halves** | **Aravashnial himself has not been told what Caleth saw**, and has not been asked a single question. ⚠ **How he stopped the transfer is unknown to everyone, Vang included** |
| **Why Caleth refused Arueshalae the cambion, and what *"probably a dream"* did to him (Ch 32)** — the Ch 15 false Iomedae under both; and Terendelev's *be the kind one* | **Caleth only** (interior) | Everyone. The party heard only the tactics: *"He can try to dominate one of us."* Arueshalae did not protest |
| **Why Arueshalae trusts Nageru's face** — she chose him in the dream because she could not trust the dwarves; **Ch 31: the doppelganger wore his face to walk her out** | **Nageru only** (and her) | Everyone. Nageru carries it alone |
| **⚠⚠ KORROC'S SIGHT HAS FAILED HIM TWICE** — the chained "man" in the cellar below Drezen (Ch 15), and the impostor | **Korroc alone.** He got as far as *"And it's the second time"* to Nageru in the gorge **and stopped there** | **Nageru heard the words and did not ask.** Nobody knows about the cellar, what it did to him, or that he has carried it a year. ⚠ **This is the same wound Caleth took in Ch 15 — and neither of them knows about the other's** |
| **⚠ Ch 33: the nalfeshnee's vision** — the stone running to sand down the lamia's slide; the impostor's clean faces, the cellar below Drezen, Thane and Caleth clean; *a bar of iron ringing true that he knew was false* | **Korroc alone** | Everyone. The party saw him stand dazed with his shield up. Nobody has asked |
| **✔ Ch 34: Korroc LAID the life link on the real Aravashnial** — after holding off since Ch 30 (*"I'm sorry. Give me a day"*) | **The laying was public** (*"Is that wise?" / "Don't argue"*). **What it cost him is Korroc's alone** (his interior is unwritten). **Caleth saw the pause**, knows the old link was on the impostor, and realized he did not know whether Korroc had reached for the real man since — filed, unsaid | Everyone else did not notice the delay. ⚠ **What Aravashnial understood is not established** |
| **⚠⚠ Ch 34: THE RIFTWARDEN COUNCIL'S THREE RULED IRABETH'S ORDERS INVALID AND MEANT TO TAKE ARAVASHNIAL once the four were through the rift** (Paladin Marr, Aron's man) | **✔ Ch 36: all four PCs, Marr, Aron, and ARAVASHNIAL, who had known all along** (Aron told him before they left Drezen) | Irabeth, presumably. ⚠ **Why Aravashnial went west anyway: he has not said** |
| **Ch 36: what the arrow was to Thane** — he shot to kill, with his own clear hands, against the two times (Chs 18, 28) they were not his | **Thane only** | Everyone. Nageru called it *"a good shot"* |
| **Ch 36: Thane is watching Caleth** — rude, suspicious of his uncle, naming them twice | **Thane only** (Korroc and Nageru each saw the plaza outburst and were puzzled) | Caleth |
| **⚠⚠ Minagho survived (GM only)** | **Nobody in the story.** The party has the signed bounty and Caleth's list of possibilities | Everyone. ⚠ **Do not confirm it in prose** |
| **Ch 37: Korroc's prayer** — his two failed sights, his doubt about killing for a crowd, and that he thinks Thane is hiding something | **Korroc only** (and Torag, who did not answer) | Everyone |
| **Ch 37: Korroc keeps trying to apologize about the Council, and Thane keeps sliding past it** | **Both of them** | ⚠ **What Thane feels is not established** (Josh's call) |
| **Ch 35: Nageru's private reading** — being priced beside the memory of the doppelganger wearing his face; the caravan he saw burn at eight; that Caleth **chose** to name them in the arena; *"Brother. Who are you?"* about Aravashnial | **Nageru only** | Everyone |
| **Arueshalae's history (Ch 26)** — the priestess, Desna quickening her soul, the crystals, Aponavicius | **All four PCs and Aravashnial** heard it in the tower | Irabeth, Aron, Sosiel, Anevia know only what Thane told them, and that **she knows where the Ivory Sanctum is** |

**⚠ The strongest unused material in the campaign:** **THREE of the four are carrying an unspoken thing a demon did to them — Thane (Ch 18, possessed and awake inside it), Caleth (Ch 15, the false Iomedae: *"knowing wasn't enough"*), and Korroc (Ch 15, the chained succubus his sight read clean — now twice over, after the impostor) — and not one of them knows about the others'.** ⚠ Korroc's and Caleth's are **the same event from two sides**, and **neither has ever said a word about it.** Ch 30 put Korroc's back under the hammer and he stopped himself mid-sentence in front of Nageru.

### Name Spellings (verify against `characters/` before writing)

- **Klarah** (orphaned child rescued in Ch 4) — NOT Klareth, NOT Klara
- **Aravashnial** — elder wizard / Riftwarden
- **Korroc** — two Rs, one C (Korroc, not Karroc or Korac)
- **Khorramzadeh** — the Balor Lord / Storm King
- **Khar-Zadûn** — the lost Dwarven Sky City (note the û accent)
- **Terendelev** — the silver dragon
- **Nageru** — the aasimar; **bronze skin** (NOT golden), amber eyes, subtle golden *aura* only
- **Chorussina** — the tiefling conjurer below Drezen. *(Ch 16 originally spelled her "Chorussian" off a mishearing; corrected across all files 2026-08-16. Only `sessions/session16.md`, the raw GM note, still carries the old spelling — leave it, source records are not edited.)*
- **Joran Vhane** — Staunton's brother. **Joran**, not Jordan and not Joron. *(The GM's session notes write "Jordan" and some player after-action reports write "Joron" — both wrong. Corrected across all files 2026-08-11 at the table's request. The raw `sessions/*.md` notes still carry "Jordan"; source records are not edited.)*
- **Thorek** + **Helja** — Thane's father and mother. **Borin** + **Dagna** — Korroc's father and mother. All four are **Stonevein**. *(The Session 23 notes write "Boren"; source records are not edited.)*
- **Aelariel** + **Talia Aranor** — Caleth's father and mother (Ch 23). Aelariel has no second name. **Kenabres**, never "Kenebras" (the GM's prop certificate carries that AI typo).
- **Eustoyriax** — the shadow demon who held the true Sword of Valor and possessed Thane (Ch 18)
- **Aponavicius** — the marilith who held Drezen; it was her vanity that spared the Banner
- **Chorussina** — the tiefling conjurer below Drezen *(see the correction note above)*
- **Jesker Helton** — the Erastilian priest recovered from **Delamere's** tomb (Ch 19)
- **Sister Lyra** — of the Order of Irori, at the Sunken Fist; **Elara** + **Kaelen** are Nageru's parents (Ch 19 letters)
- **Rennick** — the young paladin of Iomedae who spotted the changed mark on Korroc's breastplate (Ch 18)
- **Marhevok Grunhuld-Wintersun** — the Kellid clanliege killed in Ch 20. The clan is the **Grunhuld-Wintersun** (hyphenated).
- **Beverach** — his successor as the clan's acting leader, appointed by Korroc. **NOT "Beverick"** — that is what Marhevok called him for years, wrongly, and the error is a character beat. *(The raw session notes use both; source records are not edited.)*
- **Jerribeth** — the "beautiful elf woman" who gave Marhevok a Baphomet scrying token. **⚠ The party must not learn what she actually is.**
- **Jestak** — the siege-captain spared in Ch 14. **⚠ Established in Ch 20 as Grunhuld-Wintersun.**
- **Kamilo Dann** — the quartermaster at **Vilareth Ford**; **Eagle Rock** is the escarpment west of it
- **Fiendsplitter** — the intelligent dwarven axe (Ch 21). **Korroc's since Ch 24** (Thane threw it to him).
- **Sesker's Gully** — the abandoned village on the Khar-Zadûn graveyard and waystation (Ch 24). The graveyard itself has no name of its own.
- **Arlys Harnaste** — the specter laid to rest in Ch 24; the **Harnaste** mausoleum. **Saint Argil** — whose thighbone is in the **Pauper's Thighbone** (Caleth's artifact, Ch 24).
- **Xanthir Vang** — **Xanthir**, not "Xanther" *(the Session 21 notes spell it Xanther; source records are not edited)*
- **Hepzamirah** — Baphomet's daughter (Ch 27). **NOT "Hepvamirah"** (session-note spelling). ⚠ **Standing rule from Ch 27: published AP spellings win over the notes**; if a lookup finds nothing, the notes stand. See `memory/ap-spellings-win.md`.
- **Circle of the Abyss** — the seven-armed rune in the iron ring (Ch 30); the same thing stands in Vang's study. **Black robes of the archmagi** — lowercase, Vang's robes (Ch 30). **the Dark Tapestry** — capitalized, from Jerribeth's letter. **the Fane** — capital F, **not Nageru's fane**, unidentified. ⚠ **The crab-things in the web room have NO name** at the table or on the page — write around it. **neh-thalggu** — lowercase; **the floating brain-creature that implanted the crystals** (named by Aravashnial, Interlude 3; the GM's ruling stands over the bestiary). ⚠ **Do not call the crab-things neh-thalggu.** **the Riftwarden Council** — capital C; its three representatives in Drezen are unnamed. **⚠ Session 32:** **lamia**, **cambion**, **lilitu** (lowercase; Minagho is a lilitu). **⚠ Session 31 / Book 4:** **the Midnight Fane** · **the Midnight Isles** · **Nocticula** (demon lord of the Isles) · **the Lexicon of Paradox** · **Areelu Vorlesh** · **Sarkoris** · **the Scholars of Ozem** · **Varian Jeggare**, **Radovan**, **Oparal** · **Talismans of True Faith** · **gibrileth**, **cambion**, **doppelganger** (lowercase) · **General Robard Kessin** and the wizard brothers **Merrec and Davor Tolland** (invented for the prose with Will's leave) · **Deskari, the Locust Lord**. ⚠ **The mistress of the Midnight Fane is unnamed. The Queen's Riftwarden advisor is unnamed.**
- **thanadaemon** — lowercase; a **daemon**, not a demon (Ch 29). **kalavakus** — the blue horned demons in the temple (AP name; **unnamed in prose**). **Shadow demons** — not connected to Eustoyriax on the page (Will).
- **coloxus** — the fly demon in Vang's war room (Ch 28; AP spelling confirmed). **hezrou**, not "hezoru." The black-robed casters are **suspected** Blackfire adepts; nobody knows.
- **Aravashnial's mark** — three crescent moons in a row, horns up (canon from Ch 28). The variant on the Ch 28 book has **the middle moon full**.
- **Jaruunicka** — the annis hag killed in Ch 26, named in Ch 27 (no AP spelling found; the notes stand).
- **the Green Gate** — the warped living forest southwest of Drezen that hides the Ivory Sanctum (Ch 27). Will's form; the CRPG writes "Greengate."
- **⚠ Session 37:** **the visitor, the follower, the hunters and the arena groups are all unnamed.** ⚠ **Invidiak** and **ankou** never appear in prose. **Bounty title: none.** No item names for the shopping except *shroud*.
- **⚠ Session 36:** **Ooroon** (the coloxus; nothing published found, notes stand) · **lillend**, **babau**, **coloxus** (lowercase) · **Vellexia**, not "Vallexia" · **Nocticula**, not "Noctula." ⚠ **"Status" and "Sending" appear only in Aravashnial's letter.** ⚠ The Rapture's room keys (D1–D7) never appear in prose.
- **⚠ Session 35:** **Battlebliss** (one word) · **the Fleshmarkets** (one word, plural) · **Gelderfang** · **Irmangaleth** · **cambion** (never "cambian"). All AP spellings. ⚠ **No game names** for the monkeys, the rod or the half-share.
- **⚠ Session 34:** **Alushinyrra** (Nocticula's city; AP spelling — the notes spell it two ways) · **Vazglar** (not "Vazgal") · **Vellexia** · **the Rapture of Rupture** (AP; the notes wrote "Rapture of Rapture") · **Paladin Marr** (Aron's man; surname from the table, no first name) · **kalavakus** (lowercase; now named on the page by Aravashnial) · **gold marks** (the local coin's name in Alushinyrra). ⚠ **The shrine's room keys (B1–B4) never appear in prose.** ⚠ **No game names for the scrolls** (plane shift → a working that crosses between the worlds; regeneration → a working that regrows bone and flesh).
- **⚠ Session 33:** **Master Ostrane** — the Queen's Riftwarden (invented, Will's leave; he is the formerly unnamed advisor). **Vazglar** — one of the Midnight Isles (AP spelling; the notes wrote "Vavglar"). **nalfeshnee**, **vrock**, **bebilith** (lowercase). The paladins are unnamed. ⚠ **Room keys (A7, A8, A10…) never appear in prose; the slide's destination stays out.**
- **Blackfire adepts** — Vang's faction (Staunton's journal wrote "Blackflame").
- **Grimslakes** — the white worm/maggot demons at the Bell of Mercy (Ch 26). ⚠ **The party does not know the name.** In prose they are *worms*. **Derakni**, not "Deskari" (a session-note typo; Deskari is the demon lord).

### Party State at End of Chapter 37

**⚠⚠⚠ SESSION 37 IN BRIEF — read this first; it overrides Session 36 below where they conflict:**
- **⚠⚠ THERE IS A BOUNTY ON THE FOUR KNIGHTS:** ten thousand gold each, dead or alive, by name, **signed by Minagho in fresh ink.** The party does not know whether she lived. **(GM only: she did. Never confirm it in prose.)**
- **A nameless shadowy demon brought it** and offered to find the poster for **all four of Terendelev's scales.** Caleth refused. **She slipped Korroc's hold twice.** Her twenty-four hours ran out and she did not come.
- **Eight human bounty hunters ambushed them; all eight are dead.** Aravashnial's elementals dragged the last one under the street. **A plain human was following them** and has not been identified.
- **Shopping:** Thane a **spectral shroud** (unused), Nageru a shirt, a bottle and three potions, Caleth a ring and a better amulet, Aravashnial books, **Marr a strength belt, an amulet and a repair kit**; his armor is mended.
- **⚠ KORROC AND THANE STILL HAVE NOT SPOKEN ABOUT THE COUNCIL SECRET.** Three tries, three deflections.
- **Korroc prayed for eight hours**; Torag did not answer.
- **⚠⚠ THE ARENA RULES:** four gates, **four groups of five**, one knight in each. No attacking your own group. **It ends with one standing in EACH group, and those four go after Gelderfang.** The knights can all be last, and need not help their own groups; Korroc can heal his friends across the sand and **has kept the half-share up.**
- **Warded against fire, all four; Caleth's skin is stone.** Aravashnial and Marr are in the stands with their tokens.
- **✔ WHERE THEY ARE: each at his own gate in Battlebliss, the gates still shut.** **No advancement (Level 13, all Mythic 5).**

### Party State at End of Chapter 36

**⚠⚠⚠ SESSION 36 IN BRIEF — read this first; it overrides Session 35 below where they conflict:**
- **⚠⚠ THE RAPTURE OF RUPTURE IS IN THE FLESHMARKETS** (corrected; Chs 34–35 edited to match). They found it by following headless doves, and **performed for Vellexia**, a succubus: **Thane shot a true arrow at Nageru and he caught it**; he stepped out of Korroc's divine fire; she wanted him (*"Join me"*); then the doors were locked and the cages opened.
- **The fight:** Korroc in his golden-white fire form; Thane gutted a kalavakus; **Nageru flew** (boots); Caleth destroyed **both lillends**. **Vellexia was one blow from death**, and stopped it, delighted.
- **⚠⚠ RESULT: A GOOD REPORT TO NOCTICULA, NOT AN INVITATION** (*"Win your fight"*). **Caleth gave their name again, for Nocticula's books: *Knights of the Fifth Crusade*.**
- **⚠ TWO NIGHTS LEFT BEFORE GELDERFANG.** **A full day here is sixteen hours.** The city has no watch; nobody saw who loosed the monkeys.
- **⚠⚠ ARAVASHNIAL'S SIX TOKENS** (direction, distance, condition, speech) and a letter of thanks, hidden in Caleth's bag before the ritual. **All six carry one.**
- **⚠⚠ THE COUNCIL'S PLAN IS KNOWN TO ALL OF THEM.** Marr told it at breakfast; **Thane heard it then, realized the others had kept it from him, and said nothing (open; his player's call).** **Aravashnial had known all along.** *"This is my issue."* / *"We'll talk about this when we get home."*
- **⚠ CALETH IS A LITTLE OFF, AND THANE IS WATCHING.** Not a conspiracy, not an impostor.
- **Marr's bag is lost**; the shopping (gear, armor, sword) is **held for Session 37.** No loot from the Rapture. The way-home scroll is unused.
- **✔ WHERE THEY ARE:** the inn suite, morning, all six, about to go to the market. **No advancement (Level 13, all Mythic 5).**

### Party State at End of Chapter 35

**⚠⚠⚠ SESSION 35 IN BRIEF — read this first; it overrides Session 34 below where they conflict:**
- **⚠⚠ THE FOUR ARE TO FIGHT GELDERFANG AT BATTLEBLISS, THREE NIGHTS AFTER THE CHALLENGE.** He is an eight-foot, four-armed incubus, the arena's champion; they watched him kill five and hold up a dwarf's head. **Nageru challenged him through Irmangaleth (*"My fists"*) and holds the ticket.** **Caleth gave their name: *Knights of the Fifth Crusade*.** Marr and Aravashnial stay out.
- **⚠ WHY: Nocticula sees people by invitation only, and must be impressed first.** The Rapture of Rupture and Battlebliss are the two places to do it. **The Rapture is in the Fleshmarkets** *(corrected 2026-12-26)*.
- **Nine cambion collectors tried to buy, then take, Nageru.** Six dead, three fled; about 250 gold (*"Our bounty"*), no names. **Who sent them is open.**
- **⚠ KORROC RENEWS THE HALF-SHARE EVERY MORNING** and only Nageru had known. With no dawn he was late; he did it in front of everyone, on **all five** (*"Half of yours is mine"*).
- **⚠ NAGERU UNDERSTANDS ANY SPOKEN LANGUAGE, and now they know.**
- **⚠⚠ THE FLESHMARKETS:** at a slave auction (*"It's not illegal here"*) **Aravashnial, out of plain contempt, loosed a storm of monkeys.** A slave escaped the block. **Nageru tripped a guard** chasing another runaway.
- ~~Thane and Aravashnial have still not been told about the Council's plan.~~ **✔ Ch 36.**
- **Marr's arm is mended.** Aravashnial bought a book (title unknown).
- **✔ WHERE THEY ARE:** all six in the crowd leaving the Fleshmarkets, making for the inn. **The next session resolves it.** **No advancement (Level 13, all Mythic 5).**

### Party State at End of Chapter 34

**⚠⚠⚠ SESSION 34 IN BRIEF — read this first; it overrides Session 33 below where they conflict:**
- **✔✔ KORROC LAID THE LIFE LINK ON THE REAL ARAVASHNIAL** — first thing in the Abyss-side cave, and on **Paladin Marr**; **both at half.** Shown from Caleth's side: a long stillness, ***"With your leave,"*** then ***"Is that wise?" / "Don't argue."*** His interior cost is unwritten.
- **The dead paladins vanished** as the rift-and-ritual pressure left the cave. Where: unknown.
- **✔ A WAY HOME EXISTS: Caleth's cross-worlds scroll** (table: plane shift) in the bag of holding — **Aravashnial can read it; Korroc could cast it by spending wardstone power**; it lands 5–500 miles off, then a fold. **Caleth told everyone; they CHOSE THE MISSION.** *"And we still have a mission."*
- **⚠ CALETH WAS NEVER WHOLLY HELPLESS** (Will, for Richard): **his folds and his force dome are verbal-only.** He had a fold ready when a kalavakus came at him; **Aravashnial's Riftwarden flick** beat him to it.
- **Vazglar:** jungle under a vast cold moon; black spires; **tracks that shift** (Thane), **a jungle that attends** (Nageru), **evil with no source** (Korroc), **magic that sits differently** (Caleth). **Two kalavakus** dead (Thane, Nageru). **Nocticula's court is on ALUSHINYRRA, not Vazglar.**
- **The ruined shrine of Nocticula:** four statues woken by **a blanket, Nageru's kiss, Thane's blood and Aravashnial's prayer to Nocticula** (old Abyssal, *"researching demons"* — believable; Caleth filed a small unease) → **a portal to Alushinyrra.**
- **Alushinyrra:** vast, beautiful, **at peace** — demons, tieflings, humans, elves, dwarves going about their lives. **Vellexia, at the Rapture of Rupture in the Fleshmarkets, judges who may see Nocticula.** Nageru stopped a pickpocket incubus; **Korroc turned away a succubus in green** (*"Torag? How unusual… You must be newcomers"*). **Healing is bought:** a cambion's **bone-and-flesh scroll, 2,300 gold marks** (Caleth's gold, Thane counting — ✔ **the portable-hole grumble is paid**), **read by Nageru because Korroc could not → CALETH'S HANDS ARE HEALED.**
- **An inn at nearly twice Kenabres's prices**; **Korroc signed the register "Korroc Stonevein."** Thane cast the night-without-sleep working. **Fiendsplitter is back on Korroc and talking all the time.**
- **⚠⚠ MARR'S REPORT** (to Caleth, Korroc, Nageru; **Thane and Aravashnial were out walking**): **he and the dead paladin were Aron's men**, sent to guard Aravashnial because **the Council's three had ruled Irabeth's orders invalid and planned to take him once the four were through.** Aravashnial **argued with Ostrane** before the ritual. *"None of this is going to look good for him. When we go back."* ***"I would hate to have to go on crusade against the Riftwardens." / "Aye."***
- **✔ WHERE THEY ARE:** a **third-floor suite in an Alushinyrra inn**; Thane and Aravashnial out in the city. **Next: the Rapture of Rupture.** **No advancement (Level 13, all Mythic 5).**

### Party State at End of Chapter 33

**⚠⚠⚠ SESSION 33 IN BRIEF — read this first; it overrides Session 32 below where they conflict:** *(Andrew absent; Nageru written in for continuity, outcomes unchanged.)*
- **⚠⚠⚠ THE MIDNIGHT FANE RIFT IS CLOSED — AND THE FOUR ARE ON THE ABYSS SIDE.** Caleth read the copper plate in the Abyss, **Master Ostrane** (the Queen's Riftwarden) the other on the Material side. **Ostrane panicked and hurried; Caleth dragged him back.** It closed badly: reversal, black vortex, lightning both sides, a shriek of thousands, every crystal exploding — **and natural rock where it had been. The whisper stopped.**
- **⚠⚠⚠ CALETH'S ARMS ARE CRUSHED** — the rock came back **with his hands inside it.** **Korroc took half the FLESH damage through the link — not the crush** (Will + GM, 2026-12-12): his forearms tore, his bones held; he healed himself, set Caleth's bones by hand (healing cannot set bone), Nageru holding him, then healed most of Caleth's flesh; splinted. **Both arms useless; he cannot cast.** See `memory/caleth-hands-crushed.md`.
- **⚠⚠ ARAVASHNIAL WAS PULLED THROUGH.** Alive, under a machine plate; Thane and a paladin freed him. **⚠⚠ KORROC STILL HAS NOT LAID THE LIFE LINK** — *"Whichever side of the door that is." / "Well. This was the side."* **Will: next session, on the page.**
- **The Queen's paladins:** one alive on the Abyss side (young, arm hanging), **one dead, a third cut apart by the closing.** The Queen, Ostrane and the rest: **Material side, fate not established.**
- **Arueshalae came through to scout, then stayed on the Material side** for the ritual: *"I can't."* — *"Shut up, Korroc. You're not making this any easier."*
- **Yaniel is in Drezen's infirmary** (a Tolland took her).
- **The fight:** a **nalfeshnee split across the rift** at both casters (Thane killed it); **its colors dazed Korroc** — he was arguing with Fiendsplitter — into a vision of **clean faces** (his alone); **two vrocks** came past **Nageru, who held the back passage** against something in the dark; Thane and Korroc killed them (Korroc **guessed** the true one among images). **Korroc held Caleth out of the pull with his shield.**
- **Before:** loot into Thane's portable hole (a magic giant's breastplate and pick, **months of alchemical supplies**); the **lamia's slide** found and left; **three giants** (Thane two, Caleth one; **a fourth saw Nageru and went back**); **Radiance's dispelling light** broke the silence and **the self-mending crystal-grinding machine**; **Caleth's force-shield ring**; **Thane's blink ring** (from the Fane, S32); **three bebiliths**; **the purple lake** (*"It's what they come out of"*; Caleth's restoration scroll); **a passage up to Vazglar.**
- **✔ WHERE THEY ARE:** a plain dark cave in the Abyss, the four, Aravashnial, the paladin and the dead; **Fiendsplitter on the floor**; one way up, to the Midnight Isles. ***"Welcome to the Abyss."*** **⚠ ADVANCEMENT: LEVEL 13; all four still Mythic 5.**
- **Thane carries BOTH portable holes** (Ch 33: *"one of his portable holes"*). ~~Will wants him to grumble about carrying both~~ **✔ paid in Ch 34.**

### Party State at End of Chapter 32

**⚠⚠⚠ SESSION 32 IN BRIEF — read this first; it overrides Session 31 below where they conflict:**
- **✔ THE WOMAN WITH YANIEL'S FACE WAS A LAMIA** (illusory Iomedaen plate and sword over a scythe). She offered them Baphomet, called Iomedae's visit *"probably a dream"* (it was real: Ch 8), said **Vang "dealt with aliens"** and ***"We have made more than four heroes. Dozens."*** **Thane killed her.**
- **⚠⚠⚠ MINAGHO WAS KILLED** *(⚠ reopened in Ch 37)*. She came into the lab mid-fight; Caleth named her (the Ch 8 wardstone vision); **Thane killed her with a knife in the back.**
- **⚠⚠ BY THE RIFT, DEMONS DIE.** No banishment in the Fane: the incubi, the gibrileth, the cambion and Minagho left bodies. **Caleth's dismissal failed** (*"too close to the Abyss"*); **Nageru's ki step would not come.** See `memory/demons-banished-a-hundred-years.md`.
- **The cambion** was hammered unconscious; **Arueshalae asked to question him; Caleth refused** (*"He cannot be allowed even to talk"*); Thane killed him; she did not protest. **Some incubi fled** deeper in. **The hill giant** is dead (Nageru).
- **✔✔ THE REAL YANIEL IS ALIVE.** A cursed husk standing in the bedroom armoire; **Thane knew her face**; **Korroc broke the curse**; she woke from the Abyss. ***"This weapon is no longer mine. It is yours"*** — **Radiance is Caleth's, at full power** (table: +5 holy avenger, glaive; no power named in prose). **Nageru carried her to the Queen's camp**; the Queen has her. ✔ **Yaniel timeline:** AP 4692, ~22 years; the old figures were cut from Ch 3/29/31 (2026-12-03) — **never state a number.**
- **Arueshalae STAYED** (Will). **A second portable hole** (*"I just bought one"*; **✔ Ch 33: Thane carries both** — owed a grumble). **Caleth's aura and spell inversion are NOT mythic.**
- **✔ WHERE THEY ARE:** in the Fane's **alchemy lab**, the four and Arueshalae, healed — *"Aye. Everyone set?"* — the mistress (unnamed, now warned) and the rift ahead. **No advancement.**

### Party State at End of Chapter 31

**⚠⚠⚠ SESSION 31 IN BRIEF (Book 4, *The Midnight Isles*, begins) — read this first; it overrides everything below where they conflict:**
- **✔ THE IMPOSTOR IS CAUGHT.** Caleth scried it (an hour, with the shirt off the study chair) **walking the lower town wearing NAGERU'S FACE** between Aravashnial and Arueshalae, whom it had lured out of the gate. *"Take it alive."* Nageru, Caleth, Korroc (three measured blows). **A doppelganger — a mercenary, not a demon — after Arueshalae's bounty** (Jerribeth's 1,000 pp, **still on**; *"her employers would pay it"*); its job was to stop the search for Aravashnial: *"It worked."* **In the anti-magic cell**, where it can't hold a shape. ⚠ **How it beat every check: *"I'm good."* OPEN.** ⚠ **Korroc's life link on Aravashnial: still not laid.**
- **Vang's coded journal decoded** (Caleth, Thane, Aravashnial): **crystals = fossilized lifeblood of assassinated demon lords, mined on Nocticula's Midnight Isles without her permission**; elixirs; **the wardstone chisel**; **plans for a Nahyndrian golem**; **Minagho and Hepzamirah** courting Nocticula; **the rift at the Midnight Fane** (✔ Jerribeth's "the Fane").
- **Fiendsplitter is back with Korroc. Thane has a portable hole.**
- **⚠⚠ QUEEN GALFREY CAME TO DREZEN** and gave the mission: **close the Midnight Fane rift** with **copper plates** from **the Lexicon of Paradox** (Caleth reads every language on them — he knows them all; no mystery), **powered by the four**; **someone must hold a plate on the Abyss side and the rift closes behind them**; **destroy the factory**; **keep Nocticula out of the war, or make an agreement.** **Talismans of True Faith** (Torag, Irori, Alseta; Caleth's hidden). **She comes as far as the Fane.** ⚠ **Who goes through is not decided.**
- **Arueshalae guides.** Teleport scroll; 240+ miles west; ten folds (Caleth eight). **She goes only as far as this side of the rift.** Aravashnial came too.
- **✔ WHERE THEY ARE: INSIDE THE MIDNIGHT FANE** — the four and Arueshalae, disguised with Templar marks, **taken by an incubus to an audience with its unnamed mistress, who expected them**; past a speaking Deskari statue, a hill giant, a crystal-packing room. **In A5: a cambion making elixirs, a gibrileth — and a woman in Iomedae's armor with YANIEL'S FACE. "Yaniel." Cliffhanger.** The Queen's camp is a mile out. **Fiendsplitter is in the portable hole.**
- **No advancement.** Level 12, all four Mythic 5.

### Party State at End of Chapter 30 — and Interlude 3 (Ch 30.5)

**⚠⚠⚠ INTERLUDE 3 IN BRIEF (the GM's interlude; about two weeks in Drezen after the rescue) — it overrides Session 30 below where they conflict:**
- **Aravashnial recovers.** Light and sound unbearable at first; a dark private room; **no touching without warning and permission**; Sosiel's cane; **no scars**; back in his own study after about two weeks, sharp-tongued again. **His staff is repaired** (Thane and Korroc: mithral core, cold iron inlays — Joran's idea — and the moons recarved with the father's fragments set in). **His arcane bond is NOT restored**; he has not tried.
- **⚠ The debriefing:** *"Field Agent. Assigned to Kenabres, currently serving as Riftwarden advisor to the command of Drezen."* Vang recognized him by his spellbook and wanted Riftwarden operations, safehouses, personnel, wards and **methods of identifying demonic infiltration** — *"Not voluntarily"* — **and he cannot say what was taken.** **A neh-thalggu implanted the crystals.** **He watched the impostor take his shape**: featureless, gray, then him, injuries and voice included. ⚠ **What it is and where it went are still OPEN.**
- **⚠ The Riftwarden Council** sent three representatives, who wanted him removed for interrogation. **Irabeth refused.** They oversee the Drezen safehouses; one may stay as advisor and must work with him. See `memory/riftwarden-council-in-drezen.md`.
- **⚠⚠ CALETH TOLD ARAVASHNIAL HE KNOWS — in front of Korroc, Thane and Nageru.** Why he never told: **Riftwardens forbid family ties; the Council did not know the brothers were brothers and erased Caleth's identity**; later, *"I no longer knew how."* **The family was from Kyonin; the three moons are its crest; the Ch 28 book is Aelariel's spellbook**, and Aravashnial has it. Caleth is still angry; most of his questions are still unasked.
- **The Purity Forge can reverse corruption.** **Joran**, taught and then trusted by Thane, **turned an unholy longsword holy**, then guided **Vang's black robes to WHITE ROBES OF THE ARCHMAGI — now Caleth's.** **Yaniel's armor went to Irabeth.** Caleth wants a keener edge on Radiance (not recorded as done).
- **Thane is hunting the impostor** through every gate record and thinks it may still be inside Drezen.
- **⚠ Korroc reached for Aravashnial on the first night and stopped. The life link is still NOT laid.**
- **Book 3 is over; Book 4, *The Midnight Isles*, begins with Session 31.** Still **Level 12, all four Mythic 5.**


*(Ch 30 is the last written chapter. `sessions/` has notes through session 30.)*

**⚠⚠⚠ SESSION 30 IN BRIEF — read this first; it overrides everything below where they conflict:**
- **⚠⚠⚠ THE ARAVASHNIAL WHO LIVED IN DREZEN FROM Ch 24 TO Ch 30 WAS AN IMPOSTER, AND IT IS GONE.** The real elf was **in a cell in the Ivory Sanctum the whole time.** The copy rode back from the bell fortress with **Aron Kir** that morning, four hours side by side, sat down in its study with three books open and a cup of something, pushed its chair back and **walked out of Citadel Drezen.** The cup was **cool but not cold.** **The citadel searched itself all night and found nothing.** ⚠⚠ **What it was, how it passed detect evil / detect magic / greater dispel / lie-detection / a paladin's sight a hundred times, where it has gone and what it heard in the command room since the spring are ALL OPEN.** ⚠ **Nobody has told the real Aravashnial.** See `memory/aravashnial-taken.md`.
- **✔✔ THE REAL ARAVASHNIAL IS RESCUED AND IN DREZEN'S INFIRMARY.** Found by Korroc's lifesense in a **silenced, darkness-warded cell block**; starved to nothing, rows of even cuts up both arms and shins, **a second collar** (four green stones, trapped, no mechanism), **a ring of needles round his neck**, and **five Nahyndrian crystals under the skin.** **Thane got the collar off in ten minutes** with the Ch 28 sketchbook and **the Abyssal he has been studying quietly for a year.** **Korroc cut all five crystals out and crushed all five.** ⚠ **Something is still wrong with him and Korroc cannot find it.** He woke once: ***"Is that really you this time?"*** — and what calmed him was **Desna's name.**
- **⚠⚠ CALETH'S SPIRAL TOOK HIM AT THE CELL-BLOCK DOOR AND SHOWED HIM THE LABORATORY — AND HE TOLD THE WHOLE PARTY ALOUD.** They were making Aravashnial **a spy who could walk into Drezen**; **he resisted**; it took too long, so they **gave up and made a copy instead.** Then **Vang force-fed him a Nahyndrian elixir and attempted a soul transfer — and it FAILED.** Black eyes, two voices from one throat, ***"Get out,"*** and Vang stepping back: *"The vessel was prepared. The elixir was correct. The transfer should have been complete."* Then, shouted in his face: ***"What did you do?"*** — ***"Nothing."*** ⚠⚠ **HOW HE DID IT IS COMPLETELY OPEN. Vang never found out. He has not been asked.** Korroc: *"Insufferable man."*
- **⚠⚠ KORROC HAS NOT LAID THE LIFE LINK ON HIM.** He sat with his hand six inches over the man's chest and could not — **because his paladin sight cleared the copy a hundred times, and because it is the second time** (the first was the chained succubus in the cellar below Drezen, Ch 15, which he has never told anyone about). *"I'm sorry. Give me a day."* He stayed all night. ⚠ **Open. Do not resolve off-screen.**
- **✔ THE IVORY SANCTUM IS CLEARED AND THE MISSION COUNTS AS COMPLETE.** The **entrance chamber** (empty), the **two curtained rooms** off the temple (a **Circle of the Abyss** — the same rune as in Vang's study, broken with Korroc's cold chisel by Thane; and a small Baphomet statue Thane smashed), the **web room** (three unnamed crab-things with human brains kept in blisters under the shell — **the fibers do not burn**), the **laboratory** (two dissected shackled humans; Korroc gave last rites), the **cell block**, a **wide hallway** (two sleeping fiendish minotaurs, killed by Thane alone), and **Jerribeth's chamber.** **The basilisk at the front gate was left alone.** Nothing was done to destroy the Sanctum.
- **⚠⚠ JERRIBETH'S UNFINISHED LETTER TO HEPZAMIRAH** — the crab-things are *aliens* of **the Dark Tapestry** and **Vang had been supplying them with sacrificial victims**; she had failed to bend their minds and meant to keep trying; **"Minagho's serpentine scum and her insane scientist have finally perfected the [elixir] recipe"** and **the last four demons to drink it survived with ease**; *"the next shipment from **the Fane**"* (capital F, **not Nageru's**, unidentified); and it **breaks off mid-sentence**: *"And in regard to the Drezen situation, you need not fear. I am in the process of"*. Also off her desk: **six pages of Templar recognition signs** for Anevia. See `lore/factions.md` items 95–106.
- **New gear:** **Vang's black robes of the archmagi** (burned but unfrayed — Caleth means to try them on the Purity Forge with Joran and Korroc), **a flying carpet** (taken in Ch 28, identified now), two **+1 oversized glaives**, **two wands of confusion** (Thane: *"Burn them"*), gems and ore, the laboratory record book, the second collar. All in Caleth's bag.
- **⚠ ADVANCEMENT: NONE.** Still **Level 12, all four Mythic 5.**
- **✔ WHERE THEY ARE: Citadel Drezen, the night of the rescue.** Aravashnial in the infirmary corner bed with Korroc on a stool beside him in his arming coat; Arueshalae in the fortress; **the whole citadel awake, on alert, and finding nothing.**

**⚠⚠ SESSION 29 IN BRIEF** *(superseded where Session 30 conflicts):*
- **✔✔ XANTHIR VANG IS DESTROYED, AND THE PARTY BELIEVES SO** (Will). In the Sanctum's long entrance hall: Radiance through him, its stored spell released as cold, the worms swarmed Caleth, and **Caleth detonated fire from his own body**, then **a mythic fireball over the scattered worms.** Not one moved. ⚠ He had a contingency of temporary vitality, so **which blow killed him is uncertain at the table**; the chapter makes it Caleth's uncertainty. **Do not reopen it without the table.** See `memory/xanthir-vang-and-the-note.md`.
- **⚠⚠ CALETH SAID IT ALOUD:** ***"You killed my father. You killed my mother."*** **The party (and Arueshalae) now knows Vang killed Caleth's parents.** Still private: their names, that they were Riftwardens, that Aravashnial is his uncle. *(Will: may change if Richard objects.)*
- **⚠⚠ JERRIBETH WAS A GLABREZU** (revealed: *"Huh. Not a succubus."*) and **Nageru banished her** (*"You will not get away again!"*). **Table rule: demons are banished home for a hundred years, never killed on the Material Plane.** See `memory/demons-banished-a-hundred-years.md`.
- **The Spiral burned from the landing on** (Caleth grabbed it once, everyone saw, Korroc felt it down the link; nothing said) **and went quiet after the fight.** ⚠ Why is NOT established.
- **Vang's trophy room** (behind an arcane-locked door in a robing room off the forge passage; a **lead-lined room of necromantic runes** that tried to take a memory from Caleth, a **thanadaemon**, **two shadow demons**): on **invisible shelves only Caleth could see**, **YANIEL'S ARMOR (+3 mithral full plate)** and **THE BLACKWING LIBRARY'S STOLEN BOOKS**, plus armor, weapons, chests. **Korroc carries a staff of healing.** Everything else is in Caleth's bag.
- **Caleth's permanent see invisibility and darkvision** (permanency, since 9th level after Drezen) are now canon.
- **The whole Sanctum blocks teleportation.**
- **Thane shot Fortune's Arrow at Vang, missed, and recovered it.** **Nageru's fireball flask is still unthrown.** Two half-fiend minotaurs, four templars, three kalavakus (unnamed in prose) killed or banished.
- **✔ WHERE THEY ARE: in the Sanctum's long hall** (entrance chamber, middle room, Baphomet's temple), the fight over and the bodies searched. **Arueshalae: several rooms still unlooked-at, and the basilisk at the front door.**
- **⚠ ADVANCEMENT: LEVEL 12; CALETH MYTHIC 5. All four are now Level 12, Mythic 5.**

**⚠⚠ SESSION 28 IN BRIEF** *(superseded where Session 29 conflicts):*

- **✔ WHERE THEY ARE: still inside the Ivory Sanctum, in the forge workshop off the north hallway**, after a short pause, **about to move on.** **Vang has NOT been found** — the party is still looking. Unexplored: **the stair down** off the north hallway. *(All three ivory-room doors are opened: south = study, west = bedroom, north = training room.)* Full room list in `lore/worldwound.md`.
- **Vang's rooms:** his **study** (a **seven-armed rune in iron** in the floor, unidentified, possibly set against the good — everyone walked round it), his **bedroom** (nothing), and **the sarcophagus of worms where Caleth judged he sleeps — smashed by Korroc.**
- **⚠⚠ CALETH HAS THREE BOOKS FOR LATER:** **Vang's spellbook** (open shock), **Aravashnial's spellbook** (recovered from Vang's desk; a near-smile), and **a book with Aravashnial's three-moon mark cut with a difference** (middle moon full; **inside his coat, said nothing**). Also **a coded Abyssal journal** he slammed shut, **a collar sketchbook** in a language he cannot read, and **two empty purple-stained vials** (Thane privately: the elixirs). See `memory/the-three-moon-mark.md`.
- **⚠ CALETH CARRIES THE BAG** (bag of holding) with everything: the books, **Vang's trophies** (signet ring, symbols of Iomedae and Torag, a mithral leaf, more — unidentified), **ambrosia**, **an arrow** (table: Fortune's Arrow; unnamed in prose), a platinum coffer, potions/wands/scrolls, **wine and candied fruit**, **the war-room papers** (hidden agents, tunnels, shrines, army movements, **elixir distribution schedules** — **to Aron first, then Irabeth**), the forge's weapons, and **a master's tools Korroc is taking home.** **Nageru carries a word flask with Caleth's fireball in it.**
- **⚠⚠ THE COLOXUS CONFUSED THANE.** He did not know one face in the room, **stabbed his own leg twice, knifed Nageru, and put the punch dagger into Korroc's side** — and came back knowing he was there for all of it. **Korroc refused to drop the link** (*"Because you're on it"*); **Nageru pulled both punches**; Thane called his cousin **"Korroc"** for the first time. **Caleth: *"I understand."*** **To Nageru, later: *"That's twice." / "Yes. Twice."*** ⚠ The possession is still unspoken.
- **One man escaped the training room unseen** (soldier or caster: unknown). **The black-robed casters may be Blackfire adepts**; nobody knows. Killed: seven + two templars, two robed casters, the forge woman; banished: a coloxus and a hezrou.
- **No advancement** (Level 11; Caleth Mythic 4, the rest 5).


**⚠⚠ SESSION 27 IN BRIEF — read this first; it overrides Session 26 and everything below where they conflict:**
- **⚠⚠ THE IVORY SANCTUM IS LOCATED, AND THE PARTY IS INSIDE IT.** Arueshalae pointed to it on the command-room map: **the Green Gate, southwest of Drezen**, a warped living forest; the Sanctum lies along **a hundred-foot gorge** south and west of the trees. The front gate is veiled and guarded by a basilisk; **she led them in by the back way** (*"as one of them"*) through **two illusory walls**. **Three retrievers** (the kind that chased Aravashnial home; Caleth said so aloud) and **two derakni** were destroyed. **✔ WHERE THEY ARE: in a thirty-foot ivory-tiled labyrinth room with a carving of Baphomet holding a crescent-moon glaive, and three doors.** *"Which one?"* That is where the table stopped. See `lore/worldwound.md`.
- **The briefing:** **Vang holds the Sanctum because Hepzamirah**, daughter of Baphomet and leader of the cultists, **is in the Abyss harvesting Nahyndrian crystals for elixirs.** Killing Vang and destroying the Sanctum **stops one** delivery point. Defenses: Jerribeth, templars, the basilisk, followers of Baphomet, **Blackfire adepts** (Vang leads them). Vang is *"not a single thing any more"*; **he wants Arueshalae taken back.** The hag was **Jaruunicka**. **Horgus** came in late. ⚠ **Aravashnial did not react.**
- **⚠⚠ FIENDSPLITTER IS IN DREZEN, LENT TO IRABETH** (*"I'm coming back for it"*), because it would want Arueshalae every hour. Still sulking; silent. **Korroc fights with the warhammer.**
- **⚠ LEGENDARY ITEMS:** **Korroc's shield, Thane's punch dagger, Nageru's amulet (of mighty fists)**, after a day's sitting on the Purity Forge floor guided by Nageru, with Joran watching. No visible sign. **Not a tier change.** See `memory/legendary-items-and-the-axe.md`.
- **Korroc and Joran mended the armor's straps together and clasped hands, the first time.** Joran is **restricted, not guarded.**
- **⚠ CALETH'S THIRD DREAM: his alone.** Vang, Nahyndrian crystals, *"four living examples"*, a tortured chained man with a familiar voice, *"Another interesting specimen."* **Korroc felt heat and fear down the life link** and let it be. ⚠ The chained man is NOT identified.
- **⚠ THE LIFE LINK HAS A RANGE** (Will): it drops when someone is teleported away and comes back when near.
- **The Bell of Mercy:** **Irabeth is bringing it to Drezen.** Caleth carried **twenty** to the fortress (five folds there, five back): soldiers, **Aron, Anevia, Aravashnial**, a Drezen wizard to take over teleporting, camp staff, engineers. **Aron: report back *here* before going to Drezen.** **Aravashnial holds the anti-magic collar now.**
- **Travel:** **Caleth's conjured horses** (from a scroll out of Aravashnial's archives, **not** scribed by him) last ~six hours and are recast each morning; Nageru walks. **Thane cast the night-rest working.** **Thane felt watched all night**, never explained. Caleth's **dimensional slide** carries all five a short way. **Arueshalae is armed, healed, and can fly again.**
- **No advancement** (Level 11; Caleth Mythic 4, the rest 5).

**⚠⚠ SESSION 26 IN BRIEF — read this first; it overrides Session 25 and everything below where they conflict:**
- **⚠⚠ ARUESHALAE IS IN DREZEN, UNDER CALETH'S PROTECTION.** Found in the one tower of a **ruined fortress of Desna**, a week west of the fane through a **petrified forest**. **Thane rang the Bell of Mercy** (silver, Desna's runes): **it hallows the tower only**, for a limited time and a limited number of ringings, and **she sat in it unharmed.** Korroc: *"She's not evil."* Her story: **Desna quickened her soul** (*"Even demons can dream"*). **⚠ SHE KNOWS WHERE THE IVORY SANCTUM IS** — location **NOT established**. Caleth: ***"I am going to kill him."*** The dwarves overruled Caleth and Nageru about bringing her back; in the command room Caleth told Irabeth, Aron, Sosiel and Anevia: ***"She is under my protection… If she is touched — they will deal with me."*** See `memory/arueshalae-and-the-bell-of-mercy.md`.
- **⚠⚠ THE NIGHT TALK (Caleth only):** at the Gray Road Aravashnial asked where Vang is, said ***"He still has my book. I want it back"*** (which book: open), and **pressed Caleth to doubt Nageru** (*"How much do you trust him?"*). Caleth: *"It's the unwilling part that worries me"* / *"I could trust him with my life."* **Caleth read him as nervous and has told nobody.** ⚠ Still do not name the Ch 25 tell.
- **The hunt is broken; the annis hag is DEAD** (Thane, invisible, from behind). **No cultists.** Two drakes with incubus riders, a derakni, a hezrou, a bebilith, grimslakes (unnamed to the party), three wisps.
- **Korroc's armor was stripped off by the bebilith** — straps torn, metal unmarked; he will mend it. **Fiendsplitter is sulking** because he stuffed it in his pack rather than let it at her.
- **All four horses bolted and are lost.** Aravashnial was treed and bitten; Caleth healed him. The **Bell was left in place** (dimension-locked, house-heavy); the table wants it in Drezen someday.
- **⚠ Caleth uses mythic enduring armor, NOT mage armor.** See `memory/caleth-enduring-armor.md`.
- **✔ WHERE THEY ARE: in Drezen's command room, the night of the fight**, with Arueshalae, Aravashnial and the leadership. **No advancement** (Level 11; Caleth Mythic 4, the rest 5).

**⚠⚠ SESSION 25 IN BRIEF — it overrides Session 24 and everything below where they conflict:**
- **⚠⚠ ARAVASHNIAL CANNOT CAST — WITH THE COLLAR OFF.** A perfect cantrip, twice, nothing. Caleth suspected a curse; **his greater dispel landed and found nothing to take hold of.** Cause **OPEN.**
- **⚠ HIS ESCAPE STORY PASSED EVERY CHECK.** Caged in **a second cave** (location unknown) after Jerribeth's color burst knocked him out in Ch 22; **chain round a guard's neck, took the key, walked east**; the retriever spiders came after. Vang questioned him about Drezen and **the knights' powers**; *"I told him nothing."* **Caleth: no tracking magic, no evil. Thane cast the lie-detection (Korroc was pinned in the infirmary): no lies — "if the spell took."** Irabeth's debrief is deferred.
- **⚠⚠ THREE OF FOUR NOTICED SOMETHING WRONG IN HIS MANNER** at the fane fire — **Nageru, then Korroc, then Caleth. Thane did not.** Nothing said. ⚠ **GM deliberately vague: do not name a tell or pick an explanation.**
- **⚠⚠ ARUESHALAE REACHED NAGERU IN A DREAM, BY NAME.** *"I asked for someone who might listen before deciding what I am. And something answered."* Hunted by **an annis hag** (probably Staunton's Sifkesh-sworn hag — party inference) in **a ruined fortress far west, past the Gray Road**; **the Bell of Mercy** in its SE tower — *"They fear it."* *"Find me."* **Joran pointed to it on the map (unexplained) — a week at least.** The party is going. See `memory/arueshalae-and-the-bell-of-mercy.md`.
- **The dawn attack — Vang's ultimatum, late:** drakes as distraction, **a glabrezu through the courtyard wall unseen** (how — OPEN), a second in the north range, **incubus riders**. Thane and Nageru banished the glabrezu. **Irabeth and Aron minor hurt. Drezen is short of ballista bolts and soldiers.**
- **✔ WHERE THEY ARE:** within the hour of deciding, Caleth **folded five people and four horses to the restored fane of Irori** (no monks; ~five pilgrims). They stay that day and night for Caleth to recover, then **ride west** — Nageru on foot. **Aravashnial is with them, without his staff** (four pieces, left in Drezen).
- **No advancement.**

**⚠⚠ SESSION 24 IN BRIEF — read this first; it overrides Session 23 and everything below where they conflict:**
- **✔ THE STONEVEIN FATHERS ARE DEAD, AND THE THREAD IS CLOSED.** At **Sesker's Gully** (the abandoned village on the Khar-Zadûn graveyard and waystation), a laid-to-rest specter led the party to **five crude graves: THOREK and BORIN side by side**, three others unknown. **Borin died there of his wounds and Thorek buried him; Thorek went on, died somewhere unknown, and two unknown humans carried him back.** Dagna ruled they **stay there** among Khar-Zadûn's dead. The GM's note called it *"the end of this whole thread."* See `memory/the-fathers-are-buried.md`.
- **✔ ARAVASHNIAL IS HOME.** He walked in from the west for days, chased by **three construct spiders** (the party destroyed them); **Thane picked off the anti-magic collar** (Caleth has it); *"Been walking. For days."* He is **asleep in Drezen's infirmary** under Korroc's life-bond. **How he got out is OPEN.** Caleth still has told no one he is his uncle.
- **⚠ CALETH SHOWED THE PARTY THE SPIRAL** after a waking vision (*"Interesting"*) and a dream of Vang touching it. *"I have been told it is the mark of the Seeker's Spiral… it seems as if Vang is finding me through it."* **Not what it means; not who told him.** **Thane caught "I have been told" — and later Caleth's face at the bedside — and suspects more.**
- **✔ FIENDSPLITTER IS KORROC'S** (Thane threw it to him in the crypt). It talks in its wielder's head and calls demons at range.
- **New gear:** **Caleth — the Pauper's Thighbone** (an artifact; nine gold runes that feed spells and keep a ledger of the bearer's generosity), **the anti-magic collar**, a horn, arrows. **Korroc — a ring** (powers unestablished). **Thane — boots** (longer stride, long jumps) and arrows. See `lore/items.md`.
- **Vang's week ran out and nothing came.** Then Aravashnial walked home. *(This and Thorek's being among the dead the two humans brought back are prose-only, not in the notes — ✔ confirmed by Will 2026-10-04; the GM has read Ch 24.)*
- **Thane asked Sosiel to speak with his father** — *"highly unusual"*; not refused, not agreed. Open.
- **A gold light from the specter's chest wrapped Thane and "found nothing it was looking for."** Unexplained.

**⚠ SESSION 23 IN BRIEF — the Ch 22 state below still holds except where this or Session 24 overrides it:**
- **ARAVASHNIAL IS CALETH'S UNCLE.** His brother **Aelariel** (Spireborn elf, Riftwarden) and **Talia Aranor** (human, Riftwarden) were Caleth's parents; Caleth was born in **Kenabres**, 14 Sarenith 4689 AR (~25 now). Found in Aravashnial's **locked journal** (with Caleth's burned birth certificate) and **two letters sewn in his field journal's cover.** **Caleth has told no one.** He now **believes the Riftwarden Vang boasted of murdering in Ch 22 was his father.** See `memory/caleth-parents-and-uncle.md`.
- **VANG'S ULTIMATUM, by quasit:** abandon Drezen within the week or *"he will come and take more."* Korroc: *"Nope."* Irabeth is fortifying. **The party left on day four with ~three days left.**
- **Scrying Aravashnial now fails every time** — once violently denied. **Caleth's Spiral burns in dreams** of a shadowless man and of Aravashnial behind an iron door; he believes Aravashnial is reaching for him. Nobody has seen the mark.
- **DAGNA STONEVEIN IS IN DREZEN**, working as a stonemason. **Thane told her about the fathers in person** — the unwritten-letter thread is closed.
- **The escape tunnel is open; none of the bones are dwarven.** Via Sosiel's speak-with-dead: the fathers made the escape work; **the dead man does not know if they got out**; **Borin was injured**; they aimed for **a crypt with supplies, north up the riverbed** — Dagna: **the Khar-Zadûn graveyard and waystation, a day north and a little west.**
- **✔ WHERE THEY ARE AT THE CLOSE OF Ch 23: camped several hours north of Drezen along the dry riverbed, the four of them alone**, riding for the waystation. Thane: *"I need a horse."*
- **A rift-drake raid** (five drakes, lance-riding cultists) hit the excavation as a target of opportunity; Thane was carried off and got back. **Thane's scale was used (levitation; 3/day).**

**Advancement:** All four PCs are **Knights of the Fifth Crusade** and mythic. **⚠⚠ CURRENT: LEVEL 13, ALL FOUR MYTHIC 5** — **Level 13 in Session 33**; Mythic 5 for all four since Session 29 (Caleth's 5 for Vang); **Sessions 30, 31, 32, 34, 35, 36 and 37: no change.** **Sessions 25–28: no change.** **⚠ SESSION 24: LEVEL 11 GESTALT. Nageru, Thane and Korroc are MYTHIC TIER 5; Caleth is MYTHIC TIER 4.** **Thane and Korroc's 5 is for completing the fathers' plotline.** **Nageru has been 5 since Session 22** (the fane put him one ahead; he rose again when the rest reached 4 — earlier records here had him at 4, wrongly). **Caleth is next**; Will expects Vang. *(Session 22 record follows, minus Nageru.)* Nageru reached 4 in Session 21 for the fane; **Caleth's came in Session 22 for killing the Woundworm** (⚠ *not* for rescuing Aravashnial — that failed), and the GM brought **Korroc and Thane** up with him to level the party. ⚠ **Tiers are still granted PER CHARACTER by personal quest** — Thane's and Korroc's remain unstated — so do not assume they stay matched, and check before recording any future change. See `memory/mythic-tiers-personal-quests.md`.

**Where they are and what they're doing:**
- **DREZEN IS TAKEN.** The citadel is held, the **Sword of Valor is RECOVERED (Ch 18)** and flies over it. **The objective of Book 2 is complete.**
- **The Queen's new mandate (Ch 19):** use Drezen as a base of operations and **explore the Wounded Lands to the south and west** for anything usable against the demons. Consult Sosiel, Aron, Irabeth on the region's history and legends. Reinforcements came north with the letter.
- **✔✔ AT THE CLOSE OF Ch 30 THE PARTY IS IN CITADEL DREZEN**, the night of the rescue. The real Aravashnial is **in the infirmary corner bed**; **Korroc is on a stool beside him in his arming coat, breastplate against the wall, and he stays all night.** Arueshalae is in the fortress. Aron and Irabeth have the citadel on alert and **it searches itself until dawn and finds nothing.** **The Ivory Sanctum is cleared and abandoned behind them.** *(Ch 28 close, superseded:)* **At the close of Ch 28 the party (and Arueshalae) was still inside the Ivory Sanctum**, in the forge off the north hallway, Vang not found. *(Ch 27 close: the ivory room with three doors.)* *(Ch 26 close, superseded:)* **At the close of Ch 26 the party was in Drezen's command room** with Arueshalae under Caleth's protection, Aravashnial in a chair with his leg up, and Irabeth, Aron, Sosiel and Anevia. *(Ch 25 close, superseded:)* **At the close of Ch 25 the party was at the restored fane of Irori**, thirty miles west, with Aravashnial and four horses, about to ride west for the Bell of Mercy. *(Ch 24 close, superseded: **✔ The party is in Drezen at the close of Ch 24**, the evening Aravashnial came home; Korroc at his bedside, Caleth on the floor beside it, Thane on the step outside.)*
- ~~**⚠ ARAVASHNIAL IS TAKEN, AND Ch 22 WENT AFTER HIM AND FAILED.**~~ *(Historical — he is home as of Ch 24.)* The dragon was a **Woundworm named Scorizscar** — six legs, red, acid breath — **sent by Jerribeth**, and **Nageru killed it.** The party teleported into a cavern near the **Molten Scar**, **recovered all four soldiers alive**, wounded Jerribeth badly and lost her to a contingency spell — and **a templar teleported Aravashnial out mid-fight while Caleth was pinned to the ceiling watching.**
- ~~**⚠⚠ XANTHIR VANG HAS HIM.**~~ *(Ch 22 state; superseded by Ch 24.)* Established by a second scrying: an iron cage too small to stand in, a beaten face, a **black collar with a green crystal and needles**, and a **worm that walks** with no footsteps. **The scrying was SEVERED.** ⚠ **For lore he is alive; the party knows only that he *was*.** Vang has also **noticed Caleth.** See `memory/aravashnial-taken.md` and `memory/xanthir-vang-and-the-note.md`.
- **⚠⚠ VANG KILLED CALETH'S PARENTS**, and Aravashnial wrote it down for him on a page he never handed over — **quoting the Lantern Seer's third vision verbatim, which Caleth has never told a living soul.** ⚠ **How the elf knew it is unexplained. Do not resolve.** **Caleth has told nobody about the note.**
- **⚠ AN ABYSSAL RIFT** was burning at the far end of that cavern at midday and was **gone by evening.** Nobody investigated. ⚠ *Do not resolve.* See `memory/the-rift-at-the-molten-scar.md`.
- **✔ THE FANE OF IRORI IS FOUND AND RESTORED (Ch 21)**, thirty miles west, and **Nageru is the Son of Irori.** See `memory/fane-of-irori.md`.
- **A shared vision (Ch 21):** all four saw Delamere's crystal coffin melting away, at the same instant, in Drezen. Unexplained.
- **⚠ KORROC IS CLANLIEGE OF THE GRUNHULD-WINTERSUN (Ch 20)** — a Kellid clan of about four dozen, won by killing **Marhevok Grunhuld-Wintersun** in a challenge the man broke, and **resettled at Vilareth Ford**, where they doubled the size of the camp. **Beverach** leads them in his absence. Korroc promised them that **when the war ends they go wherever they want.** Irabeth: *"It won't be a problem unless it becomes a problem."*
- **The raids on Vilareth Ford have stopped.** That was Korroc's first order as their liege.

**The Stonevein arc — ✔ CLOSED in Ch 24 (the fathers are dead and buried at Sesker's Gully; see above).** The record below is kept; read it as history:
- **⚠ THE FATHERS SURVIVED (Ch 19).** Thorek and Borin were **captured, not killed**; **Staunton Vhane arranged the ambush**; they were put to work on the citadel they had helped build, dug **twenty feet** to a pre-fall water tunnel over better than a year, and escaped into the dry riverbed east of Drezen. **Neither is on the list of the dead. Neither was recorded as recaptured.** ~~WHERE THEY WENT IS OPEN~~ **✔ Ch 24: Sesker's Gully, and both are dead.**
- **The riverbed east of the walls is now a standing location with a claim on the party.** Aravashnial had the eastern bridge repairs moved up the list for exactly one reason: *"if you intend to find out where your fathers went, this is where their trail begins."* Aron's engineers open that ground over the following month.
- **Helja Stonevein is DEAD** (Thane's mother — *how and when is NOT established; do not invent it*). **Dagna Stonevein is ALIVE and, as of Ch 23, IN DREZEN** (she wrote to both cousins in Ch 19; she intended to come south after seventy-five years, and did). **Drezen was the family's home** — Dagna and Helja knew its streets first; the four met and became a family there.
- **Thane's banked flame has changed shape a third time.** Not vengeance, not the wrong record — *his father was a nuisance in a ledger for a year and dug his way out*, and Thane's private, unshared conclusion is ***"I could not have done that."*** Do not let him make peace with it quickly.
- **⚠ And a fourth (Ch 24).** The answer came — *"there was nothing behind it but a dwarf"* — and what he carries now is **the two strangers who brought his father back**, for life, and the question he will never ask in front of a priest: ***"Did you know we were looking?"*** Not a quest; the GM closed the thread.
- ~~Thane means to write to Dagna about the fathers and has not yet.~~ **✔ Closed Ch 23: he told her in person.** Korroc owns the grief; Thane owns the investigation. Keep that split.
- **Staunton arranged the ambush and Staunton is dead** — killed in Ch 16 over Thane's explicit objection after he asked for the man alive (*"Three days,"* was his estimate). **That disagreement is now permanently unresolvable and neither cousin has spoken of it. Live thread.**

**Per character:**
- **✔ Ch 34: HE HAS LAID THE LINK ON THE REAL ARAVASHNIAL** (at half, after a long stillness; the cost is his and unwritten). The sight wound below is NOT healed by it.
- **⚠⚠ KORROC (Ch 30) — THE LIVE WOUND IN THE PARTY.** His paladin sight cleared the impostor a hundred times over two months, **and it is the second time it has failed him** (the first was the chained succubus in the cellar below Drezen in Ch 15, which **he has never told anyone about**). He got as far as *"And it's the second time"* to Nageru in the gorge and stopped. **He has not laid the life link on the rescued Aravashnial and could not make himself do it** — not because he doubts this one, but because **he no longer trusts the part of him that does the thinking.** *"I'm sorry. Give me a day."* ⚠ **Open; do not resolve off-screen.** He is also **carrying the master's tool roll from the Sanctum forge** and using it constantly — the chisel that broke the circle and the tongs that took the crystals out both came out of it.
- **⚠ THANE (Ch 30):** **he has been studying Abyssal quietly for about a year** and it is how the collar came off; Korroc worked out it started on Staunton's ledger and said nothing. **He refused to take the collar off until he was asked rather than ordered** — *"We don't know if that's the real Aravashnial"* — and **he was right to ask, and nobody has an answer to him.** **The chest crystal spoke to him** and he has not said what it said. He said **"Burn them"** about two wands of confusion, which is the only thing he has ever said about Ch 28.
- **⚠ CALETH (Ch 30):** **the Spiral took him once more**, at the cell-block door, and showed him the laboratory — **and he told the whole party, aloud, in two halves.** It has been quiet since. He **identified the black robes of the archmagi** and means to take them to Joran and the Purity Forge. **He put down the orders and asked**: *"Thane. Please take this collar off of him."* ⚠ **He has still told nobody that Aravashnial is his uncle**, and has said nothing about the Gray Road night talk now that he knows who he was talking to.
- **⚠ NAGERU (Ch 30):** **he breathes acid** — a ki ability out of his southern training, *"It is old"*, never seen before and not remarked on since. **He and Korroc said the fane-fire thing aloud to each other in the gorge**: *"We were right." / "We had nothing to say." / "We did everything there is to do, brother. There was nothing to find."* **His fireball flask is still unthrown.**
- **Korroc** now carries **boots of speed** (found in Drezen's stores) and can **widen the life-bond to take half** of a companion's wounds. He wears **the Armor of the Pious** — *not* "the Armor of Iomedae" any more. It is old craft that **takes the mark of whoever is inside it**, and in Ch 18 the sunburst became **Torag's hammer and anvil** with no ghost of the old mark underneath. The "something I should know" was **smith-lore, not a hidden past.** From Ch 18 he wears **Torag on shield and chest alike** — the two-gods reading is over. *(Whose suit it was, who made it, and how it reached a demon's treasury are all still open.)* He is modifying it at the Purity Forge; **what he is adding is not established — needs the GM.**
- **⚠⚠ Ch 27: FIENDSPLITTER IS IN DREZEN, LENT TO IRABETH.** Korroc does not have it in the Sanctum. *(Ch 24 record follows.)*
- **⚠ Korroc now carries FIENDSPLITTER (Ch 24)** — an intelligent dwarven battleaxe bearing Torag's mark that talks in many voices **inside its wielder's head**, senses demons at range, and wants their blood. Its other powers are not established. His warhammer remains his weapon of record. Also **a ring** from the Harnaste chest (powers unestablished).
- **Thane** carried Fiendsplitter from Ch 21 until **he threw it to Korroc in Ch 24**; he is no axe-man. He now wears **boots** from the Harnaste chest (longer stride, long jumps — no game names in prose). He carries **his mother's blade, his father's knife, and a punch dagger he made himself** at the Purity Forge. The blade he wipes after every kill **is a dead woman's knife, and has been for some time.** He was **possessed by Eustoyriax in Ch 18** and has told no one he was awake inside it.
- **Caleth** carries **Radiance**, whose second working — laid in at the Purity Forge, Thane cutting the channels, Aravashnial seating it after Caleth's own casting failed three times — **✔ is *spell storing*, established in Ch 20.** *(Table ruling: Radiance is not normally alterable; it took because the work was done on the Purity Forge.)* **⚠ HE FINALLY SPENT ONE IN Ch 22 — INTO JERRIBETH, INVERTED TO COLD, AND IT DID NOTHING AT ALL.** *Cold is not the road.* Do not write him as still holding it. **✔ Radiance also has GREATER DEMON BANE (established Ch 22)** — with a smite it identifies demons on contact. He still carries the Ch 15 wound (*"knowing wasn't enough"*), unspoken by anyone. The Drezen blueprints still ride folded in his spellbook — and **the party's one true resurrection potion now rides against them**, in his innermost coat pocket, over his heart.
- **⚠ Caleth now also carries the PAUPER'S THIGHBONE (Ch 24)** — an artifact; nine gold runes feed his spells and come back at dawn, and **a rune goes dark forever if he deliberately passes up a generous act.** Whether any has gone dark is not established. And **the anti-magic collar** off Aravashnial's neck: *"We'll keep that. For later."*
- **⚠ CALETH'S PRIVATE Ch 20 REALIZATION, TOLD TO NOBODY:** Terendelev's *"be the kind one — even when the others choose the hammer"* was about **him**. In Session 20 he was the one who chose the hammer, and Korroc was the kind one. **Never says it aloud; nobody else may name it.**
- **The *"we should talk later"* conversation FINALLY HAPPENED (Interlude 2) — and settled nothing.** Aravashnial interrogated the recharging mechanism and Caleth answered *"I don't know"* to nearly all of it; a second attempt in one day produces nothing at all. The elf proposed a testing programme and **Caleth fled up a staircase to escape it.**
- **⚠ Nageru found the fane in Ch 21 and was named Son of Irori (literal).** The party heard it; nobody has spoken of it. He received robes of his order. **Open:** what it means for Elara and Kaelen, what work remains, what becomes of the fane. *(Earlier state follows.)* He received two letters in Ch 19 — one from his parents **Elara and Kaelen**, one from **Sister Lyra** charging him to find **a lost fane of Irori** near Drezen. **⚠ HE WAS ABSENT FOR SESSION 20 AND IT WAS NOT THE FANE** — he went back to Drezen to see **Jesker Helton's atonement performed**, because *"a patient is a thing that waits."* **The fane remains entirely untouched; do not credit that trip to it.** Lyra's line ***"There is always another step"*** has escaped into the story: he said it aloud on the night march, **Thane overheard and it landed hard, and Nageru does not know that.**

**NPCs and prisoners:**
- **STAUNTON VHANE IS DEAD** (Ch 16). **NURAH DENDIWHAR IS DEAD (Ch 18)** — she got out of her irons, began a teleport, **Aravashnial reversed it**, she was called on to surrender, chose to fight, and was killed. **She never reached the Queen.** Reported by Irabeth, not witnessed by the party. Thane: *"She made her choice."*
- **Joran Vhane** is **in custody in Drezen, working the Purity Forge under guard.** He **can no longer cast healing magic (Ch 17)** — four live causes, **do not pick one.** Korroc changed tactics after watching his own armor decide what it belonged to: *"I can't hammer a man into a shape."* He handed him a hammer instead. **He is not being redeemed by argument; he is being left alone next to an anvil.**
- **Jesker Helton** — **✔ ATONED (Ch 20) and GONE.** **Sosiel Vaenic** performed the rite over most of a morning with **Nageru witnessing**; Jesker is clean, knows it, and is explicit that it settles nothing (*"a god forgives you in a morning"*). He has left for his home temple to **atone through deeds** and intends to come back, leaving someone to finish cleaning the Drezen shrine. He gave the party a **magic bow, arrows, and the symbols of Erastil.** His parting line — ***"Absolution's a beginning. A man can be forgiven and still owe"*** — was said in front of Thane, **who went still and said nothing.** *(His mother's lost wedding ring is still unfound and unexplained.)*
- **⚠ JERRIBETH HAS NOW BEEN MET (Ch 22), AND SHE IS PROVABLY A DEMON.** Caleth's smite fired and Radiance's demon bane bit; **he said so out loud** and Thane answered *"Of course she is."* She had the prisoners, took Aravashnial off his spellbook notation, left the soldiers for the dragon, fought, and **escaped wounded on a contingency.** ⚠ **The party's conclusion is SUCCUBUS and must stay succubus** *(GM secret, unchanged and off the page: glabrezu)*. **Her blood is on Radiance and a scrying with it still failed.** — Also from Ch 20: **Beverach** (acting leader of the Wintersuns at the Ford) and **Kamilo Dann** (feeding a doubled camp).
- **Queen Galfrey** is not at Drezen; her mandate arrived by letter. Irabeth, Anevia, Aron, Sosiel, Horgus and Klarah are with the company. **⚠⚠ ARAVASHNIAL: the one who "walked home" in Ch 24 was an IMPOSTER and it walked out of Drezen in Ch 30 and was not found. The REAL Aravashnial was rescued from the Ivory Sanctum in Ch 30 and is asleep in the infirmary, starved and collar-marked, and has said one sentence: *"Is that really you this time?"*** **Dagna** is in Drezen working the stone.
- **NEW (Ch 21):** a **tattooed woman** who led the western temple, **escaped by contingency spell** with her winged bull-dragon (fate unknown); an **unnamed ancient monk** of the fane; the **six-legged dragon**. Jerribeth has posted a **1,000-platinum bounty on Arueshalae** (unnamed in the document; the party is sure), and **the party now suspects Jerribeth is a succubus** (suspicion only; the GM secret, that she is a glabrezu, stays off the page).

**New from Session 37, closed to invention:** **how Minagho survived, and where she is** · **who the visitor is, who told her about the scales, and what she wants them for** · **who the follower was** · **the arena fight, and what becomes of the four strangers in each group** · **what Torag makes of any of it** · **what Thane feels about the secret** · **what the poison was.**

**✔ Closed by Session 37:** **the shopping** · **Marr's gear** · **how the arena challenge works.**

**New from Session 36, closed to invention:** **what Nocticula makes of the report and the name** · **who turned the key** · **what Vellexia made of the dreaming succubus, and whether she lets Nageru go** · **why Aravashnial went west knowing** · **why Caleth is a little off** · **whether the tokens reach between planes, or can be blocked** · **what the Council does when they get home.**

**✔ Closed by Session 36:** **what Vellexia asks** (entertainment) · **whether anyone saw who cast the monkeys** (no) · **what the city does about it** (nothing; there is no watch) · **when Thane and Aravashnial learn of the Council's plan** (Thane now; Aravashnial knew).

**New from Session 35, closed to invention:** **the arena fight** · **who sent the collectors** · **whether anyone saw who cast the monkeys, and what the city does about it** · **the two runaway slaves** · **what book Aravashnial bought** · **why Caleth gave their real name** · **who hears it** · **when Thane and Aravashnial learn of the Council's plan.**

**New from Session 34, closed to invention:** **who the succubus in green is** · **what Vellexia will ask** · **why the inn is so dear** · **where the dead paladins went** · **how the Council meant to take Aravashnial, by whose hands, and whether the three were at the Fane** · **what Aravashnial understood of Korroc's delay** · **how Alushinyrra lies to Vazglar** · **why the shrine is ruined** · **what the Abyss does to Caleth's magic** · **where the cross-worlds scroll came from.**

**✔ Closed by Session 34:** **how the party gets home** (they can — the scroll — and chose not to yet) · **how long Caleth's arms take** (healed by scroll) · **whether and when Korroc lays the link** (laid, first thing) · **where Nocticula is** (Alushinyrra).

**New from Session 33, closed to invention:** **what was in the dark of Nageru's passage** · **who sent the nalfeshnee** · **the fate of Ostrane, the Queen and the Material-side paladins** · **where the copper plates went** · **where Arueshalae goes** · **the slide's destination** · **what the crystal dust was for** · **how the party gets home** · **how long Caleth's arms take** · **whether and when Korroc lays the link** (Will: soon, on the page).

**✔ Closed by Session 33:** **who goes through the rift** (the four) · **whether the rift closes** (yes, badly) · **whether Aravashnial stays with the Queen** (no — he is in the Abyss) · **the machines' purpose** (grinding crystal).

**New from Session 32, closed to invention:** **how Yaniel got from the Abyss into the Fane, and who cursed her** · **whether "dozens" of heroes is true** · **what Vang's "aliens" were to Baphomet's cult** · **the mistress** (unnamed) · **how many incubi fled** · **what Radiance's full power does on the page** 

**✔ Closed by Session 32:** **who the woman with Yaniel's face is** (a lamia, dead) · **whether Yaniel is alive** (yes) · ~~**Minagho** (dead)~~ **⚠ reopened in Ch 37.**

**New from Session 31, closed to invention:** **who the woman with Yaniel's face is** · **the mistress of the Midnight Fane** (unnamed) and **how she expected them** · **who goes through the rift and how they come back** · **Nocticula** · **the golem** · **how the doppelganger beat every check** · **what it sold, if anything** · **what the Fane's machines are for.**

**✔ Closed by Session 31:** **what the impostor was** (a doppelganger mercenary) · **where it went** (the lower town; now in the anti-magic cell) · **"the Fane," capital F** (the Midnight Fane) · **what the coded journal says** · **where the crystals come from** (the Midnight Isles; demon-lord blood).

**New from Session 30, closed to invention — and this is now the biggest open question in the campaign:**
**⚠⚠ WHAT THE IMPOSTER WAS** · **how it passed detect evil, detect magic, a greater dispel, a lie-detection working and a paladin's sight, repeatedly, for two months** · **how it had his face, voice, manner, handwriting and knowledge** · **where it has gone, and whether it can be found** · **what it carried out of the command room in its head** · **why it left exactly when it did** · **what Korroc's life link was actually bound to, since it worked** · **how Aravashnial stopped the transfer** · **what is still wrong with him** · **why his eyes opened purple** · **why Desna's name calmed him** · **what was in the chest crystal and where it went** · **the floating brain-creature** (never found, deliberately unnamed) · **what the crab-things are**, and the Dark Tapestry · **Minagho's "serpentine scum" and "insane scientist"** · **"the Fane," capital F** · **what Jerribeth was "in the process of"** · **what the chest crystal said to Thane** · **whether the forge can do anything with the robes** · **whether Korroc lays the link, and when** · **the basilisk** · **what becomes of the Sanctum.**

**✔ Closed by Session 30:** **where the real Aravashnial was** (a cell in the Sanctum, the whole time) · **"what is wrong with his manner"** (it was not him) · **why he could not cast** (it was not him) · **how he "escaped"** (he did not; the story was the copy's) · **the seven-armed rune** (a Circle of the Abyss, in both rooms) · **what is behind the laboratory's back door** (the cell block) · **the remaining rooms and the temple's red curtains** · **what the collar sketchbook was for** (it is the design record, and it worked) · **whether the Sanctum falls** (cleared; the mission counts as complete).

⚠ **Note what Session 30 did NOT close:** **what the lead room's necromancy was for** · **what is in the Blackwing books** · **what becomes of Yaniel's armor** · **whose the trophies were** · **why the Spiral went quiet** · **whose the three-moon book is** · **what the coded Abyssal journal says** · **who escaped the training room in Ch 28 and whom he warned** · **whether the robed casters are Blackfire adepts.** All still open.

**New from Session 29, closed to invention:** **why the Spiral went quiet** · **what is in the Blackwing books** (and whether Caleth's parents are in them) · **what becomes of Yaniel's armor** · **what the lead room's necromancy was for**, and what it would have taken from Caleth · **the remaining rooms** and the temple's red curtains · **the basilisk** · whose the trophies were · everything Session 28 left open except Vang.

**✔ Closed by Session 29:** **where Vang is** (here; destroyed) · **whether the robed casters' master was home** · **what is down the stair** (a landing and the long hall) · **Jerribeth's true nature** (glabrezu; banished) · **Caleth's next tier** (Mythic 5).

**New from Session 28, closed to invention:** **where Vang is** · **whose the three-moon book is and what is in it** · **what the coded journal says** · **what the seven-armed rune does** · **what the collar sketchbook's language is** · **who the trophies belonged to** · **who escaped the training room** and whom he warned · **whether the robed casters are Blackfire adepts** · **what is down the stair** · **whether Aravashnial's recovered spellbook is "my book."**

**✔ Closed by Session 28:** **what is behind the three doors** (south: Vang's study; **west: the bedroom**; **north: the training room** — Will: both off the ivory room) · **Aravashnial's spellbook** (recovered).

**New from Session 27, closed to invention:** **what is behind the three doors**, and the Sanctum beyond the ivory room · **the second veil**, if any · **who watched the camp** (if anyone) · **whose voice was in Caleth's dream**, and whether that man is real · **what the legendary items can do** (no powers in prose) · **Hepzamirah**, beyond what Arueshalae said · **what the Blackfire adepts are** (arcane or divine: unanswered) · **whether Vang has drunk an elixir** · **when the collar went to Aravashnial**.

**✔ Closed by Session 27:** **where the Ivory Sanctum is** (the Green Gate, southwest of Drezen) · **where the retrievers came from** (the Sanctum; party inference, said aloud by Caleth) · **the hag's name** (Jaruunicka) · **what to do with the bell** (Irabeth: bring it to Drezen).

**New from Session 26, closed to invention:** **where the Ivory Sanctum is** (she knows; it is not on the page) · **which book Aravashnial wants back** · **why he pressed Caleth about Nageru**, and what his nerves were · **what sent Arueshalae's dream** (her story points at Desna; nobody has said it) · **the bell's full powers**, how long the hallowing lasts and how many ringings remain · **what Thane took off the hag** (Will treats treasure as a spoiler) · **how Drezen takes a succubus in its halls.**

**✔ Closed by Session 26:** **whether they would find Arueshalae** (found, and home) · **the hag** (dead) · **whether something changed her** (Desna, by her account; the hallowing does not hurt her) · **the horses** (lost).

**New from Session 25, closed to invention:** **why Aravashnial cannot cast** and why the dispel found nothing · **what is wrong in his manner** (no tell, no cause) · **whether he was let go, and where the cage-cave is** · **what sent Arueshalae's dream, what "answered" her, how she knew Nageru's name, whether she has changed** · **the Bell of Mercy** — what it does, why the hunters fear it, the fortress's name (none) · **whether the hag is Staunton's**, and **"take me back" — to what** · **how Joran knew the place** · **how the glabrezu got to the courtyard wall unseen.**

**✔ Closed by Session 25:** **how Aravashnial says he got out** (his account — not whether it is true) · **what Vang did when the week ran out** (attacked, late) · **the staff** (four pieces, left in Drezen).

**New from Session 24, closed to invention:** **how Aravashnial got out**, where he walked from, and what was done to him · **who made or sent the construct spiders** · **who the two humans were** who brought Thorek back, and **where and how Thorek died** · **the other three graves' names** · **whether Sosiel will speak with Thorek** · **the gold light in the specter's chest** · **the ring's and the horn's powers** · **whether any Thighbone rune has gone dark, and where the babau got it** · **whether Vang really is "finding" Caleth through the Spiral** · **what Thane suspects about Caleth and Aravashnial.**

**✔ Closed by Session 24:** **where the fathers went** (Sesker's Gully; both dead) · **whether they got out, and how badly Borin was hurt** (out; badly enough to die of it) · **where Aravashnial is** (home) · **what Vang did when the week ran out** (nothing, yet).

**New from Session 23, closed to invention:** **why Aravashnial never told Caleth** · **whether he came home when Aelariel begged him to** · **what the Riftwardens' records and stories say about the Spiral** · **what the dreams are** · **what is denying the scrying** · **who burned the birth certificate** · **whether the fathers got out, and how badly Borin was hurt** · **what Vang does when the week runs out.** ⚠ **Flagged for Will:** `lore/factions.md` calls the Mordant Spire half-elven, but Aelariel is a Spireborn *elf*.

**⚠ Threads deliberately left open — do NOT close any of these without the table:**
the whisper below Drezen (stopped, unexplained, no retroactive credit) · ~~where the fathers went~~ *(closed Ch 24)* · how Helja died · Joran's lost healing · whose armor Korroc is wearing · the lost fane of Irori and what its founders were waiting for · four loose vials from Ch 19 · Thane's silence about the possession.

**New from Session 20, and equally closed to invention:**
**who Jerribeth really is** (the party must go on believing she is an elf) · **who sent the drake and where it flew** · **what language Marhevok screamed** (not Hallit, not Common, **not Abyssal** — his own clan did not know it either) · **what is in Aravashnial's sealed chest and who sent it** · **what became of Jestak**, now known to have been Grunhuld-Wintersun · **the shape that crossed the moon** on the night road · **Jesker's mother's wedding ring.**

**New from Session 21, and equally closed to invention:**
**what "Son of Irori" means for Elara and Kaelen** · **what work remains and what the fane's monks wait for** · **the tattooed woman's fate** · **Fiendsplitter's powers and history** · **the shared vision of Delamere's coffin melting** · **what the moon shape is** (now seen by all four) · **Aravashnial's chest and safe house, left behind.** *("Whether Aravashnial is alive" and "what the dragon is" were answered in Session 22 — see below.)*

**New from Session 22, and equally closed to invention:**
**where Aravashnial is now** · **who the templar was that took him** (nobody got his face) · **what the green-crystal collar does** — do not connect it to the Nahyndrian crystals · **how Aravashnial knew the Lantern Seer's third vision** · **who the murdered Riftwarden was and what he was to Aravashnial** (GM-confirmed family; the relationship is NOT stated) · **what happened to the Abyssal rift at the Molten Scar** · **where Jerribeth went** · **why her blood on the blade still could not find her** · **where the Ivory Sanctum is.**

**✔ Closed by Session 22:** **the dragon is a Woundworm named Scorizscar, and it is dead** · **Jerribeth sent it** · **all four soldiers survived** · **Jerribeth is confirmed a demon** (succubus to the party) · **Aravashnial is alive** — ⚠ *lore only; the party does not know it* · **the Lantern Seer's third vision is Xanthir Vang, not Staunton Vhane** · **Radiance has greater demon bane** · **Caleth's stored spell is spent.**

**✔ Closed by Session 21:** **the lost fane of Irori is found and restored** · **what its founders were waiting for: Nageru, the Son of Irori** · **Korroc was right about the shape across the moon.**

**✔ Closed by Session 20** *(recorded so nobody re-opens them by accident)*: Radiance's second working is **spell storing** · Jesker Helton's atonement was **performed** · the Wintersun bone spikes are **worn, not grown** — only Marhevok grew them, and only raging.

## Workflow Patterns

### Per-Session Chapter Writing Process

1. **Read** the new session notes in `sessions/`
2. **Decide POV** based on stakes (or use the one the user specified)
3. **Read** the previous chapter for voice continuity
4. **Read** the POV character's file in `characters/`
5. **Skim** relevant lore (factions, items, places mentioned in the session)
6. **Check** `memory/MEMORY.md` for secrets, open questions, and any "previous-Claude fabrication" warnings
7. **⚠⚠ SURFACE THE INTERPRETIVE CALLS — BEFORE WRITING A WORD.** Go back through the session notes and list every place the prose will have to **commit to something the notes do not state**, then put them to the author in one batch. **This step was added after Ch 22, where six preventable errors were caught one at a time in a finished draft.** Ask about: anything identified by appearance rather than name (a colored light, a shape, a sound); **who moved and who stayed** (teleports and "the group went" are chronically ambiguous); what a *repeated* action was aimed at; any number the prose must state; **any proper noun the prose wants and the notes lack — do not invent one**; and anyone's status, plus who in the party believes which. ⚠ **A batch of questions before drafting is cheap and welcome. A batch of corrections after drafting is expensive.** See `memory/chapter-drafting-pitfalls.md`.
8. **Write the chapter yourself**, in one sustained pass, with all of the above in context
9. **⚠ GREP THE DRAFT BEFORE HANDING IT OVER.** Six checks, all cheap:
   - `(two|three|several) years` — see `memory/campaign-elapsed-time.md`
   - British spellings — `\bgrey|colour|armour|honour|defence|centre|travell|recognis|realis`
   - **Name spellings** against the list above
   - **⚠ Character-trait violations.** For every character with real page time, open their file and grep their hard rules. Current cast: `old (man|elf)|elderly` (Aravashnial is **not** old), `Torag` near Thane (his god is **Alseta**), `golden` near Nageru's skin (**bronze**).
   - **⚠ Invented proper nouns.** Grep capitalized place/person names; confirm each against `characters/`, `lore/` or the session notes. Anything unmatched is invented — cut it or ask.
   - **⚠ Finality language about open-thread characters.** `dead|died|corpse|body|grave|mourn|grief` near anyone **missing** rather than confirmed dead — currently **Jerribeth**, and anyone else the story leaves missing. *(Aravashnial came home in Ch 24 and is alive; the Stonevein fathers are confirmed dead as of Ch 24 — write them as dead.)*
10. **Save** the result as `chapters/NN-short-title.md` (chapter number matches session number; **interludes take the previous chapter's number plus `.5`** — see `08.5-` and `18.5-`)
11. **Canon-update pass:** update character files (Established Moments + Current State), lore files, npcs.md as needed
12. **Web-update pass:** update `games/src/app/wrath/page.tsx` Campaign Arc Status section + write `website/updateN.md`
13. ~~**Song:** write `songs/sessionN.md`~~ — **⚠ DEPRECATED (2026-10-23). Do not do this.** The table is done with Suno. Do not write one, offer one, or flag a missing one; write one only if the author explicitly asks. See `memory/songs-deprecated.md`.
14. ~~**Image prompt:** write `images/sessionN.md`~~ — **⚠ DEPRECATED (2026-09-06). Do not do this.** Image prompts are no longer kept in the repo. Do not write one as part of a session pass and do not offer it at the end of one; write one only if the author explicitly asks. See `memory/image-prompts-deprecated.md`.

**The user often wants steps 10-14 spread across multiple turns, not done all at once.** Check before bundling.

**Never skip step 11 (the canon pass) to get to the next chapter.** The canon files are the only durable record of what the prose established; a chapter written against stale character files loses the previous session's gains. (Sessions 14–15 were written and the canon pass was lost in a disk failure — it had to be reconstructed from the chapter prose.)

### Canon-Correction Process

When the user identifies that something in canon is wrong (a previous Claude invented a fact, a player corrected a detail, the GM updated lore):

1. **Confirm the correction with the user** before scrubbing canon
2. **Find all places the wrong fact lives** — grep across `characters/`, `lore/`, `chapters/`, `memory/`
3. **Fix character/lore files aggressively** — those are private notes; clean cuts are fine
4. **Fix chapter prose LIGHTLY** — chapters are published; the user prefers minimum-touch edits
5. **Add a memory file** so future Claude doesn't repeat the error
6. **Flag the correction** in any lore-entry notes (`> NOTE (file pass, date): ...`)

Past canon corrections worth knowing:
- Caleth wears traveling clothes + crusader tabard, NOT scholarly wizard robes
- Caleth does not display Shelyn's sigil (private faith)
- Nageru has bronze skin, NOT golden (golden aura is separate, subtle)
- Aravashnial is a Riftwarden (Ch 4 reveal — secret from rest of party)
- Klarah's name — was briefly typo'd as Klareth in earlier drafts
- **Joran Vhane**, not Jordan/Joron (2026-08-11); **Chorussina**, not Chorussian (2026-08-16)
- **The Stonevein fathers did not die** (Ch 19) — eighteen chapters of "fallen, bodies never recovered" turned out to be a cover story the enemy built on purpose
- **Helja is dead / Dagna is alive** (Ch 19) — the character files had both wrong, in opposite directions
- **Korroc's armor is the Armor of the Pious**, not "the Armor of Iomedae" (Ch 18) — it wears Torag's mark now
- **American English** enforced from Ch 19 onward (2026-08-30); earlier files deliberately left alone
- **About a year has passed, not two** (2026-09-13). Nine "two years" references to the party's elapsed time were fixed across Chs 13, 18.5, 19, 20 and 21, `caleth.md`, `thane.md` and a memory file. See `memory/campaign-elapsed-time.md`.

## The Jobs (all done by the one agent)

These are phases of work, **not** sub-agents to delegate to. Same agent, same context, one after another.

- **Chapter.** Session notes + POV decision + style guide + previous chapter for voice + relevant canon → the full chapter in one sustained pass. **Do not split a chapter across passes or agents — voice fractures.**
- ~~**Song.**~~ **⚠ DEPRECATED — not part of the pipeline any more (2026-10-23).** Songs ran through Session 23. **Do not write one unless asked**; if asked, the Suno rules in `style-guide.md` still apply (the style box is capped at ~1,000 characters; no artist names; single register). See `memory/songs-deprecated.md`.
- ~~**Image prompt.**~~ **⚠ DEPRECATED — not part of the pipeline any more (2026-09-06).** `images/` stopped at session 6 and the practice was formally dropped after session 20. **Do not write one unless asked.** If asked, the old format in `images/session3.md` and `images/session4.md` still applies. The four existing files stay where they are as a record. See `memory/image-prompts-deprecated.md`.
- **Web update.** Update the `wrath/page.tsx` Campaign Arc Status section + write `website/updateN.md`. Follow `memory/webpage-session-section.md`.
- **Canon pass.** Update affected character files, lore files, and `npcs.md`. Targeted edits; no creative prose.
- **Continuity check.** Verify the finished chapter against the canon files; flag contradictions to the user.

## What NOT to Do

- **Do NOT hand creative work to a sub-agent.** One agent — you — does the reading, the deciding, and the writing. See *Model Architecture Rule*.
- **Do NOT invent canon.** If a session note is unclear, ASK the user; do not fill gaps with plausible invention. ⚠ **The hard part is noticing a note IS unclear** — in Ch 22 three notes read as facts while drafting and only became questions when the author pushed back. **Run step 7 before writing.** See `memory/chapter-drafting-pitfalls.md`.
- **⚠ Do NOT invent proper nouns.** No place names, titles, ranks or surnames that are not in `characters/`, `lore/` or the session notes. A *vague* detail is safe; a *specific and wrong* one gets quoted back as canon later. Write around it or ask. *(Ch 22 invented "Ramson's Ford" for one clause.)*
- **⚠ Do NOT write finality the POV character has no grounds for.** Narration must not bury someone the story has not buried. *(As of Ch 24 Aravashnial is home and alive, and the Stonevein fathers are dead and buried — the rule now guards Jerribeth and whoever goes missing next.)* *(Ch 22 wrote "a dead man's office" about a man the chapter was actively trying to rescue.)*
- **⚠ Do NOT call Aravashnial old.** He is an elf, long-lived but **not elderly**, and would be insulted. `characters/npcs.md` has said so in bold for months and the Ch 22 draft did it fourteen times anyway. **Reading a canon file is not the same as checking the draft against it.**
- **Do NOT let in-scene durations go unchecked.** Sanity-test any stated time against what the table actually did. *(Ch 22 gave the party eleven minutes to cast buffs; it is a round or two.)*
- **Do NOT reveal secrets through narration.** The POV character can only narrate what they know.
- **Do NOT update the live web page's Campaign Arc Status section by appending.** Always REPLACE the content; the section is a current-state window, not an archive.
- **Do NOT skip writing the matching `website/updateN.md`** when the page is updated.
- **Do NOT batch chapter writing + canon updates without checking with the user** — they often want these in separate turns.
- **Do NOT write British spellings.** This project is **American English** — `gray`, never `grey`, plus *color / armor / honor / recognize / defense / traveling*. It applies to chapters, canon files, songs, image prompts and website changelogs alike. **Ch 19 onward is clean; Chapters 1–18.5 and older canon files were deliberately left alone (~90 instances) — do not sweep them without asking.** See `style-guide.md`.
- **Do NOT write "two years" (or longer) for the party's time together.** About **one year** has passed since Armasse as of Ch 21, and the entire Fifth Crusade lasts roughly two years. Say "a year," "almost a year," or leave it unquantified. Pre-campaign backstory and outside timelines (e.g. when Maranse Delaskru vanished) are exempt. Grep any new chapter for `(two|three|several) years` before handing it over. See `memory/campaign-elapsed-time.md`.
- **Do NOT trust character names from your own memory alone.** Especially Klarah, Aravashnial, Khar-Zadûn. Always verify against the character file before writing.
- **Do NOT delete or rewrite chapter prose without the user's explicit approval.** Chapters are published; treat them as canon.
- **Do NOT use Korroc, Thane, or Nageru's POV to narrate Caleth's Riftwarden origin or the Caleth–Aravashnial connection.** Aravashnial being *a Riftwarden* is party-public as of Ch 11 — but his elder rank, the order's link to Caleth's parents, and the fact that Caleth knew since Ch 4 remain private to Caleth (and Aravashnial).
