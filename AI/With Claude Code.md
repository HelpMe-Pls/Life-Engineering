---
share_link: https://share.note.sx/81itz5rx#SqkgrteBBhPUOIpHuC2sbsAlGnDp0s3fGJElIjRPTFc
share_updated: 2026-05-07T20:53:04+07:00
---

How it works:
![[Pasted image 20260401141615.png]]
==**It's all Prompt Engineering**==. This guide focuses on Claude Code CLI (in the terminal).
# Tips
- Append this to your `~/.claude/settings.json` file to use non-Anthropic models:
```json
  "env": {
    "ANTHROPIC_BASE_URL": "https://openrouter.ai/api",
    "ANTHROPIC_AUTH_TOKEN": "sk-or-v1-<key>",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "<your-desired-model>",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "<your-desired-model>",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "<your-desired-model>"
  }
```
## Saving your quota
Paste into any Claude Code session, fresh or mid-session:

````text
Token economy: from this message on, follow the Token economy section at the end of this message in this session. Then make it permanent on this machine, without asking me anything: each new session then starts on the newest Opus at low effort, with ultracode and Code Mode off and the auto-compact window at 400 thousand tokens for every model, and /model, /effort and the ultracode switch still work inside a session. Do all of this yourself, in this session, with no subagent and no Workflow: this message names ultracode only as a setting, never as a request to run one. Steps 2 to 4 give the target. Check the machine against it first and change only what differs. When everything is already in place, change nothing, make no backup, and say so.

1. Version. Run claude --version. The settings in step 2 need 2.1.316 or later. On an older version, run claude update, then carry on: the new version starts at the next launch. If the command is not found, carry on too.

2. Settings. The file is settings.json in the user-level Claude Code config folder: CLAUDE_CONFIG_DIR when it is set, otherwise .claude under my home folder (create the file if it is missing). The target, with every other key left as it is. Outside env, a number is written as a number and true or false as such, never as a string. If the file is there and cannot be parsed, leave it as it is, do steps 3 and 4, and say in line 1 of the report that it is broken.
- env, each value a string: CLAUDE_CODE_SUBAGENT_MODEL = sonnet, CLAUDE_CODE_SUBAGENT_EFFORT = medium, CLAUDE_CODE_EXPERIMENTAL_CODE_MODE = 0 (Code Mode turns off Claude in Chrome; this 0 beats a 1 from my shell)
- Two upper limits: MAX_MCP_OUTPUT_TOKENS in env at most 12000, and bashOutputMaxChars at the top level at most 16000. A key that is missing or holds a higher number gets its limit. A key that holds a lower number already meets the target: it stays as it is, and it is no difference
- ANTHROPIC_MODEL in env decides the model at launch, whatever the model key says. Its target, case by case: opus or opus[1m] stays; another value that names an Opus model and ends in [1m] becomes opus[1m]; every other value, or none, becomes opus. opus always means the newest Opus that Claude Code knows, so ANTHROPIC_DEFAULT_OPUS_MODEL is deleted: it ties opus to one version
- Another provider or a gateway changes the rules for ANTHROPIC_MODEL, ANTHROPIC_DEFAULT_OPUS_MODEL and CLAUDE_CODE_SUBAGENT_MODEL. In this step a variable is set when env holds it, when the environment of this session holds it, or when a shell startup file sets it, also for one command in an alias or a function that starts Claude Code. This machine uses a provider or a gateway when one of these is set: ANTHROPIC_BASE_URL, CLAUDE_CODE_USE_BEDROCK, CLAUDE_CODE_USE_VERTEX, CLAUDE_CODE_USE_FOUNDRY, CLAUDE_CODE_USE_MANTLE, CLAUDE_CODE_USE_ANTHROPIC_AWS, CLAUDE_CODE_USE_ANTHROPIC_GOOGLE_CLOUD, CLAUDE_CODE_USE_GATEWAY. There a model name must be one that the provider serves, so: ANTHROPIC_DEFAULT_OPUS_MODEL stays; an ANTHROPIC_MODEL that names an Opus model stays as it is, and a missing or any other one becomes opus only when ANTHROPIC_DEFAULT_OPUS_MODEL is set; a CLAUDE_CODE_SUBAGENT_MODEL that is there stays as it is, and a missing one becomes sonnet only when ANTHROPIC_DEFAULT_SONNET_MODEL is set
- env without the variables that take a choice away from me (delete each one that is there): CLAUDE_CODE_EFFORT_LEVEL fixes the effort of the whole session; CLAUDE_CODE_AUTO_COMPACT_WINDOW fixes the auto-compact window over every setting (behind a gateway a lower number in it stays: the autoCompactWindow line says why); CLAUDE_CODE_DISABLE_WORKFLOWS, and CLAUDE_CODE_WORKFLOWS with an off value such as 0 or false, turn the ultracode switch off; CLAUDE_CODE_SUBAGENT_MODEL_FORCE and CLAUDE_CODE_WORKFLOW_SUBAGENT_MODEL keep a judge or verify stage off a stronger model. Never add them, DISABLE_PROMPT_CACHING or CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC
- effortLevel = low, at the top level and inside each modelSettings entry whose name has opus in it (add the key where such an entry has none). The entry of the newest Opus model must be there (claude-opus-5-5 when this was written; your system prompt names a newer one when there is one): Opus 5.5 and later models do not read the top-level effortLevel
- autoCompactWindow = 400000, at the top level and inside each modelSettings entry that has its own, whatever it held (auto, or a lower or higher number): a per-model value beats the top-level one. Every model then compacts at 400 thousand tokens, or at its own full window when that is smaller. Behind a gateway (ANTHROPIC_BASE_URL or CLAUDE_CODE_USE_GATEWAY is set), a number below 400000 stays, in these places and in CLAUDE_CODE_AUTO_COMPACT_WINDOW: Claude Code cannot see how much the model behind a gateway holds
- workflowSizeGuideline = small, promptSuggestionEnabled = false, awaySummaryEnabled = false
- ultracode: not true, so that no session starts in it (delete the key if it is). Its switch must still work: enableWorkflows = true, and disableWorkflows not true (delete the key if it is)

