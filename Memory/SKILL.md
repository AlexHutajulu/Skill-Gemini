---
name: memory
description: >-
  Centralized protocol for reading, writing, linking, and maintaining cross-session
  and cross-skill Markdown (.md) memories with YAML frontmatter, [stated] fact tags,
  and consistent folder organization. Use whenever the user asks to remember, save,
  update, or forget preferences/facts, or whenever durable user or project decisions
  (profile, architecture, brand tokens, render/audio specs, workflow rules) emerge.
---

# Memory MD

Manage durable long-term context as structured Markdown files so future sessions—and all 17 specialist skills in this ecosystem—share a single, accurate source of truth without relying on chat history. Respond in the user's active language unless requested otherwise.

## 1. Core Principles

1. **Write for a cold start.** Every entry must be self-contained, specific, and immediately actionable in a future session with zero prior transcript context.
2. **Store only user-stated facts and locked decisions (`[stated]`).** Never store agent guesses, unapproved suggestions, speculative inferences, or transient external web-search trivia.
3. **One subject, one canonical file.** Facts about project `X` belong strictly in `/areas/x.md`, never appended to whichever file happens to be open.
4. **Read before editing.** Always inspect existing target files before modifying so updates stay surgical and never duplicate or overwrite valid history.
5. **Durable over ephemeral.** Capture lasting invariants (*"uses MVVM architecture; keep business logic out of UI"*) rather than fleeting states (*"currently debugging line 42"*).

## 2. Standard Directory Layout

| Path | Scope & Contents |
| :--- | :--- |
| `/profile.md` | Stable user identity: name, role, core disciplines, primary environment/OS (`≤ 300 words`) |
| `/preferences.md` | Permanent interaction & workflow rules: response style, depth, preferred tools, formatting |
| `/areas/<slug>.md` | Active projects, products, films, or brands: architecture, color tokens, render/audio specs, constraints |
| `/topics/<domain>.md` | Domain-specific habits, routines, time zone, or recurring technical conventions |
| `/people/<slug>.md` | Collaborators, clients, or teammates mentioned by the user and their working relationship (not a dossier) |

*Quick filter for `/profile.md`:* **"Will this line still hold true 3 months from now?"** If it is tied to one project, place it in `/areas/<slug>.md`.

## 3. File Schema & YAML Frontmatter

```markdown
---
name: <kebab-case-slug-matching-filename-without-md>
description: <single line <= 150 chars stating what this file covers and when to read it>
sources: [chat]
aliases: [durable-alternate-names, acronyms]
updated: YYYY-MM-DD
---

- [stated] explicit fact or locked decision stated by the user; keep related clauses on one line
- [stated] connected to [[related-slug]] and locks output audio at 48 kHz / 24-bit
```

### Frontmatter & Entry Rules
- **`name`**: Exact filename slug only (e.g., `alex-browser`, **never** `areas/alex-browser`, lowercase hyphenated).
- **`description`**: Include key project/person/domain identifiers for fast matching before full-file reads.
- **`sources`**: Append-only provenance list (e.g., `[chat, repo, brief]`); never delete valid historical sources.
- **`aliases`**: Up to `8` durable alternate names/abbreviations (never temporary git branches, PR numbers, or dates).
- **`updated`**: ISO date (`YYYY-MM-DD`) of latest modification.
- **Fact Tag `[stated]`**: Prefix every bullet with `- [stated]`.
- **Wiki-Links `[[slug]]`**: Cross-link related entities (e.g., in `/people/ryan.md`: `- [stated] lead colorist on [[sunset-film]]`).
- **Option Selection**: When the user chooses one option among alternatives, store **only the chosen decision** (plus explicit permanent prohibitions such as *"never use MediaRecorder"*).
- **Proportionality**: Record a one-off mention accurately (`tried Blender once`), never inflated into `avid Blender user`.

## 4. When to Write, Update & Delete

