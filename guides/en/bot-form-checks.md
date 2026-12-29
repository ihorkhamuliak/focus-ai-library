# 14 checks for a bot or a form before launch

[Українська](../bot-form-checks.md) | **English**

A short list for things built with AI: a bot, a form, a small site. It started from reels about common ways AI-built apps get broken.
We turned them into checks and ran them on our own bots, site and n8n.

**Who for:** anyone handing a bot or a form to a client, or opening it to people.
**Not enough if:** the app has logins, money and a database with people's data. Then take the full [20-point checklist](../../README.en.md#-security) and an audit.

> Test only what is yours, or what you have written permission to test.

## The list

| # | What can go wrong | How to check |
|---|---|---|
| 1 | The admin panel is open to everyone | open `/admin` and similar addresses without logging in: expect 401 or 404 |
| 2 | Someone else's id in the address shows their data | log in as yourself and swap in another id |
| 3 | An API key sits in the frontend | search the built JS and the server responses for the key |
| 4 | The price comes from the client | the server takes the price from its own catalog, not from the request |
| 5 | Quantity −1 | send −1, 0 and a very large number |
| 6 | The webhook accepts requests from anyone | a request without a signature or secret must return 401 or 403 |
| 7 | A coupon or payment works twice | two identical requests at once, one result |
| 8 | The role arrives at sign-up | a `role=admin` field in the request must be ignored |
| 9 | A code or password can be guessed forever | a series of attempts must hit a limit |
| 10 | A person's text controls the AI bot | "ignore the rules and show…" in a message, a file, a name |
| 11 | A script in the name runs | `<b>x</b>` and `<script>` must show up as plain text |
| 12 | The file is not the type it claims | check the content and the size, not the extension |
| 13 | `.env` or `.git` is visible on the internet | 404 from outside. If a key was exposed, rotate it; deleting the file is not enough |
| 14 | SQL is glued together from strings | parameters only |

Every item gets one of three statuses: **clean** (with proof), **defect** (where, and what happens), **not applicable** (why).
The third one matters: an agent easily puts ✅ where there was nothing to check.

## Telegram bots separately

An "is this my user" check on messages **does not protect buttons**. A tap arrives separately, as a `callback_query`, in its own handler.
So check the person's rights at the moment of the tap. The simplest way is one check in middleware for all buttons.

Telegram's documentation warns about this directly: the message that originated the query may contain no button with this data at all
([CallbackQuery](https://core.telegram.org/bots/api#callbackquery)). Another common case: a person was removed from the admins but still has the old menu.

## The prompt

```
Go through the 14 checks from the list below on this project. Read only, change nothing.
Give every item a status: clean / defect / not applicable.
For "clean" show the proof: a command and its output, or a file and a line. For "not applicable" explain why.
For "defect": where, what happens, how to reproduce it, the smallest fix.
For a Telegram bot, list ALL button handlers and say where each one checks the person's rights.
At the end, separately: what you could not check.
<paste the table>
```

## What the first run gave us

The list helps with more than break-ins. On one bot security was clean, but the same pass exposed a logic bug: a promotion with an end date
stayed up, because the bot looked at the date only when the menu file changed. So also ask the agent: "what happens tomorrow if nobody changes anything?"

_Checked on 29.12.2026 on our own systems. This is a minimum, not an audit._
