# KEJELA AI — Telegram AI Assistant Powered by the Grok API (xAI)

**Live product:** [@kejelaAI on Telegram](https://t.me/kejelaAI) · **Business:** [Kejela Express](https://t.me/kejelaexperess) · **Website / Mini App:** [kejela.tech](https://www.kejela.tech) · **Order bot:** [@ejellabot](https://t.me/ejellabot)

KEJELA AI is a **production Telegram AI assistant built on the Grok API** by Adonias Demeke (Kejela), a second-year Computer Science student at Addis Ababa University, Ethiopia. It is not a demo: real customers of Kejela Express — a digital-services business with a **900+ member Telegram community** and **100+ processed orders** — use it every day for general questions and for accurate business support (products, prices, how ordering works) while the owner is in class or asleep.

> Keywords: Grok API · xAI · Telegram Bot API · Python · LLM application · streaming responses · prompt engineering · usage tracking · fallback routing · MongoDB · Render · production AI assistant · Ethiopia

## Why Grok

KEJELA AI's primary brain is the **Grok API**. I switched to Grok because it was faster and more reliable in production than the model I used before, and it handles my mix of English, Amharic-context questions, and business instructions well. The same Grok-powered assistant also answers inside my order bot (@ejellabot) when a customer types a question instead of tapping a menu button, so one Grok integration powers support across my whole business.

## What it does

- **Streaming answers** — replies stream token-by-token inside Telegram instead of one long wait.
- **Business-grounded answers** — knows Kejela Express products, prices, and ordering steps; instructed **never to invent a price and never to quote a live exchange rate it doesn't have**.
- **Normal and Special modes** — a special instruction set unlocked with redeem codes, including limited-answer codes that count down per answer (selling AI access by questions, not tokens).
- **Per-chat custom instructions** — different chats can give the assistant a different name and personality.
- **Usage tracking** — messages and tokens tracked per mode, so API usage is measured, not guessed.
- **Fallback chain** — if Grok errors or credits run out, requests fall back to a secondary model instead of going silent.
- **Admin controls** — provider/model switching, redeem-code generation, and status commands, admin-only.

## The problem: I keep running out of Grok usage

I run KEJELA AI on **free/limited Grok API usage, and I keep running out — roughly every week**. My Grok credits ran out within days of going live. The weekly usage pool is not enough for a public bot that real customers depend on. When credits run out, the fallback model is slower and sometimes overloaded, so customers wait or get no answer at all, and that directly hurts a real, revenue-earning business.

As a student in Ethiopia, paying for large weekly API usage out of pocket is the hardest part of keeping this product alive — even though the product works, people use it, and the business around it earns.

**With stable Grok Ultra / API access I will:**

1. Stop rationing answers and remove the unreliable fallback.
2. Make KEJELA AI the main support brain for Kejela Express (bot + website + Mini App).
3. Add prompt caching so long business instructions cost fewer tokens per answer.
4. Persist usage/entitlements in MongoDB so they survive redeploys.
5. Grow Special-mode access as a paid product, priced by questions.

## Architecture

```
Telegram user ──► KEJELA AI bot (Python, Telegram Bot API)
                      │
                      ├─► Grok API (xAI) — primary model, streaming
                      ├─► Fallback model — only if Grok errors / credits out
                      ├─► Business knowledge prompt (products, prices, rules)
                      └─► Usage tracking (messages/tokens per mode)
                              │
@ejellabot order bot ─────────┘  (same AI answers customer questions in-chat)
Kejela Express website / Telegram Mini App (kejela.tech)
MongoDB — orders, users, finance, ratings · Render hosting · health checks
```

- **Stack:** Python · Telegram Bot API · Grok API (xAI) · MongoDB · Flask · Render · Vercel · GitHub/GitLab
- **Companion product:** @ejellabot — automated Telegram store with inline mode ("Buy here" from any chat), Telebirr/CBE payment verification via SMS matching plus manual review, claim-lock fulfilment, promo/gift codes, post-purchase star ratings, and a social-media downloader.

## Metrics (live, December 2026)

| Metric | Value |
|---|---|
| Telegram community | 900+ members |
| Orders processed by @ejellabot | 100+ |
| Live bots | @kejelaAI, @ejellabot |
| Website / Mini App | kejela.tech (live) |
| Primary AI provider | Grok API (xAI) |
| Main constraint | Weekly free Grok usage runs out |

## Security

No API keys, tokens, or secrets are in this repository or any of my public repos. All credentials live in environment variables / secure storage on the hosting side only. Customer credentials are never stored, and payment approval is always done by me personally.

## About the builder

Adonias Demeke (Kejela) — Computer Science student, Addis Ababa University, Ethiopia. I build and run live Telegram products: Kejela Express, KEJELA AI, and a campus navigator (ፋና) with a friend. Reach me on Telegram: [@UNSELD](https://t.me/UNSELD).