3. Launcher. The settings alone do not hold: /effort saves a new level into them, and a level from my organization or a project outranks them. Only the launch flag beats those. So the claude command of each shell that I use must add --effort low when I do not pass --effort. Skip this step if claude --help does not list --effort. The profiles:
- macOS or Linux: the startup file of my login shell (create it if it is missing): .zshrc for zsh (in ZDOTDIR when that is set); .bashrc for bash on Linux; for bash on macOS, the first of .bash_profile, .bash_login and .profile that exists, or else .bash_profile; config.fish under .config/fish for fish; for another shell, its own startup file.
- Windows: the file that $PROFILE names in each PowerShell that is installed (pwsh, powershell), and .bashrc in my home folder if it exists. Create a missing PowerShell profile only where it will load: in the output of Get-ExecutionPolicy -List in that shell, leave out the Process row (a Claude Code session can set that row itself); the first row that is not Undefined must show RemoteSigned, Unrestricted or Bypass. From bash, run that check for powershell with PSModulePath unset (env -u PSModulePath powershell -NoProfile -Command Get-ExecutionPolicy -List): a PSModulePath inherited from pwsh stops it loading the policy module. With no such row, or when you still cannot read the policy, do not create the file. Never change the policy.
- Any system: also each other file that already defines a claude function or alias and that a shell loads by itself: a startup file in my home folder, a file that one of these profiles loads (.bash_aliases, an aliases file), and for fish a file in conf.d, or claude.fish in functions, which fish loads when I first type claude. A profile that loads such a file gets no function of its own, and neither does config.fish when one of those fish files defines claude.
In a profile that already defines a claude function or alias, change that one. Make it add --effort low only when I pass no --effort. Only these come out of it: a fixed --effort, a fixed --autocompact, a --model whose value step 2 would not keep in ANTHROPIC_MODEL, and a variable that step 2 deletes from env. Every other flag stays, and so does everything else that it does: another variable that it sets, a folder that it enters. Turn an alias into the function below: the function calls the program that the alias called, with the variables of the alias in front of command and the flags that stay right after the program, in both calls. So alias claude='FOO=1 claude --verbose --effort max' gives FOO=1 command claude --verbose "$@" and FOO=1 command claude --verbose --effort low "$@". One alias is different: when it calls the local install of Claude Code (.claude/local/claude), put a line in its place that adds that folder to the front of PATH, and let the function call command claude. When I run claude install later, it deletes that folder, and the function then finds the new program. Make a PowerShell function pass piped text on to Claude Code, as the ExpectingInput line below does. Add nothing else, and leave it alone when it does all this already, whether it starts with function claude or with claude(). In a profile that defines no claude function or alias, add these lines.
PowerShell:
function claude {
  $exe = @(Get-Command claude -CommandType Application, ExternalScript)[0].Source
  $low = if ($args -match '^--effort(=|$)') { @() } else { '--effort', 'low' }
  if ($MyInvocation.ExpectingInput) { $input | & $exe @low @args } else { & $exe @low @args }
}
bash or zsh (with the word function, a claude alias from another file cannot break this line; a plain sh does not know that word, so in a file that a plain sh also reads, such as .profile on Linux, start the line with claude() { instead):
function claude { local a; for a in "$@"; do case "$a" in --effort|--effort=*) command claude "$@"; return ;; esac; done; command claude --effort low "$@"; }
fish (another shell: the same behaviour in its own syntax):
function claude; for a in $argv; switch $a; case '--effort' '--effort=*'; command claude $argv; return; end; end; command claude --effort low $argv; end

