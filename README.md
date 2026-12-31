# Standard of Taste

**The product shows people their taste in natural language, in words they can change, refuse and use, and the path ends with a song of their own.**

## What I am building now

A recommendation system knows a listener by position: which songs and which other listeners sit near them. That is enough to pick the next song, and it gives the person nothing to read, argue with or use. Standard of Taste puts their taste into words instead. It starts from one song a person can't stop playing, tells them how it came to be, offers reasons why they keep playing it, and uses the reason they pick to choose what they hear next. The stories learn from the most-liked comments under songs, which are about a life the song set off, and five roles work behind one narrator: a journalist, a data scientist, a musician, a record collector and a person with taste. After three songs, the app says in one sentence what those songs share. At the end, those words become a song of their own: a lyric and a sound description to take to a music tool.

It works in English and in Chinese. A version for RedNote, a Chinese social app, has passed that platform's review, the [website](https://the-key.playedtoomuch.workers.dev) is open with one free try of its AI but not announced yet, and no stranger's answer has come in yet. The app is called The Key, and its code is not in this repository. The write-up, in English and Chinese:

- Case study: [English](docs/case-study/case-study.md) · [中文](docs/case-study/case-study.zh.md)
- PRD: [English](docs/case-study/prd.md) · [中文](docs/case-study/prd.zh.md)
- Agile plan: [English](docs/case-study/agile-plan.md) · [中文](docs/case-study/agile-plan.zh.md)
- Research: [English](docs/case-study/research.md) · [中文](docs/case-study/research.zh.md)

---

## The first version, kept as it was

Everything from here down describes the first version of this project, a site of hearing tests. After three rounds of fixes that never brought its insights into the product, I rebuilt it from the research up. The first version also rested on the claim that almost nobody can describe their own taste. That was too broad, because people can talk about their taste, and the current product doesn't rest on it.

**A reading of a listener's recent taste, in lines they can check against the plays, argue with, and carry into a prompt** — and hearing tests that measure which of that prompt's words they can actually hear.

The insight, quoted from the blueprint of record, [`docs/blueprint.md`](docs/blueprint.md) (BP-INSIGHT): **Your recent taste carries cues about what you have been feeling, and because almost nobody can describe their own taste, putting its pattern into words gives you language for how those feelings show up in what you reach for.**

The gap it fills (BP-UNMET): **Existing tools label your listening, turn your words into playlists, or turn a playlist into a song without showing you why; none gives you a readable account of your recent taste that you can check, argue with, and carry into a prompt.**

