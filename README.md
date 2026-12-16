<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/present-together-header-dark.svg">
  <img src="docs/assets/present-together-header-light.svg" width="100%" alt="present-together: a ready coached communication module for interactive talks, lectures and seminars, from scaled-thinking. Three-colour geometric emblem: a cobalt board holds a rising teal knotted curve, with five carmine audience pins along the base separated from the frame. Legend: person icon for You decide, checkbox for Your agent, knotted thread for Route and what you keep.">
</picture>

**Give better talks: an AI coaches you and builds the interactive parts.**

Linux & macOS tested, Windows trial · RAM: `◌ unchecked` · Browser chat or AI assistant · Apache-2.0 & CC BY 4.0

[Start](#start-in-two-minutes) · [Example](#what-a-result-looks-like) · [How it works](#how-it-works) · [Limits](#honest-limits-and-unchecked-items) · [For teams and developers](#for-teams-and-developers)

---

<a id="start-here"></a>

## Start in two minutes

**present-together** is for teachers and students preparing a talk or lecture. You decide your message and activity; your agent (an AI that opens files and runs programs) coaches you, then builds and tests it. You keep a clearer talk and a method card: your note of the methods used. Copy this into your **AI chat or AI assistant** and fill in the last line:

```text
Mode: coached

Use https://github.com/fabian-juenemann/present-together as your guide and follow its SKILL.md.
Coach me so I get better at explaining my topic. Handle all the technical work yourself.
Explain each suggestion briefly and let me decide. Reply in my language.

My talk (fill in what you know): topic, audience, length, what they should take away.
```

If your AI cannot open the link but can read files, download these files as a ZIP (**Code > Download ZIP**) and give it the unpacked folder.

**Set your own pace at any time.** Coached is the default; to change it for the session, type `Shorter`, `Explain more` or `Just do it` in your chat:
- **Coached** *(default, nothing to type)*: asks for your view first at four key moments, names each method, explains why it works and adapts how deeply it explains to what you already know.
- **`Shorter`**: less explanation.
- **`Explain more`**: more depth on each method: why it works, how to use it and when it does not fit.
- **`Just do it`**: skips the lesson when you are short on time and gives a one-sentence reason instead; your agent still asks before it reads your teaching files, spends money, publishes, deletes or stops anything (files, data or the hosting that keeps your activity online) or sends your material to a service it has not been used with before.

**Before you start:**

- **What you need:** Coaching works in almost any AI chat. Building and testing a live activity needs an AI assistant that can open files and run programs; it handles every technical step for you. The guide runs only while your agent uses it.
- **Cost:** The module is free and runs on the AI you already have. Your AI provider may charge for its own plan, and building a live activity can need a paid AI assistant if yours cannot open files and run programs. Hosting a live activity online is optional and can cost money until it is stopped ([cost and stop control](#how-you-stay-in-charge)).
- **Your data:** What you share goes only to the AI and services you choose. scaled-thinking has no server, so it never sees it. Your agent works in a separate project folder and keeps your original files unchanged. Your method card is a plain text file in your project folder. An optional private self-rating of your skills (the competence profile) is a plain text file in your home folder, kept apart from your project files, and never goes into your talk, slides or shared files; in a chat that cannot save files, your agent gives you the text to save yourself. If you host a live activity that stores audience votes, those answers are stored on the host you chose by default; in the included example, the moderator can also export votes and keep database backups separately.

> [!IMPORTANT]
> **Before you share files:** Use present-together only for talks that are not graded or submitted, with your own material or permitted third-party material, excluding institution-provided teaching material even with permission, and following your course and tool rules. Your agent checks this before reading any file; that check is not institutional approval. [Academic use](docs/ACADEMIC-USE.md)

---

## What a result looks like

**Illustrative walkthrough (simulated room votes):** Take Lea, a student preparing a 15-minute talk on compound interest for a student finance club (ungraded, her own formula-heavy slides). Her agent asks for her core message first, then proposes **predict, then reveal**: open with a question the room will confidently underestimate, lock everyone's phone guess before revealing the curve, and explain the gap.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/present-together-proof-dark.svg">
  <img src="docs/assets/present-together-proof-light.svg" width="100%" alt="Illustrative walkthrough from present-together showing Lea's opening question: what will 1,000 euros be worth after 30 years at 5% a year? Left panel (1. You decide: lock room guesses, person icon): 28 simulated room votes cluster in the 2,000 to 3,000 euro range (Under 2,000: 18%; 2,000 to 3,000 middle: 57%; 3,000 to 4,000: 18%; Over 4,000: 7%), with an illustrative assumed median of 2,600 euros. Right panel (2. Live reveal: compound curve, knotted thread): the curve reveals 4,322 euros reinvested versus 2,500 euros paid out, a 1,722 euro gap above the illustrative 2,600 euro guess. Footer: method kept: the room commits first, then sees the +1,722 euro gap. Simulated example; offline fallback.">
</picture>

| Walkthrough step | Figures (simulated 28-vote example) | What happens in the room |
|---|---|---|
| **1. Room predicts, you lock** | Majority range: **€2,000–€3,000** (57%; illustrative median assumed at **€2,600**) | Everyone commits on their phone before seeing any numbers. |
| **2. Live curve reveals** | Reinvested: **€4,322** vs. paid out: **€2,500** | A **+€1,722 gap** above the illustrative €2,600 guess makes compounding stick. |

**Real worked example included in the repository:** The [Singularity seminar](docs/SINGULARITY-EXAMPLE.md) is a complete four-round live phone game weighing AI capability against human control. It is built and automatically tested on Linux and macOS ([verification record](docs/VERIFICATION.md#portable-ci-steps)) and comes with an offline PDF and PowerPoint version; its original small cloud server, now retired, came to an estimated [US$0.33 a day](docs/HOSTING.md#what-the-singularity-server-cost).

---

## How it works

> Competence-enhancing AI makes you more capable, not more dependent: it explains, you decide, and you keep what you learn.

**present-together** is a coached work module (**Class A**). It builds three of the family's learning methods into preparing your talk:

- **It asks before it tells** *(Socratic dialogue)*: four times (your core message, where the audience may struggle, your activity idea and your verdict on the first version), your agent asks for your view before making suggestions.
- **You guess first** *(predict, then reveal)*: both when you name where the audience may struggle before your agent gives its view, and as a live activity format your agent can build for your room.
- **You say it in your own words** *(active recall)*: the session ends with two or three reflection questions and your own method card (what you did, why it works, when it does not fit), so you can apply each method next time without AI.

Every suggestion names its method; the [method cards](skills/interactive-classroom-presentation/references/methods.md) cite the research behind each one or label it *Practice* or *Standard*. See [what competence-enhancing means](https://github.com/fabian-juenemann/fabian-juenemann#what-competence-enhancing-means) for all five methods used across the family.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/present-together-route-dark.svg">
  <img src="docs/assets/present-together-route-light.svg" width="100%" alt="One route (knotted thread), two roles across five stages: 1 Your talk, 2 Sharpen it, 3 An activity, 4 Build and try, 5 Rehearse. No coding needed; pace: Coached by default, Shorter, Explain more, Just do it. Top row (You decide, person icon): core message in one sentence; which changes you keep; first idea, then your pick; hosting approval and verdict on first version; method card in own words. Bottom row (Your agent does the technical work, checkbox icon): checks rights and reads material; 3 to 5 changes with methods named; 3 options: safe, unusual, no tech; builds and tests, cost first; real devices and offline fallback. Bottom bar (You keep, knotted thread): a clearer talk, a tested activity and your own method card for next time.">
</picture>

| Stage | You decide | Your agent does | You keep |
|---|---|---|---|
| **1. Your talk** | Your core message in one sentence | Checks its tools and permitted use before reading files | Clear focus for the talk |
| **2. Sharpen it** | Which suggested edits fit your own voice | Proposes 3–5 changes, each with a named method | Tighter narrative and named techniques |
| **3. An activity** | Your first idea, then your chosen format | Offers 3 options: safe, unusual and zero-technology | Audience activity tied to your message |
| **4. Build and try** | Hosting approval and verdict on the first version | Builds one complete interaction, tests it and states any hosting cost first | A working version you have tried yourself |
| **5. Rehearse** | Your answers to the reflection questions and your method card in your own words | Rehearses on the intended devices and network with an offline fallback, then asks the reflection questions | Tested talk, offline fallback and reusable method card |

The five stages are the short form of [nine steps](docs/START-HERE.md#the-route); your agent tells you which step you are in and skips those you do not need.

### Activity formats you can pick

| Format | Use it when | Concrete sketch |
|---|---|---|
| **Predict, then reveal** | The room holds a likely misconception | Lea's €1,000 compound-interest poll, or four charts of the same data: people pick the most convincing, then learn the axis tricks. |
| **Sort or rank** | Similar concepts are easily confused | Five to eight examples placed by the room, showing where people agree and where they split. |
| **Mark the visual** | The skill is reading evidence closely | Participants mark every sentence they trust in an unreliable narrator's passage; a room heat map shows where trust breaks. |
| **Explore a simulation** | The idea is about cause and effect | Each person is a bacterium with a resistance card; after three rounds of "antibiotic", the room sees resistance spread, with zero technology required. |
| **Decide in a case** | An idea must be applied to a messy situation | Delegations with secret priorities agree on three treaty clauses in six minutes, then see what was actually signed. |
| **Play a game with roles or resources** | Conflicting interests or incentives drive the outcome | The included four-round Singularity seminar, weighing a race for AI capability against cooperation and human control. |
| **Weigh the arguments** | The goal is judging evidence and reasons fairly | Vote, discuss, vote again and compare before and after. |

Every participant gets a meaningful way to take part and an accessible alternative; scores, teams, phones and servers are added only when they serve the learning goal ([the activity guide](skills/interactive-classroom-presentation/references/activity-design.md)).

---

## How you stay in charge

**People decide, agents do the work.** Every session follows five visible safeguards:

1. **Fixed decision points:** Your core message, activity choice, hosting approval and final verdict stay with you.
2. **No self-approval:** You give the verdict on the first version. Your agent tests what it builds and tells you what was tested and what was not. The guide tells it never to claim a test or deployment it could not run; in checks, agents still overstated their tools ([see the limits below](#honest-limits-and-unchecked-items)), so ask what was actually run.
3. **Cost and stop control:** Before any paid hosting starts, your agent shows you the exact resources, the cost for the event and the cost if it is left running, and asks for your approval. A billing alert is a warning, not a hard spending cap. Your agent offers a reminder to stop hosting after the talk; before it stops or deletes anything, it checks the backup and names exactly what will go. Some charges, such as for storage or reserved addresses, can continue after hosting stops, so ask your agent to check for them when you stop hosting.
4. **Plain-language undo:** You can turn down any suggested change. Your original files stay unchanged, your agent keeps a working version of the activity, and an offline fallback (PDF, slides or paper) is ready if the live part fails.
5. **Unchecked stays visible:** The guide tells your agent to report only what it actually tried and to mark the rest as not tested. It keeps a short activity brief in your project folder with the decisions you agreed and what was and was not tested, so you can check the record yourself. On this page, open checks stay marked `◌ unchecked`.

---

## Honest limits and unchecked items

**What present-together is not for:** Graded or submitted work, material your institution provided, material you may not share with your AI provider, or unattended one-click slide generation without your own judgement.

| Area | Status | What is known today |
|---|---|---|
| Linux & macOS checks | `✓ ok` | The included Singularity example's tests (all 256 four-round choice paths), build, browser export and rehearsal passed on Linux and macOS in hosted run 44569599407 on 2026-11-19 (commit 5b70028). They run on every push; a Linux or macOS failure fails the workflow. These checks cover the included example, not the coaching. |
| Windows check | `◌ unchecked` | The Windows job is still a trial: it passed once in the same hosted run, and a local run of the export and rehearsal steps passed the same day, but a Windows failure does not yet fail the workflow. |
| Memory tier (RAM) | `◌ unchecked` | Measured tier (`8`, `16` or `32 GB RAM`) not yet recorded. |
| Cloud hosting templates | `◌ unchecked` | The deployment scripts pass a syntax check; they have not yet been run on a new cloud machine. |
| Class size and accessibility | `◌ unchecked` | Checks used synthetic participants and 20 phone-size views; they do not prove capacity for a whole class or accessibility conformance. Rehearse on the intended devices and network. |
| Agents following the guide | `▲ problem` | In a few cold-start checks, agents opened slides before the permitted-use check had finished and overstated their own tools; after fixes, the final run kept to the boundary but still claimed it could run code. Verify key steps yourself. |

---

## For teams and developers

<details>
<summary>For teams and organisations: licence, privacy, vendor neutrality and academic rules</summary>

- **Commercial and institutional use allowed:** Code, `SKILL.md` and prompt files are licensed under **Apache-2.0**; texts, teaching material and images under **CC BY 4.0**. Schools, universities, teams and companies may use, adapt and share this module under those terms.
- **Zero telemetry and zero accounts:** No usage tracking, no scaled-thinking server and no account with scaled-thinking.
- **Vendor-agnostic:** Coaching works in almost any AI chat; building works with any AI assistant or agent that can read and edit files, run code and test a preview. No single provider is required.
- **Local rules:** Teams can keep a private rule note, outside the repository, based on the [institutional template](skills/interactive-classroom-presentation/references/institutions/TEMPLATE.md).
- **Open local formats:** Notes, method cards, slides and web activities use open local formats (Markdown, HTML/CSS/JS, PDF, PPTX).
- **Auditability:** The [verification record](docs/VERIFICATION.md) lists each check with its scope and date, including negative results.

</details>

<details>
<summary>For developers and contributors: agent skill paths, architecture, example files and checks</summary>

### Using the skill directly

Paste the starter prompt above, or copy `skills/interactive-classroom-presentation/` into your agent's local skills directory ([common locations](skills/interactive-classroom-presentation/references/tools-and-models.md#how-agents-find-the-guide)). Your agent enters through [`AGENTS.md`](AGENTS.md) and [`skills/interactive-classroom-presentation/SKILL.md`](skills/interactive-classroom-presentation/SKILL.md).

### Local setup and checks

The included example needs Node.js 24 or later; the PDF and browser checks need Python 3.11 or later.

```sh
npm ci
npm test
python -m pip install -r requirements-dev.txt
python -m unittest discover -s tests -p "test_*.py"
```

Start the local preview server in a separate terminal:

```sh
npm run dev
```

Browser checks, exports and the CI entry point are described in [`docs/DEVELOPMENT.md`](docs/DEVELOPMENT.md); hosted runs are listed under [checks](https://github.com/fabian-juenemann/present-together/actions/workflows/checks.yml).

### Standalone guarantee and links

- **Standalone:** `present-together` works completely on its own; no other scaled-thinking module is required.
- **Key documentation:** [`docs/START-HERE.md`](docs/START-HERE.md), [`docs/ACADEMIC-USE.md`](docs/ACADEMIC-USE.md), [`docs/HOSTING.md`](docs/HOSTING.md), [`docs/SINGULARITY-EXAMPLE.md`](docs/SINGULARITY-EXAMPLE.md), [`docs/RUN-A-SESSION.md`](docs/RUN-A-SESSION.md), [`docs/GAME-RULES.md`](docs/GAME-RULES.md), [`docs/DEVELOPMENT.md`](docs/DEVELOPMENT.md), [`docs/VERIFICATION.md`](docs/VERIFICATION.md), [`SECURITY.md`](SECURITY.md).
- **Method library:** [`methods.md`](skills/interactive-classroom-presentation/references/methods.md), [`activity-design.md`](skills/interactive-classroom-presentation/references/activity-design.md), [`method-card-template.md`](skills/interactive-classroom-presentation/references/method-card-template.md), [`tools-and-models.md`](skills/interactive-classroom-presentation/references/tools-and-models.md).
- **Example materials:** the [PDF](presentation/Singularity_AI_2027.pdf), the [PowerPoint](presentation/Singularity_AI_2027.pptx) and the [speaker text](presentation/Speaker_Notes.md).

### Contributing

Issues, method-card improvements and verified platform tests (especially a confirmed Windows run and a check on a new cloud machine) are welcome under the repository's open licences. Use the bug report template for problems you can reproduce, and read [`SECURITY.md`](SECURITY.md) before reporting a suspected vulnerability.

</details>

---

## Licence

Code, `SKILL.md` and prompt files are licensed under [Apache-2.0](LICENSE); texts, teaching material and images are licensed under [CC BY 4.0](LICENSE-CC-BY-4.0). Every commit before the licence change, including version 1.0.0, stays under MIT for whoever has it; that notice is kept in [LICENSE-MIT-PRIOR](LICENSE-MIT-PRIOR), and version 1.1.0 is the first release under the new terms. Third-party assets keep their own terms; see [NOTICE](NOTICE) and the [third-party notices](THIRD_PARTY_NOTICES.md). A licence does not override academic rules; see [academic use](docs/ACADEMIC-USE.md).