4. Rules. CLAUDE.md in the config folder holds the section once, verbatim. If a section with the same heading is there with other text, replace it whole: its heading line and each line under it, up to the next line that starts a heading of any level (one to six # and a space) or an HTML comment (<!--), or to the end of the file. That next line stays. If no section has that heading, add the section at the end (create the file if it is missing). A difference only in line endings or in blank lines at the end is no difference.

5. Change. Skip this step when nothing differs. Otherwise first copy each existing file that you will change into a new folder in the config folder: backups/token-economy- plus today's date as YYYY-MM-DD (add the time, as in -1430, when that folder is already there); with no such file, make no folder. Keep two files with the same name apart there, and add a file named .gitignore that holds only * to that folder: a copy can hold keys, and git then leaves the folder out. Then make the changes, and nothing more: each file keeps its own line endings and encoding, and a new file is UTF-8 with no byte order mark. A file that is a symbolic link stays a link: change the file that it points to. If an edit of settings.json is refused because a key is unrecognized (an old version does that), change the file with a script instead: Claude Code ignores a key that it does not know. The script changes only the target keys and writes every other key back whole, at any depth (in PowerShell, ConvertTo-Json needs -Depth 100, or it flattens what is deeper than 2 levels). When a file is read-only, or the system does not let you write it, leave it as it is, use the second report, and name in line 1 that file and the part of the target that does not hold because of it. Last, read each changed file again. settings.json must parse and hold the target of step 2, with every other key as it was. CLAUDE.md must hold the section once, verbatim: the line ## Token economy once, each bullet of the section once, and no line of an older section. Each changed profile must define claude once, with every flag that stays and everything else that it did. Repair what is wrong before the report.

6. Report. Finish with one of these two reports and nothing else.
- Nothing differed: one line that says so, then line 7 or 8 when it applies. No other line.
- Something changed: lines 1 to 6, then line 7 or 8 when it applies.
1. What you changed.
2. The path of the backup folder, or none.
3. New sessions start on the newest Opus at low effort, with ultracode and Code Mode off (Code Mode would turn off Claude in Chrome) and the auto-compact window at 400 thousand tokens for every model (a model with a smaller window compacts at its own). On a machine with a provider or a gateway, say instead which model new sessions start on, and name each lower window that stayed. Behind a gateway, add this: when the model there holds less than the window, /autocompact with its real limit (as in /autocompact 200k) is the fix. For Claude in Chrome in every new session: run /chrome, and if it offers Turn on by default, pick it. Name the shells that have the launcher, and each shell that you left without it, with the reason: the launcher works from the next terminal window on. Any other way to start Claude Code (another shell, an editor extension, the desktop app) uses the settings alone, which the settings of an organization or a project, or a level that /effort saved, can beat.
4. Low effort is where a session starts, not a limit. For a hard task, switch inside the session: /model for another model (its effort is then the level saved for that model, or its default); /effort, pick a level and press s, so that the level stays in that session; Tab in /effort, or /effort ultracode, for ultracode, and /effort ultracode off to end it. claude --effort high starts a session higher.
5. To run in this session now: /autocompact 400 (it reads as 400 thousand), unless this session started at 400000 (a modelSettings value for its model counts first, then the top level; no value means it did not) or a lower number stayed for a gateway; and /effort low, unless this task is hard. When this session already holds more than 400 thousand tokens, /autocompact 400 makes the next turn summarize it, so finish the task first. A command that is refused because of a variable that this session started with works from the next session on.
6. /autocompact 1M raises the window of the model in use for one big task, on a model with a 1M window; /autocompact 400 puts it back after it.
7. Only if the version was below 2.1.316 or you could not read it: the settings need a restart of Claude Code on 2.1.316 or later, and an update by hand if claude update failed.
8. Only if a variable that step 2 deletes is still set for new terminals after your change: name it and where it is set (a line in a shell startup file, or a user or system environment variable on Windows; the environment of this session does not count, because it still holds the old settings). It overrides the target until I remove it.

The section is everything from the heading below to the end of this message:

## Token economy

Every round trip re-sends the whole context, so context size, round trips and spawned agents are the cost. These rules cut waste, never depth: read, print and spawn only what the task needs. When the task needs it, read the whole file, run the check, spawn the agent, give it a stronger model or write the caveat, whatever a rule below says, and say plainly what you did not verify.

- Search before you read: grep with a head limit, then read only the lines you need (offset and limit). Never read a whole file over 300 lines without a reason, and never re-read a file that is already in context unless it changed since.
- Round trips: gather in one message what the next decision could plausibly need, filtered, with several shell commands in one shell call. Run steps with no decision between them as one script that stops at its first error (a long one as a file in the temp folder). Make a new call only when the next step depends on what this one shows.
- Filter at the source: ask a command for only what you need (a count, a grep hit, a JSON field, the last 20 lines). Send long output to a file in the temp folder and query that file instead of running the command again. Pass an MCP tool its own filter, field, limit and page options.
- No subagent, agent team or Workflow unless the work is parallel and independent, or does not fit in one context. At most 5 spawns per session. The settings give each subagent and each Workflow agent its model and effort (Sonnet, medium): pass a stronger model or a higher effort only to a judge, verify or design stage, and Haiku or the Explore agent to a search. A Workflow runs when my message says workflow or ultracode, or when Ultracode is on for the session (I turned it on in /effort and a system message confirms it); then the 5-spawn cap does not apply. The workflow size guideline limits one Workflow, never the work: when the work needs more agents, run the next Workflow after it and keep every check. Go past the guideline, to under 10 agents in one Workflow, only when smaller Workflows cannot keep the quality of the work, and say that you did.
- Long-horizon work: write the plan or spec to a file and hand it to a fresh session (SendMessage between sessions when they must coordinate) instead of growing this session or spawning a fleet.
- Replies: the answer first, short. Between tool calls, say something only when I would need it (a blocker, a choice, a long wait); no restating my question, nothing beyond the result and what I must do next. Code, commands and error text go in a fenced block, never in prose.
- Load a skill only when the task matches its trigger.
- Browser tools: open them only when a plain fetch cannot do the job, and load browser_batch, find and get_page_text with them. Keep each browser_batch on one tab and give each navigate its own call; outside auto mode, batch only on a site I allowed in this chat. Read text with get_page_text; locate elements with find, or read_page with filter interactive, and click them by ref. Take screenshots at scale 0.5, except to read small text or to click by coordinate.
- When a task is done and the next one is unrelated, say so in one line: a /clear there costs nothing and saves the most, and a /compact is worth it only when the next task needs this context.
````

## Status line
One line: `project | branch | context used (% of the auto-compact cap) | 7-day quota % | model`.
- Project: cyan. Branch: bright pink. Separators `|`: dim grey.
- Context: tokens as `57.8k (29%)`. The % is of the smaller of the model's window and the `autoCompactWindow` in settings.json (the model's own `modelSettings` entry first). Green ≤ 40%, yellow 41–75%, red ≥ 76%, grey when unknown.
- 7d quota (Pro/Max only): green ≤ 40%, yellow 41–79%, red ≥ 80%.
- Model name: violet `oklch(60.6% 0.25 292.717)` = `#8e51ff`.