**→ [Try the reading](https://vibe-check-app-sepia.vercel.app/reading)** · [The hearing tests](https://vibe-check-app-sepia.vercel.app/) (on the front door) · [The company view](https://vibe-check-app-sepia.vercel.app/company) (illustrative: why a streaming service would build it, and the test that would decide it) · [Why this exists](https://vibe-check-app-sepia.vercel.app/learn/why) · [The library](https://vibe-check-app-sepia.vercel.app/learn) · [The Lab](https://vibe-check-app-sepia.vercel.app/lab) · [Method](https://vibe-check-app-sepia.vercel.app/method) (how it was decided, including what was killed)

---

## Start here

Pick the one that matches the time you have. Each is a complete answer on its own.

| You have | Do this | What you learn |
|---|---|---|
| **60 seconds** | Read *What it refuses to do*, below | The one design constraint everything else follows from: the instrument has never been fielded, so it publishes no percentile, no norm and no comparison between people — and every synthetic figure is badged as synthetic |
| **2 minutes** | [Try the reading](https://vibe-check-app-sepia.vercel.app/reading) | The product: pick one of three illustrative listeners, read a month of their plays back as lines — each with the plays behind it and two offered readings — reject what doesn't fit, and watch the prompt at the end change. Three taps from the front door to a (labelled, mock) creation screen |
| **8 minutes** | [Take the Prestige Test](https://vibe-check-app-sepia.vercel.app/bias) | The first hearing test: rate sixteen clips blind, rate them again with artist names attached — two of them false — and get the gap between your own two judgments. No account, nothing stored off your device |
| **5 minutes, reading** | [The Lab](https://vibe-check-app-sepia.vercel.app/lab) → [what the instruments cannot do](https://vibe-check-app-sepia.vercel.app/lab/instrument-limits) → [hypotheses this project disproved](https://vibe-check-app-sepia.vercel.app/lab/falsified) | The evidence layer. Thirty-four entries of things this project believed and then measured its way out of, each citing the file that killed it |
| **10 minutes, hiring** | [Method](https://vibe-check-app-sepia.vercel.app/method) | What was refused and what each refusal cost — a paid business model withdrawn, a ranked verdict killed by its own measurement at 30.5%, a human quality gate deleted and replaced with code |
| **Reading the code** | [`ARCHITECTURE.md`](ARCHITECTURE.md), then [`src/engine/`](src/engine) | Deterministic scoring in pure TypeScript. Zero model calls anywhere in the measurement path |

**The shortest honest summary.** The reading runs on three illustrative listeners whose plays are generated and labelled as such — nobody's real listening history is read anywhere. Four hearing tests are live and work end to end. The analytics behind them are validated against simulated responses and labelled as such, because **no human has yet been fielded on it** — so nothing here is a percentile, and the project says so on every surface rather than in a footnote.

---

In 1757 David Hume argued that taste is not arbitrary, and named five things a real judge needs: freedom from prejudice, delicacy, good sense, comparison, and practice. He never got to measure any of it.

That's the hearing section. Each criterion becomes a **performance task where you can be objectively wrong**, not a questionnaire. The hearing tests predict no personality, no mood, no psychological state. It measures whether a famous name moves your ratings, whether your ears can find damage nobody pointed at, and how small that damage can get before you lose it.

**Who it's for.** People making music with AI tools — especially for game, video and film audio. The recurring problem is not that a generation sounds bad; it is that it sounds *wrong* in a way you cannot name, so you regenerate blind and hope. The kinds of damage these instruments measure are the ones that actually show up in generated audio: pitch drift (sour, seasick, nothing you can point at is off-key), timing smear (rubbery, the groove will not lock) and compression damage (cheap, underwater, brittle). Each has a name, a unit and a machine that measures it — [what each one is called and what it sounds like](https://vibe-check-app-sepia.vercel.app/learn/flaws).

**And the status of that claim, because it is the weakest one here.** The instruments were built against Hume's criteria and against what a clip pipeline can dose with a right answer behind it. The audience above was identified afterwards, as a positioning decision with no engine change — each flaw family maps onto a real failure mode of generated audio, and that mapping is an argument rather than a finding. **One person who makes music with an AI tool has now been asked, and said the premise does not hold for them** — that using Suno, sound quality is not something they worry about. That is a single respondent and it is the project's own owner, so it is weak evidence; it is also the only evidence that exists, and it points against the claim rather than for it. The two user findings this project does rest on came from listener interviews for a Columbia Business School engagement, and they are about listeners: that past listening predicts less than present and forming taste, and that almost nobody can describe their own taste in words. The second of those is the one this product serves least — it turns *damage* into language, not *preference* — and that gap is the open question, stated here rather than in a footnote.

## The instruments

| Hume's criterion | Instrument | Status |
|---|---|---|
| Freedom from prejudice | **The Prestige Test** — rate sixteen short music clips blind, then rate the same clips again: fourteen carry artist names, and two clips carry no label in either pass, as drift controls. Two of the fourteen labels are deliberately false. Your number is the gap. | **live** |
| Delicacy | **The Delicacy Trials** — eighteen pairs of clips, one of each quietly damaged (pitch drift, timing smear, or compression damage) at calibrated intensities. Find the original, then name the flaw: three practice trials with the answer shown, then fifteen scored pairs. | **live** |
| Delicacy, measured | **The Threshold Test** — an adaptive staircase that hunts the smallest damage of one family you can still reliably hear, and reports it in physical units: cents of detune, milliseconds of drift, kbps. Not a score. | **live** |
| Good sense | **Confidence calibration** — every answer carries a claimed confidence; scored by Brier score and over/under-confidence gap. | computed |
| Comparison | **Degrees used** — how many of the eleven points on the rating scale you landed on, and how many pairs you ordered one way blind and the other way round with the names attached. Computed from the Prestige Test's own ratings; no new clip, no new tap. | **live** |
| Comparison, heard | **The Ranking Test** — six works from a published critic's ranked twenty-one, forty seconds each, rated blind. It reports how far apart your ratings fell on the pairs he separated beside the same figure on the pairs he bracketed together. Agreement is never scored and cannot be computed: only the distance between his positions was ever imported, never their order. | **live** |
| Practice | **The retest arc** — a second sitting on the same device is compared against the first, against a noise floor measured beforehand, so a change smaller than the instrument's own wobble is reported as no change. | **live** |

Every live instrument runs on **public-domain and Creative Commons audio**, damaged by our own DSP. No licensed music, no copyrighted audio, no album art.

## What it tells you

A threshold in cents is not an answer to *"why does my render sound wrong"*. So every result ends in **plain-language sentences, generated from deterministic templates** — never from a model — built on a **within-person contrast**: your sharpest flaw family against your dullest. That contrast is ground truth from known stimulus parameters, so it needs no cohort and no norms. It is the one comparative thing that can honestly be said at n = 0.

Verbatim from a Delicacy result:

> Naming is the half that transfers.

And from the Prestige Test:

> In your own work the label is rarely a composer's name. It is which model made it, how long you spent on the prompt, and whether this is the take you already told someone was the good one.

It also refuses. Where a session cannot support a per-family split, it says so and shows the arithmetic instead of inventing a breakdown — a sentence about noise is worse than no sentence.

**The expert view.** Every result carries a verdict-free panel underneath it: the session's own numbers and every trial, pair or rung inside it, with no interpretation attached. It is read from the browser that recorded the sitting, so a shared link shows nobody else this.

> Every number behind the result, and the answer key. No verdict, no interpretation — and it is read from this browser, so a link you share carries none of it.

## The part that matters: it refuses to make things up

This is the design constraint the whole codebase is organised around, and the reason a lot of it looks the way it does.

- **The instrument has never been fielded. n = 0.** Nothing here is a percentile, a norm, or a comparison to other people, because there are no other people yet. Where a metric has no defensible target, [the metric dictionary](https://vibe-check-app-sepia.vercel.app/lab) prints *"no defensible target yet"* instead of inventing one.
- **Everything synthetic is badged `SIMULATED`** — in the app, on every chart, in the docs. Responses generated from a known model to validate the estimators are never displayed as if they came from people who don't exist.
- **The estimators were validated by parameter recovery before fielding**, which is the honest order: generate responses from *known* item and ability parameters, estimate as though they were unknown, and measure the error. [See it run](https://vibe-check-app-sepia.vercel.app/lab/recovery).
- **Item difficulty is explicitly uncalibrated** and said so on every surface that touches it. Difficulty is a property of response data, and there is no response data.
- **Zero LLM calls anywhere on the site** (owner ruling BA-10). Every displayed number is arithmetic over your raw taps, in pure TypeScript, and every sentence is a template; `src/app/no-model-text.test.ts` fails the build if a page or API route reaches a model client.

Findings get published even when they're unflattering. The delicacy pool's reliability under simulation is **α ≈ 0.49 against a 0.70 conventional floor** — Spearman-Brown puts that floor near 44 trials, roughly two and a half times the current length. That sits in the public metric dictionary, next to the metric it undermines, and the figure is pinned by a test against the live pool so it cannot quietly go stale.

## How it's built

**Deterministic scoring.** `src/engine/` computes every number — sway, control drift, accuracy, Brier score — as pure functions over raw ratings. Share URLs carry the *raw answers*, never the conclusion, and the result page and OG card **recompute on every request**. A forged URL can only ever show what the engine would actually conclude.

**Two-layer item validation, no human ear gate.**
- **Layer A** (`scripts/clip-pipeline/`) — objective acoustic measurement. Every damaged clip is measured by log-spectral distance and temporal drift against a per-source *transparency anchor* (a 320 kbps round-trip: measurable, inaudible). A manipulation has to exceed that anchor by a set margin to be a fair trial. Also gates loudness delta, clipping, dead air, and quiet fraction.
- **Layer B** (`src/analytics/`) — classical test theory (difficulty, corrected point-biserial discrimination, α/KR-20, split-half) and 2PL IRT with a fixed guessing floor, feeding automatic item flags: too easy → stronger rung, too hard → weaker, non-discriminating → retire.

Both layers replaced human judgment calls that one person had to make by ear and could not make reliably. Item parameters are the standard of evidence in psychometrics; an opinion is not.

**A calibrated damage ladder.** `scripts/clip-pipeline/rungs.mjs` is the single source of truth for what "rung N" means per degradation family, with the parameter units written down. It exists because that table once lived in two places, they silently disagreed, and two of three families rendered a full rung stronger than their labels — a bug no downstream check could catch, because every check compares audio to what was *rendered*, and the rung label is exactly what no measurement sees.

## Reading the code

| Start here | What's in it |
|---|---|
| [`ARCHITECTURE.md`](ARCHITECTURE.md) | Design principles, in more depth than this file |
| [`src/engine/`](src/engine) | The scoring engines — `bias.ts`, `delicacy.ts`, `calibration.ts` |
| [`src/analytics/`](src/analytics) | Simulation → CTT estimators → 2PL IRT → parameter recovery |
| [`scripts/clip-pipeline/`](scripts/clip-pipeline) | Audio toolchain: source, snapshot licences, render, measure, validate |
| [`src/app/lab/`](src/app/lab) | The Lab — metric dictionary, instrument health, recovery plots |
| [`docs/artifact-pivot-2026-08-07.md`](docs/artifact-pivot-2026-08-07.md) | Why the human quality gates were deleted and replaced with code |

The comments are unusually long on purpose. Where a decision looks strange, the file explains what went wrong to make it that way.

## Running it

```bash
npm install
npm run dev
```

```bash
npm test                                        # the whole suite; the pre-push hook runs it too
node scripts/clip-pipeline/index.mjs validate    # Layer A over every shipped pair
```

`npm install` also points git at `.githooks/`, so the suite runs before any push.

Audio rendering needs `ffmpeg` (vendored via `ffmpeg-static`). Nothing requires an API key: no page or route calls a language model, and `src/app/no-model-text.test.ts` fails the build if one does.

`packages/record-mcp/` is a read-only MCP server over the project record (the blueprint, the rulings, the falsified registry, the last suite count). Claude Code finds it in `.mcp.json`; [its README](packages/record-mcp/README.md) has the one entry to add for the Claude desktop app.

## State of play

Deployed, and **never fielded**. Every live instrument works end to end; the analytics pipeline is validated against simulated data and waiting for real responses, which will flow through the identical code with only the data-source badge changing.

The deliverable is the Threshold Test's output, and it has shipped: a per-flaw **sensitivity threshold in physical units** — cents of detune, % tempo deviation, kbps — found by an adaptive staircase over a calibrated damage ladder. A score out of fifteen tells you very little; *"you reliably hear pitch drift at 40 cents and miss it at 25"* tells you where your ear actually stops.

## Licensing

Code is this repository's own. All audio is public domain or Creative Commons. Prestige Test sources carry archived licence snapshots under [`src/content/bias/licenses/`](src/content/bias/licenses); delicacy sources carry per-item attribution and licence in [`src/content/delicacy/items.ts`](src/content/delicacy/items.ts). Both are enforced by the test suite rather than by promises. Clips are excerpted, loudness-normalised, and deliberately degraded on one side; attribution is shown in-app at the point of use.
