> [!important] A friendly reminder
> As long as you're still getting paid each month + have access to AI & your business is still being built, you're still winning. EVERYTHING ELSE is noise.

- /goal /wayfinder read @docs/plans/next-steps.md to /implement its instructions with /codebase-design and /tdd to close-out the `Agent-ready queue` by opening a corresponding PR for each task and fold them all into `dev`
- /goal perform a DEEP adversarial code review loop by utilizing the /code-review skill on the open PR (#404) and self-iterate with /tdd to /implement your fixes until ALL issues/gaps/regressions are FULLY resolved. You're granted FULL ACCESS to the producer's repo (`altai-hubspot-sync` under the same parent as this repo) to fact-check and verify your work as you go. It is CRITICAL to keep the ENTIRE test suite in BOTH repos MINIMAL and OPTIMIZED based on the standards of /codebase-design
# Prompts
- One-command installer for /sprint-summary-tickets, /sprint-afk-prep and /sprint-review-prep, on any machine, from the vault's root (run it again after every pull): `node AI/sprint-skills/install.mjs`
- For a coworker on the Claude Code desktop app: send them sprint-skills.zip (made from AI/sprint-skills). They unzip it, pick the unzipped sprint-skills folder under the message box, and paste this as the first message: `Set up the three sprint skills in this folder on my computer. Read README.md here first. If Node 18 or newer is missing, install it for me (on Windows: winget install OpenJS.NodeJS.LTS). Then ask me three things in one question: my name as it shows on the sprint pages, my GitHub login, and the email I use to sign in to HubSpot. Then run install.mjs from this folder with --owner, --github and --email set to my answers. Explain each TODO or FAIL line it prints in plain words, do the ones you can do yourself, and give me short steps for the ones only I can do, such as signing in. When it is done, tell me to quit and reopen the Claude app, and then type /sprint-summary-tickets to try it.`
- /long-vol-consultant I haven't done ANYTHING for this week, so pls UTILIZE your extension to help me make the week count.
- /wait-what surface the HITL actions from this run so I can make the decision
- Feel free to fan out as many workflows/subagents as needed to get to the bottom of this
- It is CRITICAL that you keep the @docs/plans/next-steps.md file MINIMAL and up-to-date and feel free to surface any concerns that require HITL as you go
- /compact you're closing open issues
- An ABSOLUTE HARD rule for this session: deploy NO MORE THAN 5 subagents for a workflow, if you need one
- Keep it up, you're FAR from done. Feel free to resume/respawn/fan out your in-flight workflows/subagents/scripts as needed. Don't forget that the ENTIRE test suite in this repo MUST stays MINIMAL and OPTIMIZED based on the standards of /codebase-design, and the @docs/plans/next-steps.md spine is CURRENT and kept to its ABSOLUTE MINIMUM.
### `/long-vol-consultant`
On a normal Sunday:
```
/long-vol-consultant

Run this Sunday's read and keep the file current as we go. Walk the steps with me — load the contract, check the governor, resolve every signal against the runbook firewall tables, tell me whether money or evidence moved, hold me inside the invariants, and call out the green-lumber trap if my notes drift into analysis. As I give you each step's input, write it straight into Weekly Tasks.md — tick the boxes, append this week's scoreboard row, adjust next week's blocks, update my notes accordingly. Write what I dictate; ask only if a target's ambiguous. Leave the three runbooks untouched. End with the paste-back block.
```

When shit hits the fan:
```
/long-vol-consultant I'm tempted to pour next week into the cert idea because buyers keep asking — pressure-test that against the firewall before we touch the schedule, and if it holds, write the change in.
```
# Fix Claude update
```
bun remove -g @anthropic-ai/claude-code

Remove-Item -Recurse -Force C:\Users\leekh\.bun\install\global\node_modules\@anthropic-ai\claude-code*

Remove-Item C:\Users\leekh\.bun\bin\claude.exe -ErrorAction Ignore

bun add -g @anthropic-ai/claude-code

claude -v
```

# Sprint review prep
- Type `/sprint-review-prep` in a session launched as the skill's Launch check says. The prompt and its /goal live in `AI/sprint-review-prep/SKILL.md`: change a rule there, then run `bash AI/long-vol-consultant/setup.sh --copy`.
- Launch with: `claude --chrome --add-dir C:\tmp C:\Users\leekh\Documents\Edge8 C:\Users\leekh\Videos\Captures C:\Users\leekh\.claude\projects\C--Users-leekh-Videos-Captures C:\Users\leekh\Documents\Repos\Edge8\global-hubspot C:\Users\leekh\Documents\Repos\Edge8\event-sync C:\Users\leekh\Documents\Repos\Edge8\altai-hubspot-sync C:\Users\leekh\Documents\Repos\Personal\Life-Engineering\Notes`

# Sprint summary and tickets
- Type `/sprint-summary-tickets` in a session started in `C:\Users\leekh\Videos\Captures`, after the call's recording is saved there. It replaces the prompt "Transcribe the LATEST video then add its summary and tickets accordingly." The prompt, its rules and its /goal live in `AI/sprint-summary-tickets/` (`SKILL.md`, with `SUMMARY.md`, `TICKETS.md` and `SETUP.md` beside it): change a rule there, then run `bash AI/long-vol-consultant/setup.sh --copy`.
- Launch with: `claude --add-dir C:\tmp C:\Users\leekh\Documents\Edge8\Tickets "C:\Users\leekh\Documents\Edge8\Sprint review" C:\Users\leekh\Documents\Edge8\Scopes C:\Users\leekh\Documents\Repos\Edge8\global-hubspot C:\Users\leekh\Documents\Repos\Personal\Life-Engineering\AI C:\Users\leekh\.claude\skills\sprint-summary-tickets`
- Another machine: pull the vault, run `bash AI/long-vol-consultant/setup.sh --copy` (Windows) or `--fix` (Mac), restart Claude Code, then type the skill in the folder that holds the recordings. Its first step checks the machine, and `AI/sprint-summary-tickets/SETUP.md` says how to prepare it. The Tickets, Sprint review and Scopes folders are in no repository: copy them from the work PC.

# After sprint review
- Type `/sprint-afk-prep` in a session started under `C:\Users\leekh\Documents\Repos\Edge8\global-hubspot`. The prompt, its standing rules and its /goal live in `AI/sprint-afk-prep/SKILL.md`: change a rule there, then run `bash AI/long-vol-consultant/setup.sh --copy`.

# EP
> [!important] For prompts
> - Remove line clamps so that every bullet/paragraph is one logical line, and the text reflows correctly in any input box
> - To update skills globally: 
> 	- `bunx -y skills@latest add mattpocock/skills -g`
> 	- `bunx -y skills@latest update -g -y`
## Next
- /goal Help me complete these 2 tasks:
  1. Walk me through the HITL #1 (PayOS setup) and #3 (Email, I already set up my Resend account). I haven't bought the domain yet, so pls assume the Cloudflare-generated one for prod.
  2. Minimize the @docs/plans/next-steps.md file to de-noise it and only keep the essentials.
## Later
- Explore the relevant skills in your repertoire to give me an OPTIMIZED prompt for an agent to grade the overall quality of the codebase. I want the prompt's output to give me an HONEST assessment. The main criteria it should grade against are enterprise readiness and antifragility.
- Using GPT5.5-xhigh: Perform an exhaustive scan on the codebase and run the /improve-codebase-architecture with its relevant skills to see how you can optimize the codebase for maximum antifragility.
### The scoring prompt
```
You are a brutally honest principal engineer auditing this repository for overall codebase quality.

Your primary grading criteria are:

1. **Enterprise readiness**: Can this codebase support a real production SaaS with multiple contributors, incidents, migrations, paid users, security concerns, operational pressure, and long-term maintenance?
2. **Antifragility**: Does the codebase get stronger when stressed by bugs, new features, incidents, audits, onboarding, scale, and changing requirements?

Do not optimize for politeness. Optimize for truth, evidence, and useful prioritization.

## Required Context First

Before judging, read:

- `CONTEXT.md`
- `.claude/CLAUDE.md`
- `docs/agents/domain.md`
- all files in `docs/adr/`
- `package.json`
- `app/routes.ts`
- representative files under:
  - `app/routes/`
  - `app/lib/queries/`
  - `app/lib/curriculum/`
  - `app/lib/checkout/`
  - `app/database/`
  - `app/test/`

Use the domain vocabulary from `CONTEXT.md`. If you discuss Course, Module, Lesson, Curriculum, Checkout, Payment, Enrollment, Asset, Bundle, Waitlist, Certificate, or Progress, use those terms exactly.

Respect ADRs. If you think the codebase should violate or revisit an ADR, say so explicitly and explain why.

## Method

Do a real audit, not a vibe check.

1. Map the codebase at a high level:
   - main domain modules
   - route/load/action flow
   - database and query structure
   - external integrations
   - test structure
   - deployment/runtime assumptions

2. Look for evidence of enterprise readiness:
   - auth and authorization correctness
   - validation at boundaries
   - data integrity and transactionality
   - migration safety
   - idempotency and auditability
   - error handling
   - observability/loggability
   - secret/config isolation
   - CI/build/typecheck discipline
   - dependency and runtime risk
   - security posture
   - operational rollback/recovery paths

3. Look for evidence of antifragility:
   - fast deterministic feedback loops
   - tests at the right seams
   - regression tests for risky behavior
   - deep modules with small interfaces
   - localized change surfaces
   - explicit state machines or discriminated unions
   - documented decisions and domain language
   - ability to debug incidents from stored events/logs
   - low coupling between domain concepts
   - whether fixes naturally improve tests/docs/contracts

4. Apply the architecture lens:
   - Identify shallow modules using the deletion test.
   - Identify modules with real depth, leverage, and locality.
   - Note seams that are real because they have multiple adapters.
   - Note hypothetical seams that add abstraction without payoff.
   - Call out places where understanding one behavior requires bouncing through too many files.

5. Run available verification commands if practical:
   - `bun run typecheck`
   - `bun test`
   - relevant focused tests
   - static searches with `rg`

If you cannot run a command, say so. Do not pretend.

## Scoring

Give separate scores from 0-10:

- Overall codebase quality
- Enterprise readiness
- Antifragility
- Domain modeling
- Architecture/module depth
- Test strategy
- Type safety
- Data integrity
- Security/auth posture
- Operational maturity
- Frontend robustness
- Maintainability/onboarding

Use this calibration:

- 10: production-grade, resilient under real organizational and operational stress
- 8: strong, with manageable gaps
- 6: promising but not yet enterprise-ready
- 4: fragile; quality depends heavily on current maintainers
- 2: structurally risky
- 0: unsafe or incoherent

Penalize unknowns. If an area lacks evidence, score it lower or mark confidence as low.

## Output Format

Return this structure:

### 1. Executive Verdict

One blunt paragraph with:
- overall grade
- enterprise readiness grade
- antifragility grade
- confidence level
- whether you would trust this for paid production users today

### 2. Scorecard

A table:

| Area | Score / 10 | Confidence | Evidence | Main Risk |
|---|---:|---|---|---|

### 3. What Is Strong

List only strengths backed by concrete file references or observed patterns.

### 4. Top Risks

Rank findings by severity.

For each finding include:

- **Severity**: Blocker / High / Medium / Low
- **Area**
- **Evidence**: file paths and line references where possible
- **Why it matters**
- **Enterprise readiness impact**
- **Antifragility impact**
- **Recommended fix**
- **How to verify the fix**

### 5. Architectural Deepening Opportunities

List deepening opportunities using this format:

- **Files/modules involved**
- **Problem**
- **Deletion test result**
- **Proposed direction**
- **Benefit to locality**
- **Benefit to leverage**
- **Testing improvement**

Do not propose huge rewrites. Prefer focused changes that reduce future fragility.

### 6. Enterprise Readiness Gap Analysis

Cover:
- security/auth
- data integrity
- migrations/backups
- observability
- incident recovery
- CI/CD
- operational runbooks
- dependency/runtime risk

### 7. Antifragility Gap Analysis

Cover:
- feedback loops
- test seams
- regression capture
- state modeling
- domain language
- ADR discipline
- blast-radius containment
- debugging/replay ability

### 8. 30/60/90-Day Improvement Plan

Give a pragmatic plan:
- first 30 days: highest-risk fixes
- next 60 days: structural improvements
- next 90 days: hardening and operational maturity

Each item should be actionable and verifiable.

### 9. Unknowns And Audit Limits

State what you could not determine, what commands failed, what areas need deeper inspection, and how that affects the grade.

## Honesty Rules

- Do not give credit for intentions. Give credit for working code, tests, docs, or enforceable contracts.
- Do not average away critical risks. A serious data integrity, auth, migration, or payment risk should cap the enterprise-readiness score.
- Do not praise abstractions unless they provide locality or leverage.
- Do not call something antifragile merely because it is documented. It must improve behavior under stress.
- Prefer direct, specific criticism over generic advice.
- If the codebase is good, say why. If it is fragile, say exactly where.
```
---

# 1-1

> [!important] For pay raise
>
> - The things you think you have done well over the last 6 months.
> - The results of your work. What value did it bring to the business.
> - What would you do differently if we could go back and do it again.

# EO

> [!info] Intro
>
> - I’m a software engineer over at Edge8, on Dave's team, and I'm the guy who carries out the HubSpot technical implementation for EO chapters.
> - I figure it's a good idea to join the meeting, see what you guys are talking about so I get what I'm about to do for the next couple of months.

## Prompts
- Pls make sure to utilize the /code-review skill to help you with the DEEP adversarial review loop once you're done with the implementation and self-iterate to /diagnosing-bugs and fix ALL gaps/regressions/issues that the loop exposes before promoting to prod.
- Generate a meeting summary based on `this transcript`. Refer to `Sample` for the desired output.
## Key metrics
- Chapters are able to track their two levers of growth, member retention and member acquisition with a goal of 8% NET new growth every year.
- The leading indicators of this is <u>data cleanliness</u> and `number of leads` to `number of opportunities` from a deal funnel perspective → more deals → more potential for more money.
- Check [this](https://chatgpt.com/share/e/698078bc-a34c-8009-bd8d-a53183e6de0f) out.
- As we're part of EO Global, ==we'd know we hit the mark when we roll out chapters and they have a high rate of satisfaction.==
- EO renews in June. High success means they hire more and expand.
- We are on track to do 60 chapters by the end of the year.

## For Global
### Lifecycle Stages map
- `Public` → `Lead`
- `Applicant` → `MQL`
- `Participant` → `Opportunity`
### Main goals
- Intake leads and seamlessly run local and global processes that convert them to members (this implies visibility at each level).
- Help chapter managers effectively run local processes related to their members and non-members.
- Help global professionals effectively run global processes related to their members.
### Short term
1. Spin up a brand license for EO Vietnam.
2. Explore how we would move the Member Acquisition funnel into it.
3. Explore how we would connect the local member acquisition funnel to the global.
4. Application form and approval process will be managed in HubSpot for all chapters, with global approval handled via portal or middleware as needed.
5. Update Deal/Contact owners accordingly for EOVN Prod.
#### Normalization
- Track member events with custom `Event` object and API to sync from external services
- `Forum`, `Member Feedback` custom object
- No need for the custom `Application` object
- Figure out what are they're trying to achieve with the [existing workflows](https://docs.google.com/spreadsheets/d/19I0Vu0pmOjyoCbYoy4KAMTr--K9Bkh_4/edit?usp=sharing&ouid=118330895762225798973&rtpof=true&sd=true):
  - See the workflow descriptions and then maybe fill in the missing ones.
- See how the Lifecycle Stages in EOVN can be mapped to EO Global.
  > The big question is: what's the actual cost if we reset EO Global and start over. Build the new objects (and their props) according to our suggested data model and see if data syncing with Altai works with it.
## For Chapters
- Prefer native HubSpot props if they're asking about data. Tell them to refer to the data dictionary before making changes to the props or pipelines.
- See how they're working with their existing stages and propose something [like this](https://docs.google.com/spreadsheets/d/1_fXks4xySVRB8DKgZbvaZ7zFzTglXM6WlxkF1fGb5sg/edit?usp=sharing)
- Ask about the seats and their permission once they accept their invitations and poked around.
- Check out the template and the checklist.
## Altai sync with HubSpot
- [Overview](https://eonetworkorg.sharepoint.com/:w:/r/sites/Hubspot/Shared%20Documents/General/Sharable%20Resources/Standing%20Hubspot%20Dev%20Call%20Transcripts.docx?d=wd4b3171e5bcf4391bc6ccf265fcee3d9&e=4%3a8c8f2b42468e4b798d1f86dc24241131&sharingv2=true&fromShare=true&at=9)
- Altai is the system of record for all EO Global data — members, chapter staff, companies, SAPs, etc.
- Altai syncs this data into HubSpot (new data model) so the marketing team can run campaigns against the full member base. 
- For the 60 rollout chapters, HubSpot manages the pre-membership funnel and non-membership programs — Lead and Prospect tracking — via the external UI used by chapter staff and officers to move applicants through stages and approve members.
- Once a prospect converts to a member in HubSpot, that record syncs back to Altai as the official member record.

> So the flow is: Altai → HubSpot (existing members) and HubSpot → Altai (new members, post-approval).
### Questions
- Which `Current Status` do we need to set a new converted member from HubSpot prospect to? Currently, it's set to `Approved Applicant` by default and we can't find a way to overwrite that.
	- What's the correct API-driven way to transition a new `altai_mbr_participant` from `Approved Applicant` to `Active`? Is there a custom action, or a specific field (like `altai_pipelinemanager`) to set?
## Events syncing between services
- Request Wix & Hivebrite APIs
- Middleware: mainly for global approval, especially for chapters not using HubSpot directly.
## Run the app locally
### `global-hubspot`
```
cd /c/Users/leekh/Documents/Repos/Edge8/global-hubspot/website

npx supabase start

cd /c/Users/leekh/Documents/Repos/Edge8/global-hubspot/website

eval "$(npx supabase status -o env | sed -n 's/^API_URL=/export NEXT_PUBLIC_SUPABASE_URL=/p; s/^ANON_KEY=/export NEXT_PUBLIC_SUPABASE_ANON_KEY=/p; s/^SERVICE_ROLE_KEY=/export SUPABASE_SERVICE_ROLE_KEY=/p')"

echo "$NEXT_PUBLIC_SUPABASE_URL"

npm run dev
```
# Misc
## Altai
- Sync mkt lists to prod

