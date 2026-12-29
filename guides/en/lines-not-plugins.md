# A few lines instead of plugins

[Українська](../lines-not-plugins.md) | **English**

At the end of December we went through 4 posts and 19 reels about skills and plugins for Claude Code. We installed **zero new skills and plugins**.
Instead we took one thought from each and added it as lines to files we already have. A skill loads its description into every session; a line inside an existing skill doesn't add that.

**Who for:** people who already have their own skills or `CLAUDE.md`, where every new pack duplicates half of it.
**Not for you if:** you have no instructions of your own yet. Then start with one ready-made skill and see whether it helps.

## What we added

| Thought | From | Where it went | Why |
|---|---|---|---|
| Don't give the reviewer the author's explanations or self-assessment | [MengTo/Skills](https://github.com/MengTo/Skills), `iterate-until-verified` | the skeptic agent | it should look at the work, not trust a story about it |
| First retell the document in your own words | [elephant-goldfish-model](https://github.com/google/elephant-goldfish-model), Paraphrase First | the same agent, only for specs, estimates, letters | a wrong retelling means a stranger won't understand the document |
| A "deviated without explanation" status | the same repo, drift-report | the requirements table | you see what silently disappeared |
| Before an edit, find every place it touches; at the end, say what wasn't checked | [ponytail](https://github.com/DietrichGebert/ponytail) | the verification skill | neighboring files don't get forgotten |
| How many tokens each prompt and each skill used | [session-report](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/session-report) by Anthropic | one script, once a month | you see what is actually expensive |

## Ready-made lines

Copy whatever you're missing into your verification skill, agent or `CLAUDE.md`:

```
The reviewer gets: the task, the result, a list of deliberate deviations (what, and who decided).
It does not get: "why I did it this way" explanations or the author's self-assessment.
A deviation that isn't on the list is a defect.

A document for an outsider (spec, estimate, letter): first read only the document and retell in your own words
what the reader gets, for how much, by what date, what is not included. Then compare with the source.
Where the retelling is wrong or you had to guess, fix the text.

Requirement statuses: done / in progress / deliberately not (who decided) / deviated without explanation.
While there is even one "without explanation", the work isn't done.

Before an edit: find every place that calls or reads this. After: a separate line on what you did not check.
```

Why the list of deliberate deviations: a judge that doesn't know about a decision will call it a mistake. So we pass on the decision, but not the flattering description.

## The spending script

The session-report plugin contains a file, [`analyze-sessions.mjs`](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/session-report/skills/session-report/analyze-sessions.mjs).
It also works on its own, without the plugin: `node analyze-sessions.mjs --since 7d`. It reads Claude Code logs on your computer, writes nothing and doesn't use the network
(code read on 29.12.2026, commit `c9308d8`). Needs Node.js.

It showed us two things you can't see in `/usage`:
- the most expensive prompts are video breakdowns, 4-6 million input tokens each, even though over 90% comes from cache;
- one page-reading subagent used hundreds of thousands of tokens per call on average.

## How we decided

Three agents in different roles independently gave a verdict on every find, and a fourth looked for claims without proof in their answers.
One question: will working with the agent get better. The most common answer was "we already have this, it's missing one line".

_29.12.2026. This is our choice for our setup, not a rating of the repos themselves._
