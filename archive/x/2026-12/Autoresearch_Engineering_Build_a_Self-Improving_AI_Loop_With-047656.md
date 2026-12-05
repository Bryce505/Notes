# Autoresearch Engineering: Build a Self-Improving AI Loop With Gemini 4 Neon (Full Course)

- 原文链接：https://x.com/Argona0x/status/2127730480871047656?a=-MkvakGVLgBzLcLwvGw&s=19
- 作者：Argona @Argona0x
- 发布时间：2026-12-01
- 剪藏时间：2026-12-05 15:42

---

most people still sit in a chat window babysitting AI one prompt at a time.

you write a prompt, get a flat first draft, tweak a few words yourself, and hit enter twenty more times

or you keep telling the chat to "make it better" until it breaks the parts that already worked

this 8-step course turns Gemini 4 Neon into a self-improving loop on your own laptop. you set the goal once, hit run, and let it test 50 to 100 real versions until only the best one stays.

[图片]

if you think autonomous AI loops are only for researchers with giant server farms, i thought the same thing a few months ago.

then Google shipped Gemini 4 Neon, and running a hundred tries stopped costing a fortune. in that live run above, Neon hit 92% of its total gain in 52 minutes for $1.74. that reached the same ceiling 7.6× cheaper than Fable 5.2 and finished 1.76× stronger than Claude Opus 5.5.

the same loop works on normal hardware too. one solo builder ran it on a regular MacBook for $0 and beat Apple's built-in autocorrect. his loop cut typing mistakes by 91.02% against Apple's 49.66%.

you do not need a coding background or rented servers to run this tonight. ten minutes of setup, and every prompt, landing page, cold email, or slow script you keep fixing by hand can test and upgrade itself.

in this course, i'll walk you through the whole setup from scratch:

01. how autoresearch works in plain English

02. why Gemini 4 Neon makes this dirt-cheap

03. 6 everyday things you can self-improve tonight

04. set up Google Antigravity and Neon in 3 minutes

05. build your first 3-file loop in 5 minutes

06. 3 simple guardrails so the agent never cheats

07. 4 ready-to-paste loops for prompts, pages, code, and copy

08. 5 mistakes that break every loop and honest limits

before we start, follow me on X and join my Telegram channel where i post more AI content every day. both are free.

X: https://x.com/Argona0x

Telegram: https://t.me/+r0clI4-MMC03ZjAy

[图片]

01. how autoresearch works in plain English

an AI model in a chat window has no way to know if its latest edit helped. you ask for a rewrite, it guesses, and you end up reading twenty drafts yourself to pick one.

autoresearch cuts you out of that busywork. you put your draft next to a fixed checklist or test that outputs one clear score, and let Gemini 4 Neon run dozens of small edits on its own. every edit that beats the current best score gets kept. every edit that drops gets undone automatically.

Andrej Karpathy kicked off this wave in March 2026 with karpathy/autoresearch, now past 100,000 GitHub stars, because the whole setup fits inside one small folder with three parts.

what to improve: one file the AI can edit, like a prompt, a landing page, an email template, or a script.

how to grade it: a locked checklist or test that scores each try with one clear number. the AI reads the score and can never touch the rules.

the loop rules: a short instructions file telling the AI to try one small change per round, keep it if the score climbs, roll it back if it drops, and keep running without stopping to ask you.

every round works like a one-way ratchet. bad ideas disappear right away, and small wins stack on top of each other until round 20 looks nothing like round one.

[图片]

[图片]

02. why Gemini 4 Neon makes this dirt-cheap

running 50 to 100 tries in a row used to eat through an AI plan before lunch.

Gemini 4 Neon came out on November 18, 2026, and changed the math. whenever Neon re-reads the same folder rules inside a 5-minute window, Google charges $0.15 per million cached tokens, a 95% discount off the regular $3 rate.

a normal laptop checklist finishes in 10 to 45 seconds. that keeps your folder warm on the 95% discount from round 1 to round 100.

Gemini 4 Neon API: $4.65 for 100 rounds on cached context at 110 tokens per second.

Google AI Pro plan: $19.99 a month in Google Antigravity, so daily loops cost $0 extra.

strict constraint obedience: Neon follows "do not touch" rules instead of quietly bending your checklist to fake a pass.

[图片]

you can already see this working outside research labs.

Shopify CEO Tobi Lütke pointed the same kind of loop at Shopify's store-page engine with 974 existing tests locked in place. it cut render time by 53% without breaking a single test.

on a regular MacBook at $0 server cost, `@anshuc` tuned a local autocorrect model from scratch. it cut typing errors by 91.02%, nearly doubling Apple's 49.66%.

[图片]

a hundred real tests cost less than a coffee now. guessing by hand stops making sense.

[图片]

03. 6 everyday things you can self-improve tonight

if your laptop can grade a draft in under a minute, you can put it in a self-improving loop. no rented servers and no math degree.

prompts and AI agents: test your prompt on 20 real cases until replies match your format.

landing pages and slow scripts: tighten layouts or speed up sluggish code while every test stays green.

outreach and content hooks: grade cold emails or video openers on a 10-point rubric until filler is gone.

web scrapers and automations: run brittle extractors on saved pages until every field parses cleanly.

search and research setups: trim bloated tool calls so your agent gets the same answer for half the tokens.