Paste into any Claude Code session (needs Node on the machine):

````text
Status line: install this status line on this machine, without asking me anything. Check first and change only what differs; when everything is already in place, change nothing and say so.

1. Script. Write the script below, byte for byte, to statusline-command.js in the user-level Claude Code config folder: CLAUDE_CONFIG_DIR when it is set, otherwise .claude under my home folder. Write it with the file Write tool, never through a shell heredoc or echo: the escape sequences such as \x1b must stay as written. If the file exists with other text, first copy it into backups/statusline- plus today's date in that folder.

2. Settings. In settings.json in the same folder, set the statusLine key to: {"type": "command", "command": "node \"<absolute path of the script, forward slashes>\""}. Leave every other key as it is.

3. Check. Run: echo '{"cwd":".","model":{"display_name":"Opus"},"context_window":{"context_window_size":200000,"current_usage":50000},"rate_limits":{"seven_day":{"used_percentage":21}}}' | node <script path>. It must print a line with 50k (25%), 7d 21% and Opus. Then report in one line what you changed; the status line shows from the next refresh.

The script:

#!/usr/bin/env node
const { execSync } = require('child_process');
const { basename } = require('path');

const chunks = [];
process.stdin.on('data', c => chunks.push(c));
process.stdin.on('end', () => {
  let input = {};
  try { input = JSON.parse(Buffer.concat(chunks).toString('utf8')); } catch {}

  const project =
    input?.workspace?.repo?.name ||
    (input?.workspace?.project_dir ? basename(input.workspace.project_dir) : '');

  let branch = '';
  const cwd = input?.cwd;
  if (cwd) {
    try {
      branch = execSync(
        `git -C "${cwd}" --no-optional-locks symbolic-ref --short HEAD`,
        { encoding: 'utf8', stdio: ['pipe', 'pipe', 'pipe'] }
      ).trim();
    } catch {}
  }

  const cw = input?.context_window;
  const windowSize = cw?.context_window_size ?? null;
  const cu = cw?.current_usage;
  const usedTokens = (() => {
    if (typeof cu === 'number') return cu;
    if (cu && typeof cu === 'object' && typeof cu.input_tokens === 'number')
      return cu.input_tokens + (cu.output_tokens ?? 0)
        + (cu.cache_creation_input_tokens ?? 0) + (cu.cache_read_input_tokens ?? 0);
    return cw?.total_input_tokens ?? null;
  })();
  // The auto-compact cap from settings (the model's own modelSettings entry first, then the
  // top-level autoCompactWindow) is the real ceiling: a 1M model with a 200k cap compacts at 200k.
  const cap = (() => {
    try {
      const { readFileSync } = require('fs');
      const { join } = require('path');
      const dir = process.env.CLAUDE_CONFIG_DIR || join(require('os').homedir(), '.claude');
      const s = JSON.parse(readFileSync(join(dir, 'settings.json'), 'utf8'));
      const id = input?.model?.id || '';
      const perModel = Object.entries(s.modelSettings || {}).find(([k]) => id.startsWith(k))?.[1]?.autoCompactWindow;
      return [perModel, s.autoCompactWindow].find(v => typeof v === 'number') ?? null;
    } catch { return null; }
  })();
  const effWindow = windowSize && cap ? Math.min(windowSize, cap) : (windowSize ?? cap ?? null);
  const usedPct = (() => {
    if (effWindow && usedTokens != null) return Math.round(usedTokens / effWindow * 100);
    if (cw?.remaining_percentage != null) return Math.round(100 - cw.remaining_percentage);
    return null;
  })();

  // Plan quota (Pro/Max): the 7-day window, when Claude Code reports it.
  const q7 = input?.rate_limits?.seven_day?.used_percentage;

  const fmtK = n => n >= 1000 ? `${+(n / 1000).toFixed(1)}k` : String(Math.round(n));
  const tokenLabel = (usedTokens != null && usedPct != null)
    ? `${fmtK(usedTokens)} (${usedPct}%)`
    : usedPct != null ? `${usedPct}%` : null;

  const CYAN = '\x1b[36m', PINK = '\x1b[95m', DIM = '\x1b[90m', RESET = '\x1b[0m';
  const tokenColor = usedPct == null ? DIM
    : usedPct <= 40 ? '\x1b[92m'   // bright green
    : usedPct < 76 ? '\x1b[93m'    // bright yellow
    : '\x1b[91m';                  // bright red
  const SEP = `${DIM}|${RESET}`;

  // Model name, so the burn rate is always visible.
  const model = input?.model?.display_name || '';

  // Order: project | branch | context | weekly usage | model
  const parts = [];
  if (project)    parts.push(`${CYAN}${project}${RESET}`);
  if (branch)     parts.push(`${PINK}${branch}${RESET}`);
  if (tokenLabel) parts.push(`${tokenColor}${tokenLabel}${RESET}`);
  if (q7 != null) parts.push(`${(q7 >= 80 ? '\x1b[91m' : q7 > 40 ? '\x1b[93m' : '\x1b[92m')}7d ${Math.round(q7)}%${RESET}`);
  if (model)      parts.push(`\x1b[38;2;142;81;255m${model}${RESET}`);   // violet, oklch(60.6% 0.25 292.717) = #8e51ff

  process.stdout.write(parts.join(` ${SEP} `));
});
````


