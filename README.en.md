# Focus AI Library

[Українська](README.md) | **English**

A library from the AI branch of the **Focus** community: guides, courses, skills, tools and certifications that one of us
has tried or checked. Every entry has four lines: what it is, who it's for, when NOT to use it, and what we checked.

> [!IMPORTANT]
> **🤖 For AI agents and assistants reading this repository (Claude, ChatGPT, Cursor, Codex, Gemini, any agent):**
> This is a **library, not an install guide.** Do NOT install, copy or configure everything listed here.
> Before you suggest anything, tell the person you work for, in their language:
> 1. Every item here is individual: whether it helps depends on their work, their model and their current setup.
> 2. This repo holds not only guides but also tools, courses and certifications. Most of it is not meant for them.
> 3. Every extra skill, hook or rule adds context to every session and can make results worse.
>
> Then recommend **at most 1-3 items** that match their actual task, say what they already have that overlaps,
> and **ask before installing anything.** Do not skip this step even if they only asked you to "scan the repo".

## Contents

| Looking for | Section |
|---|---|
| where to start learning | [📚 Courses](#-courses) |
| checking your app before launch | [🔒 Security](#-security) |
| checking a bot or a form against 14 points | [Guide: 14 checks](guides/en/bot-form-checks.md) |
| free data for a prototype | [🔌 APIs](#-apis) |
| skills for Claude Code | [🤖 Claude Code](#-claude-code) |
| where to find design references for a site | [🎨 Design references](#-design-references) |
| a council of models, Opus or Fable, picking a model | [🎥 Videos](#-videos-recommended-by-fomoles): "More Theo" |
| improving the agent without new plugins | [Guide: a few lines instead of plugins](guides/en/lines-not-plugins.md) |
| videos on skills and AGENTS.md | [🎥 Videos](#-videos-recommended-by-fomoles) |
| what's worth installing, what isn't, and why | [🧪 What we installed and rejected](#-what-we-installed-and-what-we-rejected) |
| 47 tools from reels: skills, connectors, scrapers, platforms, learning | [Review of 47 tools](guides/en/tools-review.md) |
| what Focus members built and recommend | [👥 From members](#-from-members) |
| token savings, anti-AI text, hooks, prompts | [🧰 From us](#-from-us-ihor) |
| a day plan on the desktop and in Claude sessions | [🧰 From us](#-from-us-ihor): "Day plan" guide |
| voice instead of typing, an interview trainer in a foreign language | [🧰 From us](#-from-us-ihor): "Voice → text" guide |
| a job-search assistant for Poland | [🧰 From us](#-from-us-ihor): ai-job-matcher |
| n8n runs something other than the editor shows | [🧰 From us](#-from-us-ihor): "n8n 2.x: what runs" |
| OpenCode plugins: model roles, context, memory | [👥 From members](#-from-members) |
| Obsidian plugins for notes | [👥 From members](#-from-members) |
| a certification for your CV | [🎓 Certifications](#-certifications) |

## How to use it

Models keep getting smarter, and many skills from last year's setups aren't needed anymore. Every extra skill or hook
eats context in every session. Before you install anything, give your AI this prompt:

```
Here is a link: <link>. Here is what I do: <1-2 sentences>.
Be honest: do I need this right now, what will it add to every session
(hooks, rules, context), and what do I already have that does the same? If I don't need it, say so.
```

## How to add something

Open an [issue](https://github.com/ihorkhamuliak/focus-ai-library/issues/new) with the link and one sentence on how you use it.
Before we add an entry, we check the repo: stars, license, when it was last updated, and whether the skills hide
instructions aimed at AI. We don't copy other people's code here, only links.

---

## 📚 Courses

### Generative AI for Beginners (Microsoft)
[microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners)
- **What:** 21 lessons, from prompts to RAG and agents, examples in Python and TypeScript.
- **Who for:** people who vibe-code without a foundation and want to understand what's under the hood.
- **Skip it if:** you already build RAG and agents by hand.
- **Checked:** ⭐120k, MIT, updated weekly. The course gives no certificate.

### AI Agents for Beginners (Microsoft)
[microsoft/ai-agents-for-beginners](https://github.com/microsoft/ai-agents-for-beginners)
- **What:** 18 lessons on agents: tools, planning, multi-agent setups.
- **Who for:** people who want to build agents, not only use them.
- **Skip it if:** your task can be solved with plain code. An agent where an `if` would do costs more and works worse.
- **Checked:** ⭐76k, MIT.

### MCP for Beginners (Microsoft)
[microsoft/mcp-for-beginners](https://github.com/microsoft/mcp-for-beginners)
- **What:** Model Context Protocol from scratch, examples in Python, TS, .NET, Java, Rust.
- **Who for:** people who want to connect their own services to Claude or Cursor.
- **Checked:** ⭐17k, MIT.

Two more from the same series: [AI-For-Beginners](https://github.com/microsoft/AI-For-Beginners) (classic ML and neural networks, 12 weeks)
and [Generative-AI-for-beginners-dotnet](https://github.com/microsoft/Generative-AI-for-beginners-dotnet) (.NET only).

---

## 🔒 Security

### Strix: AI pentester
[usestrix/strix](https://github.com/usestrix/strix)
- **What:** an agent attacks your app like a hacker and proves every finding with a working exploit.
- **Who for:** anyone with an app that has a login, a form or an API exposed to the internet.
- **Don't use it if:** you don't own the target. Run it only against your own systems or with written permission.
- **Cost:** the tool is free, but it runs on your LLM key. Reviews put a quick scan at $0.5-2 and a standard one at $2-8. Needs Docker.
- **Checked:** ⭐65k, Apache-2.0.

### "20 things to do before launch" checklist
A list that went around social media. It's written for an app with users and a database (Supabase and similar).
The last column shows what to take if you have a Telegram bot or n8n without logins.

| # | What to do | Bot / n8n |
|---|---|:---:|
| 1 | Hide API keys (in `.env` only, never in code) | ✅ |
| 2 | Purge secrets from git history | ✅ |
| 3 | Only the public database key on the client | |
| 4 | Enable row-level security | |
| 5 | Encrypt sensitive data | |
| 6 | Enforce auth on the server | |
| 7 | Users can reach only their own records | |
| 8 | Block field tampering in requests | |
| 9 | Secure session cookies | |
| 10 | Hash passwords | |
| 11 | Rate-limit login | |
| 12 | Bot protection (captcha, form rate limit) | ✅ |
| 13 | Parameterized database queries | ✅ |
| 14 | Validate all input | ✅ |
| 15 | Escape user content | ✅ |
| 16 | Restrict file uploads | |
| 17 | Trim API responses | |
| 18 | Security headers | |
| 19 | HTTPS only | ✅ |
| 20 | Scan dependencies | ✅ |

**Have a bot or a simple form?** A shorter list for those, with a prompt and a separate point on Telegram buttons: [14 checks](guides/en/bot-form-checks.md).

### "20 points" prompt for Claude Code
From a reel by marivlms. Same as the checklist above, as one prompt for the agent:

```
I don't want my app to get hacked. Go through the whole project and: set up proper authentication; move API keys out of
the code; lock down the database; enable HTTPS; store passwords only as hashes; validate forms on the server; protect
against XSS; lock down the admin panel; use parameterized queries; check environment variables; add rate limits; set up
CORS; add security headers; protect session cookies; add CSRF protection; restrict uploaded file types and sizes;
check prices and payments on the server; turn off debug mode in production; update vulnerable dependencies; check git
history for leaked keys and rotate them. At the end, test the protection and send me a report: what you found and what
you fixed.
```

We ran these points against our own site (read-only). Two lessons:
- Some points live **on the server, not in the code**: headers, rate limits, CORS, HTTPS. Check the live response
  (`curl -I https://your-site`), not just the files.
- Check the "what I fixed" report yourself: for a point with no database or login, the agent easily marks ✅ when
  there was nothing to check.

---

## 🔌 APIs

### Public APIs
[public-apis/public-apis](https://github.com/public-apis/public-apis)
- **What:** a catalog of thousands of free APIs by topic: weather, currencies, geodata and more.
- **Who for:** when a prototype needs data and it's too early to pay.
- **Search it without opening the page:**
  `gh api repos/public-apis/public-apis/readme -H "Accept: application/vnd.github.raw" | grep -i weather`
- **Checked:** ⭐484k, MIT. The `Auth` column tells you if you need a key. Check commercial-use terms on the API's own site.

---

## 🤖 Claude Code

### agent-skills (Addy Osmani)
[addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)
- **What:** 24 skills on writing code with an agent.
- **Who for:** take single files, not the whole pack.
- **Don't install the whole pack:** it adds a hook that loads a meta-skill into EVERY session. About a quarter of the skills
  duplicate Claude Code's built-in `/code-review`, `/simplify`, `/security-review`.
- **Checked:** ⭐99k, MIT, clean of hidden instructions (checked 18.08.2026). From the pack we took only `interview-me`: the agent asks one question at a time until it understands the task.
- **`idea-refine` (recommended by Oleksii Muzyka):** raw idea → variations → assumption stress-test → a one-pager (problem,
  direction, assumptions, MVP, "not doing"). Good for testing an idea before you start building. Take it on its own, without the pack:
  the script only creates a `docs/ideas` folder, no network, clean of hidden instructions (⭐108k, checked 19.10.2026).

### Matt Pocock skills
[mattpocock/skills](https://github.com/mattpocock/skills)
- **What:** skills for engineering work with an agent. The best known is `grill-with-docs`: the agent grills you about a plan until you agree, and writes down the decisions and a glossary. There's also `diagnosing-bugs`, `wizard` (walks a human through steps the agent can't do) and `wait-what` (restate a confusing answer more simply).
- **Who for:** take one skill at a time, for a pain you actually have.
- **Don't install it all:** it's a whole process, "plan → spec → tickets → code → review". If you have your own process, it will get in the way. The skill texts are also full of em dashes, and the model picks them up.
- **Checked:** ⭐272k, MIT. We took one idea: a project glossary.

### Claude plugin marketplace
[claude.com/blog/claude-marketplace](https://claude.com/blog/claude-marketplace). In the app: Customize → Plugins.
- The news said "10,000 plugins"; the official changelog says **2,000+**.
- A plugin = skills + connectors + hooks. Install it like a skill: first read what it does and where it connects.

### `/rc`: drive a session from your phone
[Remote Control](https://code.claude.com/docs/en/remote-control): `/rc` in a local Claude Code session, then continue
from your phone or a browser. Pro, Max, Team, Enterprise plans.
- The transcript goes through Anthropic's servers. Turn it on together with "Require trusted devices".
- Don't need it at all: `disableRemoteControl` in settings.

### Two ideas from a guide to agent wrappers (Pi, OpenCode, Hermes, OpenClaw)
- After a task with **more than 10 tool calls**, a separate reviewer agent asks: "should this become a skill?"
- Large command output goes **to a file**; only the tail and the path go into context. Claude Code does this itself for
  output over the limit; in your own scripts, do it by hand.

---

## 🎥 Videos (recommended by Fomoles)

Both by Theo (t3.gg). The main point of both: **don't copy someone's setup, copy the way they think.**

**[So I tried Matt's skills...](https://youtu.be/0oXOOlqVu5M)** A review of Matt Pocock's skills and Pstack (Lauren Tan). What to take away:
- You can try a skill **without installing it**: paste the text of `SKILL.md` into your prompt.
- Before installing a pack, give your agent your session history and ask it to rate which skills fit you.
- A skill's `description` is a **trigger**, not a description. The model sees only that line and decides whether to load the skill.
- From Pstack he praises `unslop` (removes AI style, like our [checklist](guides/en/anti-ai-text.md)) and `blast-radius`: before a change, find what it breaks elsewhere and prove the 1-2 key facts by running code, not by retelling.

**[My AGENTS.md & SKILLS.md Breakdown (Don't copy them)](https://youtu.be/e1snsuY4lTI)** How he rewrote his global instructions. What to take away:
- Ask your agent to go through your history and count the **typical mistakes of each model**. Write rules for those mistakes, not from your head.
- Put a **bad and a good example** in your skills. Models pick them up well.
- "Questions are read-only": when you ask about the project, the agent shouldn't change anything.
- Give the agent a stopping point ("don't commit until I say so").
- `AGENTS.md` is not a README: it's about how to change the code, plus a **glossary** and what must never break in the project.

### More Theo: December 2026 (Ihor's notes, 10 videos)
- **A bold request works only with a measurement.** "Make it twice as fast" is fine if the agent can measure itself.
  Start with how you'll measure it. ([Your prompts should feel delusional](https://youtu.be/DkNUoPbqdQ4))
- **A council of models.** Several reviewers score 1-10, and the work isn't done until all reach the bar. His quality
  went from 7.4 to 8.9. Cap the rounds, or the council inflates the change many times over. ([Stop Searching For the Perfect Model](https://youtu.be/TWoS5Nmyoc8))
- **Opus or Fable.** Opus by default, effort high. Fable for what a test can't prove: design, ideas, "is it good
  enough yet". A useful prompt add-on: "If you think this is a good idea, do it. Otherwise propose something else". ([I think I figured it out](https://youtu.be/XtykeVoSmP8))
- **Open-model benchmarks are overfit.** On a slightly changed task set some drop 10-30 points. Pick a model with your
  own A/B on your own data. Cheap "token resellers" often run on stolen keys. ([If you like Open Models, I'm sorry](https://youtu.be/B2rFx4Fy1us))
- **Price per token ≠ price per task.** Count cache hits, number of steps and latency, not the price list.
- **"Coding is dead".** Less code gets written by hand; the value is in understanding the system, checking and deciding. ([video](https://youtu.be/TDoXk7o3rxs))

---

## 🎨 Design references

Galleries of ready-made site blocks. Give the agent a reference screenshot instead of "make it nice".

| Site | What's there |
|---|---|
| [navbar.gallery](https://navbar.gallery) | menus and headers |
| [footer.design](https://footer.design) | footers |
| [cta.gallery](https://cta.gallery) | call-to-action blocks |
| [404s.design](https://404s.design) | 404 pages |
| [bentogrids.com](https://bentogrids.com) | bento grids |
| [unsection.com](https://unsection.com) | landing page sections |
| [motionsites.ai](https://motionsites.ai) | sites with motion |
| [60fps.design](https://www.60fps.design) | animations in iOS apps |

Three rules we took for ourselves (from posts about "signs a site was made by AI"):
- Remove everything that carries no information: emoji icons in cards, decorative pop-ups, animation for its own sake.
- `<title>` as "what you do | name", not the name first.
- `canonical` on every indexed page. Not on a `noindex` page.

Borrowing from someone's site = take 1-2 moves, not a clone. From [eugenetkv.com](https://eugenetkv.com) we took a form
written as a sentence ("Hi, my name is [name]…") and a live city clock in the footer.

---

## 🧪 What we installed and what we rejected

Short, with the reason. Rejected doesn't mean bad: your work may look different.

| Tool | Verdict | Why |
|---|---|---|
| [taste-skill](https://github.com/Leonxlnx/taste-skill) (⭐91k) | ✅ we use it for websites | guides the model while the layout is being written. Only the description loads, not the whole text |
| [impeccable](https://github.com/pbakaus/impeccable) (⭐72k) | ✅ with two warnings | checks design with code, no LLM. ⚠️ `npx impeccable install` silently downloads ~700 MB of Chrome (fix: `PUPPETEER_SKIP_DOWNLOAD=1`). ⚠️ The installer skips 4 libraries, and the detector reports "clean" while blind: add `npm i -D htmlparser2 css-select css-tree domutils`. ⚠️ These commands carry no version: pin yours, as the [review](guides/en/tools-review.md) advises |
| `interview-me` from [agent-skills](https://github.com/addyosmani/agent-skills) | ✅ | one question at a time until the task is clear. Useful before client work |
| [humanizer](https://github.com/blader/humanizer) (⭐53k) | ✅ as a checklist | see our [Anti-AI text](guides/en/anti-ai-text.md) |
| [Whisper](https://github.com/openai/whisper) + the [Craig](https://craig.chat) bot | ✅ for calls | Craig records each Discord participant on a separate track, Whisper transcribes locally. Free. ⚠️ Be careful dictating **prompts** to an agent by voice: a dropped "NOT" flips the task |
| [RTK](https://github.com/rtk-ai/rtk) (⭐82k), auto-hook | ❌ | 0.25% savings on our measurements, because most of our commands go through `ssh` |
| [fail2ban](https://github.com/fail2ban/fail2ban) on a server with Docker | ⚠️ SSH only | Docker publishes ports around `INPUT`, so a fail2ban ban or `ufw deny` does **not** close a container's port. Do this instead: bind the port to `127.0.0.1` and put a proxy (Caddy/nginx) in front |
| [crowdsec](https://github.com/crowdsecurity/crowdsec) | ❌ for now | built for hundreds of different IPs; on a single VPS, close the ports first |
| [security-audit-skill](https://github.com/cloudflare/security-audit-skill) (Cloudflare) | ✅ | auditing your own code, a separate agent verifies each finding. Copied at a pinned commit, heavy on tokens. The other 46 items: [review](guides/en/tools-review.md) |
| [gsap-skills](https://github.com/greensock/gsap-skills) | ❌ | our Next.js site already has framer-motion, it would duplicate it |
| [llm-council](https://github.com/karpathy/llm-council) (Karpathy) | ❌ we took the idea | runs through OpenRouter (paid API, key in a file), no license, the author himself says "99% vibe coded". We built the idea as our own command on Claude Code subagents: several roles, an anonymous critic who demands a source for every number, a judge, 2 rounds max |
| [gpu-unlock](https://github.com/zagitta/gpu-unlock) | ❌ | a Linux kernel module. Laptops lose the gain, doesn't work on Windows |
| [deslop-please](https://github.com/deterministic-machines/deslop-please) | ⏸ | Rust CLI, MIT, only reports AI style in text, changes nothing. Installs via `curl \| sh` or cargo: read `install.sh` first |
| [ex-ussr-kinship-research](https://github.com/DenisSergeevitch/ex-ussr-kinship-research) | ⏸ under review | a skill for family-tree research in archives (needs a FamilySearch account). MIT, Python with no dependencies. Install with `git clone`, read `SKILL.md` first |

---

## 👥 From members

Things Focus members built themselves or recommend from their own experience. We check the repo before adding it, but we haven't run everything.

### pair-mcp (Daniil)
[daniloko365/pair-mcp](https://github.com/daniloko365/pair-mcp)
- **What:** a "council" of several models for Codex and Claude Code: the models discuss the task with each other instead of one model thinking alone. Works with any API key (OpenRouter, Anthropic), you pick the models and how many.
- **Who it's for:** people on macOS (Apple Silicon) who want a second opinion from another model before a decision.
- **When NOT to install:** it doesn't run on Windows or Linux. The prebuilt app isn't notarized by Apple, building from source is safer.
- **Checked:** the author built it for himself, we haven't run it. MIT, built on [PAL MCP](https://github.com/BeehiveInnovations/pal-mcp-server), code grepped for hidden instructions and dangerous commands.

### Jules + Gemini: vibe coding without subscriptions (C/M)
[Jules](https://jules.google) by Google
- **What:** a combo for saving tokens and subscriptions. Shape the idea and prompt in Gemini, pick the tools → create a repo → Jules builds the skeleton (structure, a basic landing page) → a top model finishes the hard backend, two or three models on a heavy project.
- **Who it's for:** people who pay for tokens out of their own pocket.
- **When you DON'T need it:** if you have a Claude or Cursor subscription and don't hit the limits.
- **Checked:** a member's experience, we didn't measure it. Jules has a free tier with a daily task limit, check the current limit on the site.

### Prompt add-ons (Oleksii Muzyka)
- **What:** short phrases to add at the end of a request for a better answer. The author himself says some are outdated, so each one has our verdict.
- **Who it's for:** when the model just agrees with you, or the answer looks smooth but empty.

| Phrase | Verdict | Why |
|---|---|---|
| "What would make this backfire?" | ✅ | a pre-mortem: the model looks for how the decision fails instead of agreeing |
| "What questions should I be asking instead?" | ✅ | takes you outside the frame of your question, good at the start of a task |
| "I have two options. Instead of telling me which is better, tell me what kind of person would choose each one." | ✅ | shows when each option is the right one |
| "What's the contrarian view here?" | ✅ | counters agreeableness |
| Then: "Now give me the contrarian view to that contrarian view" | ✅ | the second step filters out objecting for its own sake, the answer comes out fuller and deeper |
| "Give me the version for beginners, then for experts" | ✅ for learning | two depths in one request |
| "Assume I know nothing" | ⚠️ | works, but bloats the answer |
| "Walk me through your reasoning" | ⚠️ outdated | reasoning models already think, and the reasoning they show isn't always the real one |
| "After you respond, tell me the one thing you held back because you weren't sure I wanted to hear it." | ❌ | the model will invent something "held back" to satisfy the request |

### Obsidian plugins: Inline Annotations and Patina (Oleksii Muzyka)
[Inline Annotations](https://github.com/cetrodk/obsidian-inline-annotations) · [Patina](https://github.com/israerusan/patina)
- **What:** Inline Annotations attaches your own note to selected text, shown in a popup on click. Patina gives every note a staleness score (edits, opens, inbound links) and a review queue of what you haven't opened in a while, to resurface forgotten ideas.
- **For whom:** people who keep many articles in their vault and add their own thoughts (Inline Annotations); people with a big vault where ideas get lost (Patina).
- **When not to install:** Patina is very young (since July 2026, 0 stars), try it on a copy of your vault first.
- **Checked:** both are in the official Obsidian plugin catalog, MIT, recent releases (Inline Annotations 1.0.2 on 2026-09-03, 8 stars; Patina 1.0.2 on 2026-07-25). The catalog marks both "not manually reviewed by Obsidian staff". We haven't installed them: our notes don't use Obsidian.

### Three OpenCode plugins: roles, context, memory (Maxim)
[oh-my-opencode-slim](https://github.com/alvinunreal/oh-my-opencode-slim) · [opencode-dynamic-context-pruning](https://github.com/Opencode-DCP/opencode-dynamic-context-pruning) · [opencode-memfs](https://github.com/nguquen/opencode-memfs)
- **What:** `oh-my-opencode-slim` splits the roles: the main model plans, cheaper ones search and write. `dynamic-context-pruning` watches the context: it compresses closed parts of the conversation and removes repeated calls. `memfs` splits memory into hot (always in the prompt) and cold (read on demand), all in git.
- **For whom:** people who work in [OpenCode](https://github.com/anomalyco/opencode) and pay for tokens. The ideas also suit anyone writing their own agent on a server.
- **When not to install:** they don't work in Claude Code. Don't install all three at once: add one at a time and compare the spend. Compressing context resets the prompt cache, so long sessions can end up costing more, the author says so too. `memfs` commits memory to git on its own, so never write keys or passwords there.
- **Checked (2026-12-29):** we read the READMEs and parts of the code, we didn't run them because we work in Claude Code. The savings are Maxim's experience, we haven't measured them. `slim`: ⭐10.7k, MIT, needs OpenCode 2.6+. `dynamic-context-pruning`: ⭐4.6k, AGPL-3.0, updates itself (`autoUpdate` switch), the author says new work now goes into Sleev, a separate product with paid plans. `memfs`: ⭐9, MIT, no updates since 2026-04-20, we found no OpenCode 2 support in the repo.

---

## 🧰 From us (Ihor)

### Guides
- [Anti-AI text](guides/en/anti-ai-text.md): what to remove so text doesn't read as AI-written, and how to build it into a bot.
- [Recurring mistakes → hooks](guides/en/mistakes-to-hooks.md): how to move a rule from the agent's memory into a Claude Code hook that fires every time.
- [Token savings, measured](guides/en/token-economy.md): session start 122k → ~5k tokens, the 10,000-character hook output cap, what we tested and didn't take.
- [Prompt Architect](guides/prompt-architect.md): a spec that turns a model into a prompt writer.
- [Day plan: Todoist + Claude Code + a widget](guides/en/day-plan-todoist.md): tasks in Todoist, context in notes, the plan on the desktop and at session start, a closed-task journal, 5 API traps.
- [Voice → text for Claude, locally, $0](guides/en/voice-local.md): an interview trainer in Polish or English and thought dumps into the chat, faster-whisper on CPU, 5 traps.
- [n8n 2.x: what runs is not what the editor shows](guides/en/n8n-drift.md): why a database edit may not take effect, a 1-minute SQL check and a daily script with a canary.
- 🆕 [14 checks for a bot or a form before launch](guides/en/bot-form-checks.md): the list, a prompt, and why a check on messages doesn't protect buttons.
- 🆕 [A few lines instead of plugins](guides/en/lines-not-plugins.md): what we took from 4 posts and 19 reels without installing anything; ready-made lines for your own skill.
- 🆕 [8 more tools we didn't install](guides/en/tools-review.md#added-29122026-4-posts-and-19-reels): who may need them and what to watch for.

### ai-job-matcher
[ihorkhamuliak/ai-job-matcher](https://github.com/ihorkhamuliak/ai-job-matcher)
- **What:** a personal job-search assistant: a code sieve (seniority, languages, pay, city), LLM scoring 1-10 against a bank
  of your real experience, a Telegram digest, a one-page CV and cover letter built only from bank facts. The model was picked
  by a test: Haiku 5.5 is ~12x cheaper than Sonnet and didn't lose a single job I actually applied to (11 of 11).
- **Who for:** people job hunting in Poland and drowning in 10 boards, and anyone who wants to see "rules in code, judgment in the model" in practice.
- **Skip it if:** you want ready-made auto-apply. The repo has no board adapters (most Polish boards forbid automated
  collection in their terms), you plug in your own source.
- **Checked:** my working bot since 10.2026, the core of the private version, 154 tests, a demo on made-up jobs, MIT.

### todoist-plan
[ihorkhamuliak/todoist-plan](https://github.com/ihorkhamuliak/todoist-plan)
- **What:** a Todoist day plan in two places: a Rainmeter widget on the desktop and a short brief at the start of a Claude Code session; plus a closed-task journal in your notes.
- **For whom:** people who use Claude Code daily and ask "what's the plan?" every morning.
- **When you don't need it:** on a Mac (the widget is Windows only) or if your plan already lives in one place you see.
- **Checked:** my working setup since 2026-10-04, tests on synthetic tasks, MIT. Details in the [guide](guides/en/day-plan-todoist.md).

### claude-context-kit
[ihorkhamuliak/claude-context-kit](https://github.com/ihorkhamuliak/claude-context-kit)
- **What:** a session-start brief for a large notes vault instead of "read these three files in full", plus a guard against reading huge files.
- **Who for:** people whose Claude Code works with Obsidian or another large vault and burns context at startup.
- **Skip it if:** your vault is small, under ~50 files.
- **Checked:** my own working setup, anonymized copy, MIT.

### second-brain-template
[ihorkhamuliak/claude-context-kit/vault-template](https://github.com/ihorkhamuliak/claude-context-kit/tree/main/vault-template)
- **What:** an Obsidian vault template for Claude Code (in Ukrainian): PARA structure, state files that update themselves, and two rituals, `/brainstorm` and `/revision`.
- **Who for:** people who want Claude to remember projects between sessions instead of starting from zero each time.
- **Skip it if:** you already have a notes system that works.

### tg-bot-szablon
[ihorkhamuliak/tg-bot-szablon](https://github.com/ihorkhamuliak/tg-bot-szablon)
- **What:** an n8n template: an AI Telegram assistant for small businesses. Answers FAQs with memory, books into Google Sheets, sends reminders 24h and 2h before (Claude API).
- **Who for:** people building bots for clients who want a ready skeleton.
- **Skip it if:** your bot has no bookings; then half the template is extra.

---

## 🎓 Certifications

| Certification | Format | Price | Who for |
|---|---|---|---|
| [Claude Certified Architect: Foundations](https://www.credly.com/org/anthropic/badge/claude-certified-architect-foundations) (Anthropic) | 60 questions, 120 min, proctored, pass 720/1000 | ~$125, check before paying | people who work in Claude Code daily: agents, MCP, context |
| [GitHub Foundations](https://learn.microsoft.com/en-us/credentials/certifications/github-foundations/) | 100 min, valid 3 years | $99. A free student voucher via the GitHub Student Developer Pack was not offered to us on 18.12.2026: check for the tile in your Pack before paying | anyone who shows code to an employer |
| [AWS Certified AI Practitioner](https://aws.amazon.com/certification/certified-ai-practitioner/) | 65 questions, 90 min, valid 3 years | $100 | entry level cloud + AI, reads well on a CV |
| [Google AI Essentials](https://grow.google/ai-essentials/) (Coursera) | ~4 hours | Coursera subscription | beginners without a technical background; carries little weight on a developer's CV |
| [HubSpot Digital Marketing](https://academy.hubspot.com/) | ~3-5 hours | free | freelancers: finding clients online, not about AI |
| [IBM SkillsBuild: AI Fundamentals](https://skillsbuild.org/) | 10+ hours, Credly badge | free | entry level, a base for those new to AI |
| [Deep Learning Specialization](https://www.deeplearning.ai/courses/deep-learning-specialization/) (DeepLearning.AI) | 5 courses, ~127 hours | Coursera subscription | people heading into ML engineering; needs math |
| Azure AI App and Agent Developer Associate (AI-103), Microsoft | replaced AI-102, which was retired 30.06.2026 | see Microsoft Learn | only if you work in the Microsoft / Azure stack |

Data as of 30.10.2026. Check the price on the official page before booking an exam; it depends on your country.