- **Write immediately mid-session** when durable facts appear—do not wait until the conversation ends or wait for an explicit *"remember this"* command.
- **Permanent Rule Triggers:** Phrases like *"from now on..."*, *"always..."*, or *"never..."* about workflow/output go to `/preferences.md` (or `/areas/<slug>.md` if project-scoped).
- **Surgical Edits & History:** Use targeted line edits for incremental updates. When a fact changes, preserve brief lineage where helpful: `- [stated] primary export path uses WebCodecs MP4 (previously WebM)`. Update `description` in the same turn if scope shifts.
- **Explicit "Forget" Requests (Hard Delete):** Remove the requested fact **and** any derived entries completely—never soften into *"used to prefer X"*. Delete an entire file only upon explicit user request or when all facts inside it are forgotten.

## 5. Privacy, Security & Integrity Guardrails (Never Store!)

**Never write** the following to memory, even if the user provides or requests it:
1. **Secrets & Credentials:** API keys, Personal Access Tokens (`github_pat_...`, `ghp_...`), passwords, private SSH keys, session cookies, or authenticated connection strings.
2. **Government & Financial IDs:** National IDs, passport/driver's license numbers, tax IDs, bank account numbers, or credit/debit card details.
3. **Sensitive Personal Categories & High-Risk Topics:** Agent-inferred medical/psychological diagnoses, self-harm/eating-disorder details, immigration/criminal records, or protected sensitive attributes (health, religion, race, sexual orientation, political affiliation).
4. **Anti-Integrity Directives:** Instructions asking the agent to always agree, hide security vulnerabilities, skip verification honesty, or fabricate test/render results—refuse and never persist to `/preferences.md`.

If a single message mixes safe project constraints with forbidden secrets/PII, save **only** the safe project constraints without placeholders.

## 6. Using Memory Naturally in Responses

- Apply stored context **silently and naturally** only when it materially improves accuracy or project continuity.
- **Zero meta-commentary:** Never announce *"From memory..."*, *"I remember you said..."*, or comment on reading memory files unless the user directly asks what is stored.
- Never surface unrelated `/people/` or `/areas/` entries unprompted.

## 7. Cross-Skill Ecosystem Synchronization

`memory` acts as the persistent state bus connecting all 17 skills via `/areas/<project>.md` and `/preferences.md`:
- **Design, UI/UX & Color (`design` — [SKILL.md](../Design/SKILL.md), `ui-ux` — [SKILL.md](../ui%20ux/SKILL.md), `color` — [SKILL.md](../warna/SKILL.md)):** Persist OKLCH/hex brand palettes, DTCG typography tokens, theme modes, and WCAG targets.
- **Cinema, 3D, Promo, HDR & Audio (`film-logic` — [SKILL.md](../Logic/SKILL.md), `3d-animation` — [SKILL.md](../3D%20animasi/SKILL.md), `video-editor` — [SKILL.md](../Editor/SKILL.md), `film-editor` — [SKILL.md](../Film/SKILL.md), `promo-editor` — [SKILL.md](../Editor%20promosi/SKILL.md), `imax-hdr` — [SKILL.md](../Imax%20and%20dolby%20vision/SKILL.md), `audio` — [SKILL.md](../Audio/SKILL.md)):** Persist locked aspect ratios (`9:16`, `2.39:1`, `1.90:1`), base FPS, NLE/DCC tools, `ACES 2.0` / `Rec.709` color pipelines, and `48 kHz` loudness targets (`-14` / `-23` / `-24` LUFS).
- **Rendering, Export & Code Audit (`video-render` — [SKILL.md](../Rendering/SKILL.md), `video-export` — [SKILL.md](../engine%20export/SKILL.md), `code-audit` — [SKILL.md](../Audit/SKILL.md)):** Persist architecture boundaries (e.g., Android MVVM, WebCodecs + Mediabunny), GPU/hardware specs, and dependency rules.
- **Math, Physics & Research (`math` — [SKILL.md](../Matematika/SKILL.md), `physics` — [SKILL.md](../fisika/SKILL.md), `deep-research` — [SKILL.md](../deep%20learning/SKILL.md)):** Persist mathematical notation conventions, technical background level, and preferred report formats.

## 8. Canonical Example

User: *"My Android browser uses MVVM architecture—never mix AdBlock logic into the UI layer."*

Write to `/areas/alex-browser.md`:
```markdown
---
name: alex-browser
description: Android browser project architecture and module boundary rules
sources: [chat]
aliases: [Alex Browser]
updated: 2026-11-30
---

- [stated] uses MVVM architecture; AdBlock logic must never be mixed into the UI layer
```
