# StartupRobos

AI team that builds and runs businesses for you. You just talk.

## 3 Steps

1. **[Use this template](https://github.com/Robo-Co-op/StartupRobos/generate)** to create your own repo
2. **Open it in [Claude Code](https://claude.ai/download)**
3. **Say:** _"I want to startup. https://github.com/YourUserName/StartupRobos/"_

Done. The AI picks businesses, sets up infra, and starts building.

> ⚠️ **Don't work directly in the upstream `Robo-Co-op/StartupRobos` repo.**
> That's the framework. Your businesses live in *your* template instance. See [Why?](#why-use-this-template-not-fork-or-clone) below.

📘 For the latest Small Digital Business Playbooks and operator guides, see [Co-op Lab on Notion](https://robocoop.notion.site/cooplab).

---

## What happens next

Claude Code opens and asks what languages you speak. The CEO picks 3 starter businesses. CxO agents build and run them. You check in when you want.

### V2: Open Model Architecture

V2 uses open-weight models via [OpenRouter](https://openrouter.ai) instead of Anthropic APIs, reducing cost from ~$3/person/month to ~$0.1-0.5/person/month (10-30x cheaper).

| Tier | Tasks | Default Model |
|------|-------|---------------|
| High | CEO strategy, pivot decisions | Kimi K2.6 |
| Low | CxO execution, research, ops | DeepSeek V4 Flash |

Models are automatically optimized weekly — a cron job evaluates candidates against a golden task set and selects the cheapest model that passes quality gates. See `/dashboard/models` for selection history.

### Default businesses (all $0 to start)

| Type | What | Revenue |
|------|------|---------|
| Affiliate/SEO | Multi-language review sites | Affiliate commissions |
| Digital Products | Templates, ebooks on Gumroad | Direct sales |
| Games + Ads | HTML5 games with AdSense | Ad revenue |

New business types can be added by the CEO agent or proposed by you. They live under `businesses/` in your instance.

---

## Requirements

- [Claude Code](https://claude.ai/download) (`npm i -g @anthropic-ai/claude-code`)
- OpenRouter API key ([openrouter.ai](https://openrouter.ai/keys)) — primary LLM provider
- GitHub account
- Free tier works for: Supabase, Vercel, Gumroad
- Optional: Anthropic API key (fallback only)

---

## Setup: Supabase & Vercel (guided-manual)

The init script (`bash scripts/init-operator.sh`) walks you through these, or do them by hand:

### Supabase

1. Create a free project at [supabase.com](https://supabase.com)
2. **SQL Editor** → paste `supabase/schema.sql` → **Run**
3. **SQL Editor** → paste `supabase/migrations/001_spend_budget_rpc.sql` → **Run**
4. **Settings > API** → copy Project URL, anon key, service role key

### Environment

```bash
cp .env.example .env.local
# Fill in Supabase keys + OpenRouter API key
# Generate secrets: openssl rand -hex 32
```

### Vercel

```bash
npx vercel          # Link to your Vercel project
npx vercel env add  # Add each key from .env.local
npx vercel --prod   # Deploy
```

Daily heartbeats (Vercel Cron) keep agents running even when you're offline. Reports go to the operator by email. Mission Control dashboard at `/dashboard` shows everything live.

---

## Budget

V2 runs on open-weight models via OpenRouter. A typical 3-business setup costs ~$0.1-0.5/person/month.

| Tier | Default Model | Pricing (per MTok) |
|------|---------------|-------------------|
| High (CEO, pivots) | Kimi K2.6 | ~$0.20 in / $0.60 out |
| Low (CxOs, research) | DeepSeek V4 Flash | ~$0.10 in / $0.20 out |

Models are selected by the weekly optimizer — no manual tuning needed. The Anthropic code path remains as infrastructure fallback but is not used by default.

---

## Architecture & Design Decisions

### Why "Use this template" (not fork or clone)?

**StartupRobos is a framework, not a single-business template.**

- One StartupRobos instance = one operator = N businesses run by the shared CxO team.
- Your businesses live under `businesses/<slug>/` inside *your* instance.
- **Do NOT copy `.claude/agents/`, `AGENTS.md`, or `src/lib/agent/` into a standalone repo.** You'll waste weeks and lose upstream improvements.

```
❌ Wrong:   robo-match-standalone-repo (re-implements CxO prompts)
✅ Right:   my-startuprobos/businesses/robo-match/  (uses shared CxOs)
```

| | Template clone | Fork |
|--|---------------|------|
| Setup scripts run cleanly | ✅ | ⚠️ references remain |
| History is yours | ✅ | ❌ (carries upstream history) |
| Can pull upstream fixes later | ✅ `git remote add upstream …` | ✅ |

The OpenFisca project (our design inspiration) learned this the hard way and [explicitly warns against forking](https://github.com/openfisca/country-template).

### Staying up to date with upstream

```bash
git remote add upstream https://github.com/Robo-Co-op/StartupRobos.git
git fetch upstream
git merge upstream/main
```

---

## Adding a new business (for contributors)

1. Copy `businesses/_template/` to `businesses/<your-business-slug>/`
2. Fill in `businesses/<your-business-slug>/README.md` following the template
3. Use the existing CxO pattern from `src/lib/agent/` — do **not** duplicate it
4. Register the business type in `src/lib/dashboard/queries.ts` if new agent task types are introduced
5. Update `memory/MEMORY.md` with the business context

**Do not create a standalone repo for a single business.** A business is not a framework.

## License

MIT — template freely. Upstream improvements welcome.
