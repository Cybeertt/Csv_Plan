# ABOUT.md

## Why this role

I like working with messy, real-world data. AgentCollect cares about being right instead of just finding something — that's how I think too. Handling "I don't know" well is harder than making up an answer, and that's what makes a real product actually work.

## How I work with AI tools

I use Trae, Claude 3.5 Sonnet, and GitHub Copilot.

I treat AI like a fast junior dev who types really quickly. I keep control of:
- The architecture (how things fit together)
- Edge cases (what breaks)
- Compliance rules (what we can't do)

I let AI handle:
- Boilerplate code
- Data mapping
- Syntax generation

I override AI when it gets too optimistic about error handling or security.

## My last project

**One problem I had to figure out:**

We needed to "flag suspicious transactions" but nobody defined what "suspicious" meant. I sat with the risk team and looked at 50 past manual rejections. We turned a vague idea into three clear rules and one ML score.

**One tradeoff I made:**

We ran a heavy data job right away instead of putting it in a queue. This made the app slower (800ms more) but kept the frontend simple and avoided race conditions. Good trade because only 10 people used the internal tool.

**One mistake I fixed:**

I added a third-party API without timeouts. When it slowed down, it blocked all our workers. I rolled back immediately, added Circuit Breakers and hard timeouts. Now I always check for timeouts in code reviews.

**One code review that changed my mind:**

I wrote a generic data layer to support "future sources." A reviewer said it made debugging current sources harder. I ripped it out and kept code simple (WET) until we actually needed a third source.

## What I'd improve about this challenge

I liked that CLAUDE.md said "do not hallucinate." For next time, add rate-limiting to the mock providers (like random 429 errors). It would test how people handle retries and backoff — that matters in real data pipelines.