local models and trading rules: tune a small model on your MacBook or test strategy rules on unseen past weeks.

fast checks are the whole game. when one round takes 15 to 45 seconds, you see real progress in ten minutes while Neon stays inside its 95% cache discount.

[图片]

[图片]

04. set up Google Antigravity and Neon in 3 minutes

close the regular Gemini browser tab first. a web chat cannot edit local files, roll back bad drafts, or run your checklist on its own.

use Google Antigravity, Google's desktop app and command-line runner built for Gemini 4 Neon.

download the app from the Google Antigravity download page and sign in with a Google AI Pro plan at $19.99 a month, or plug in a Gemini API key for pay-as-you-go billing.

open any empty folder on your laptop, pick Gemini 4 Neon as your model, and set thinking effort to High.

if you prefer the terminal, launch the exact same setup with one short command.

[图片]

a few Neon quirks are worth knowing before you burn your quota:

stay on High, skip xhigh: Antigravity starts on Medium, so bump it to High right away. pushing it to `xhigh` burns roughly 70% more budget for almost no extra gain on normal loops.

drop old Gemini flags: if you bring over an older Gemini 3 API script, strip out the old `thinking_budget` field or Google rejects the call.

start fresh between phases: after 15 to 20 rounds, ask Neon for a 15-line summary and open a fresh session. compacting mid-run wipes the 95% cache discount.

Philipp Schmid from Google DeepMind posted a short list of daily Neon habits that keeps your plan from draining early.

[图片]

[图片]

05. build your first 3-file loop in 5 minutes

you do not need to write any code. paste one prompt into Antigravity and let Gemini 4 Neon build the whole folder for you.

the setup lives in one folder with three working files and a score log.

[图片]

[图片]

start with something you tweak every week, like a prompt or cold email.

drop your draft into the bracket below and paste this into Google Antigravity on Gemini 4 Neon `High`.

[图片]

run a 30-second smoke test before launching the real loop. ask Antigravity to score your starting draft once, then make one deliberately awful edit to confirm the score drops and snaps right back to your baseline.

once that passes, send one line to kick off the run.

[图片]

five minutes later you have a full log of every try and a winning draft that beat your own locked checklist.

[图片]

06. 3 simple guardrails so the agent never cheats

two things usually scare people away from autonomous loops. either the agent cheats the test, or it spins in circles and drains their plan.

three simple rules kill both problems before round one.

keep the grader locked: mark your grading file read-only and tell the agent to check that it is untouched before saving a win. if an AI can edit the ruler, it will rewrite the ruler to print 100 out of 100.

cap every run hard: limit each session to 15 to 20 tries, set a 60-second timeout per check, and stop early after 5 misses in a row. even on the paid API, a 20-round sprint costs under a dollar.

hold back a hidden final check: keep 5 to 10 fresh test cases outside the folder where the agent can never look. run your final winner on those unseen cases at the end so you know it improved instead of memorizing your test.

borrow one last rule from Karpathy to keep your work clean. simpler wins always beat bloated ones. if a shorter draft ties the top score, keep the shorter version. if a messy rewrite adds less than 2 points, throw it out.

[图片]

07. 4 ready-to-paste loops for prompts, pages, code, and copy

once your first loop works, you do not need to rebuild anything. swap the target file and reuse the exact same folder for the rest of your work.

copy any of these four starters straight into Google Antigravity on Gemini 4 Neon `High`.

1. prompt and AI skill upgrader

[图片]

2. landing page visual and speed loop

Gemini 4 Neon can read real screenshots inside tool runs, so the loop looks at the rendered page instead of guessing from raw code.

[图片]

3. slow script or automation speedup

[图片]

4. cold outreach and hook tuner

[图片]

[图片]

08. 5 mistakes that break every loop and honest limits

a crisp checklist feels like cheating, and a sloppy setup wastes an afternoon. watch for these five traps.

starting with a vague goal: telling an agent to "make it better" burns every round. turn your taste into one clear score out of 100, or a plain pass or fail, before you start.

letting the agent edit the grader: keep the grading file read-only and separate from the file the agent edits.

running checks slower than 5 minutes: once a check passes 5 minutes, Neon's 95% cache expires between turns and API costs jump 20x. keep every test under 60 seconds.

burning quota on xhigh: stick to `High` for loops and cap runs at 15 to 20 rounds so your $19.99 Pro plan stays inside its rolling window.

using loops for pure taste: brand voice, original art direction, and big product calls still need a human. loops crush anything you can measure and stall the second there is no clear ruler.

[图片]

[图片]

the shift

most people still stop after one chat reply and call it a day.

once you put a locked score next to your draft, you stop guessing by hand and start letting the model run fifty real tries while you do something else.

[图片]

Andrej Karpathy laid out the real AI gap in October 2026. billions have not touched AI at all, roughly a billion chat with it casually, twenty million build with agents, and only about five thousand run self-improving loops.

the barrier is no longer hardware or code. pick one prompt or slow script you keep fixing by hand, lock a thirty-second checklist next to it, and let Gemini 4 Neon run 15 rounds on `High` tonight.

if you want to stay up to date with everything happening in AI, follow me on X and Telegram:

X: https://x.com/Argona0x

Telegram: https://t.me/+r0clI4-MMC03ZjAy