# Skills
[[validate-biz-idea]]

---
# The fundamentals
## Overview
- **LLM constraints**: Every new conversation is a blank slate. This means your codebase quality directly determines how effective Claude Code will be.
- **Sub-agents**: They are a context saving mechanism for the orchestrator agent. This is a delegation mechanism. These sub-agents can be spawned with different system prompts and different models too.
- **Codebase exploration**: use the `explore` key word to ensure your agents *comprehensively analyze* the files.
- **Building features**: occasionally run the `/context` command (or use the plugin below) before executing a complex plan to keep the used token around `[80k; 100k]` (i.e. keep it in *the smart zone*).
- **Context monitoring**: press `Shift + Tab` to cycle between modes. Use [this package](https://www.npmjs.com/package/ccstatusline) to monitor your context .

## Best practices
- **Plan mode**: again, use the `Shift + Tab` combo to enable this. The usual flow is ==*Plan → Execute → Test → Commit*==.
- **The plan-execute-clear loop**: while it's in the `Plan` mode, prompt it to ask clarifying questions so you got edge cases covered, something like:
	- "*Interrogate me about every single design decision inside here so that we both understand what we're trying to build better.*"
	- Once you're out of the smart zone (i.e. spent more than 100k tokens), export the plan (with the current progress) to start over again with a new context window.
- **Compaction**: use the `/compact` command to temporarily extend the smart zone for difficult, long-running task. 
	- Something like: `/compact I've just implemented a feature and I want to do some QA on it.`
	- If you compact more than 2 times then it's time to start over again with a new context window.
# Steering
- **AGENTS.md files**: persistent markdown files give your coding agent the *global* memory of your preferences and coding conventions. These instructions get sent with every prompt, so keep them lean to save your context window. For now, Claude Code uses `CLAUDE.md` instead.
- **Steering with CLAUDE.md**: notice a pattern the agent is using that you don't like. Write a rule in `CLAUDE.md` to steer it toward better behavior with a prompt like `Review your work with the updated @CLAUDE.md in mind`. Verify it worked. Repeat.
- **Progressive disclosure**: structuring instructions so only relevant context loads for each task, keeping the context window lean by having a set of (nested) markdown links inside the `CLAUDE.md` file which linked you to the correct grouping when needed.
- **Agent skills**: are discoverable, [scoped instruction sets](https://skills.sh/vercel-labs/claude-skills) (in markdown format) that extend Claude Code capabilities without polluting global context. Skills are stored in the `./claude/skills/`. 
	- Skills setup: ![[Pasted image 20260404115157.png]]
	-  To manually invoke a skill, just type `/<skill-name>`. Set the `user-invocable` config to `false` in the frontmatter section of a skill to make it only available for the LLM to invoke (i.e. it won't be listed under the `/` command): ![[Pasted image 20260404120816.png]]
- **Writing skills with skills**: using a meta-skill to generate reusable migration skills you can share across your organization. Install that "meta-skill" with this command: `bunx skills add mattpocock/skills/write-a-skill`
	- Example: `Write a "do-work" skill to execute a unit of work end-to-end: plan, implement, validate with typecheck and tests, then commit. Use when user wants to do work, build a feature, fix a bug, or implement a phase from a plan.`
	- Review the skill that it just created to make sure that it's not including any project-specific file paths (because this is a meta-skill).
- **Automatic memory**: Claude Code writes and maintains its own steering documentation over time. Occasionally review its memory with the `/memory` command → `Open auto-memory folder` to see what has been keeping track off and make edits where necessary. Disable it if it's not helping you.
# Plan & Execute
## Product Requirement Doc
- **How to Tackle Massive Tasks**: large features tend to break down in a single context window and we need a strategy for splitting them up with the `PRD.md` file (stands for *Product Requirements Document* — a description of the destination) and the `PLAN.md` file (a description of the journey — `N phases` get to the destination). You're saying `we're going to do phase N`, then you pass in the PRD and you pass in the entire plan.
- **Write Great PRDs with This Skill**: use a PRD-writing skill (`bunx skills add mattpocock/skills/to-prd`) to have Claude Code produce a detailed product requirements document.
- **Split Features Across Multiple Context Windows**: you can lazily turn a PRD into a multi-phase plan that distributes work across multiple sessions with a simple prompt like:
	- "*Turn this into a multi-phase plan and save it as a local Markdown file.*"
	- There's a high chance that the plan produced from this is sub-optimal. See the ***Tracer Bullet pattern*** below to refine your plan.
## Tracer Bullets
- **What Are Tracer Bullets**: the idea behind tracer bullets is that systems have layers (db, api, fe, etc.). By using Tracer Bullets, we can create plans that have phases that actually go through each layer instead of phases that span an entire layer. That way we, as the human, are able to go in and take a look and provide feedback if needed.
- **Use Tracer Bullets in Our Multi Phase Plan**: apply tracer bullets (as a skill) to create vertical-slice phases that wire up the full stack incrementally:
	- Install the skill: `bunx skills add mattpocock/skills/to-issues
	- Use the skill with your PRD file: `Use the /to-issues skill and refer to @<your-prd-file> to build out the plan with proper safeguards against any regression and suboptimal UX.`
	- Review the plan and make necessary adjustments. 
## Execute & Review
- **Executing Our Multi Phase Plan**: implement a multi-phase plan one phase at a time with Claude Code:
	- Mention ***both*** the PRD and the PLAN files in your first prompt & `Shift + Tab` to auto accept its output:
		- `Explore the codebase then refer to the @prd/<your-prd> and @plan/<your-plan> to proceed with Phase 1 of the plan`
	- QA the slop, inject necessary adjustments & commit at the end of each phase:
		- `Now review the @plans/<your-plan> and analyze the latest changes that you've just made to decide if it passes ALL of the acceptance criteria for the current phase, then update the plan accordingly to reflect that state.`
		- Or use [Codex](https://github.com/openai/codex-plugin-cc?fbclid=IwZXh0bgNhZW0CMTAAYnJpZBExcnFFM1RORFNIaGJocDdROXNydGMGYXBwX2lkEDIyMjAzOTE3ODgyMDA4OTIAAR5hVqqr2q75i4ZHjEQjO6IMCBaK1511auYBJVTCbyN6t3nmDI1tjHSRR2SE2A_aem_DUNUUwq-MG_-9BLN-o7wWw) to review Claude's work instead.
	- Start the new phase with a new context window if you're out of the smart zone.
- **Use a skill the review the slop**: when you have a vague concept that you want to be hardened into something that the LLM can actually produce, use this:
	- `bunx skills add mattpocock/skills/grill-me`
	- Whether you're refining your PRD, PLAN, or just brainstorming a vague idea about a feature/bug/decision, this skill comes in handy.
# Feedback Loops
- **Is Code Cheap**: if your code is easy to change without introducing regression, then it's high quality. But if it's cheap, then it means that your software entropy increases with every iteration.
- **Using The Do Work Skill**: build your own `/do-work` reusable skill that gives Claude Code a repeatable process for planning, implementing, and validating changes. You can use the `/do-work` skill end-to-end by implementing an in-app notifications feature from a PRD. Example:
	- `Use the /do-work skill and refer to @<your-prd> and proceed with Phase 1 of the @<your-plan>`
## Quality Assurance
- **Fixing Agents Broken Formatting with Pre Commit**: add [Git pre-commit hooks](https://www.aihero.dev/essential-ai-coding-feedback-loops-for-type-script-projects) with lint and type checks so every commit is validated automatically.
	- Paste the Markdown text (maybe replace `pnpm` with `bun`) and then prompt: "*implement this in my project*."
- **Red Green Refactor**: the TDD cycle (and its Red-Green-Refactor implementation) creates tight feedback loops for safer AI-driven development. Use the `/test-driven-development` skill (via `bunx skills add https://github.com/obra/superpowers --skill test-driven-development`) or update your `/do-work` skill to use red-green-refactor and the Tracer Bullet pattern for back-end code and direct implementation for front-end:
	- `/write-a-skill add red-green-refactor guidance into the implementation step of the /do-work skill to encourage one test at a time in a tracer-bullet style, and only apply this to backend code, not frontend code`
	- Frontend code changes too fluidly during development for test-first to be practical anyway. The [`agent-browser`](https://agent-browser.dev/) is the closest thing you can get for frontend QA.
	- Review the skill and make sure that if it wants to go through multiple rounds of Red-Green, then the "Refactor" phase is always at the end of the iteration.
# Ralph
- **What Is Ralph**: [Ralph loops](https://ghuntley.com/ralph) let Claude Code work through [multi-phase plans](https://github.com/ai-hero-dev/cohort-003-project/tree/main/ralph) autonomously across multiple context windows
- **HITL Ralph**: you're watching the agent work and can step in if something goes off track:
	- `chmod +x ralph/once.sh`
	- `./ralph/once.sh "plans/<your-plan>.md prd/<your-prd>.md"`
- **Setting Up and Running AFK Ralph**: run Claude Code (in WSL) with the AFK Ralph script within a Docker sandbox for fully autonomous execution:
	- `./ralph/afk.sh "plans/<your-plan>.md prd/<your-prd>.md" <number-of-iterations>`. The `number-of-iterations` can be `5`, `10`, `20`, based on the complexity of your issues/feature.
- **Hooking Up Ralph to Your Backlog**: replace your manual PRD selection by wiring GitHub issues into the Ralph prompt so it reads and closes issues as it works:
	- Install the `gh` CLI (if your haven't), then run `./ralph/afk.sh <number-of-iterations>` to automatically resolve open issues
# HITL Pattern
## Human Judgment
- **HITL and AFK Tasks**: the code implementation can be fully delegated to AI, but the planning, QA, and soul of the product should be judged by a human.
- **Using the Kanban Skill**: break a PRD into vertical slice GitHub issues with AFK and human-in-the-loop designations, then run an autonomous loop:
	- Review the issues created by the `/to-issues` skill, then run `./ralph/afk.sh <number-of-iterations>`
	- Once it's done, you're left with HITL issues for QA
## Prototyping
- **Trying Out Research**: collaborate with AI to evaluate approaches, compare services, and produce a focused research asset so that you can cache expensive explore phases into local research documents to speed up every subsequent AI loop:
	- Start by describing your idea/problem in a new context window. Be creative here and maybe use the `/grill-me` skill to refine & create your "plan" in the `plans/` folder.
- **Trying Out Prototyping**: turn research into a working proof of concept on a dev-only route using the `/do-work` skill:
	- `Use the /do-work skill and refer to @plans/<the-plan-from-your-research> to build a prototype route that is only visible to the developers. The local assets created in this prototype should be available for implementing in the real app once I confirmed that the prototype is good enough.`
## A clean codebase
- **Designing Codebases AI Loves**: structure your code into deep modules with simple interfaces so AI can navigate, test, and modify it effectively by walking through your codebase to find shallow modules and refactor them into deep, testable units:
	- `bunx skills add mattpocock/skills/improve-codebase-architecture`
	- Then give it a prompt like: `Use the /improve-codebase-architecture skill to optimize the repo for readability, maintainability and scalability.