# 📰 Claude Code Daily Digest

> I got tired of reading changelogs, so I taught an AI to read them for me — and email me the good parts every morning.

This repo is a tiny, fully automated newsletter. Every day a GitHub Action checks the [Claude Code](https://github.com/anthropics/claude-code) changelog. When there's a new release, an LLM (via [OpenRouter](https://openrouter.ai)) rewrites the notes as a friendly digest, emails it to me through [Resend](https://resend.com), and commits it here as a permanent archive.

No servers. No cost beyond pennies of tokens. Just a robot doing my reading for me. ☕

## ✨ How it works

```
GitHub Action (daily cron)
  └─ fetch CHANGELOG.md from anthropics/claude-code
       └─ new version? ── no ─► stop quietly
              │ yes
              ▼
        LLM writes a friendly digest (OpenRouter)
              ▼
        email it (Resend)  +  commit it to /digests
```

## 📬 Latest digest

<!-- LATEST:START -->

### Claude Code 2.1.352: Vylepšené revize kódu a lepší správa nástrojů 🛠️ | Claude Code 2.1.352: Stacked reviews and refined control 🛠️

_Claude Code v2.1.352 — 2026-12-18_

## Claude Code 2.1.352: Vylepšené revize kódu a lepší správa nástrojů 🛠️

**TL;DR** — Nová verze přináší podporu pro hromadné revize kódu napříč větvemi, lepší správu pluginů a řadu oprav pro hladší vývojářský zážitek.

**⭐ Highlight of the release**
Nyní můžete použít `/code-review --stack` pro revizi celé řady navazujících větví najednou. Claude automaticky seskupí nálezy podle větví a při použití `--comment` je rozešle do příslušných pull requestů.

**What's new**
* **Chytřejší správa:** Nastavení nyní umožňuje definovat pravidla (deny/ask) pro konkrétní parametry MCP nástrojů.
* **Organizační kontrola:** Správci mohou uživatele přesměrovat na ověřené kopie pluginů z vlastního marketplace.
* **Lepší přehled:** Příkaz `/diff` nově podporuje karty pro více repozitářů v jedné relaci.
* **Výkon a stabilita:** Rychlý režim (`/fast`) je dostupný pro modely Opus 5.5 a Fable na Google Cloud, přibyla podpora Rustu pro `claude-api` a opravena byla řada chyb v chování terminálu i VS Code.

**Why you'll care**
Vaše workflow bude díky podpoře stacked PRs a robustnější správě nastavení mnohem čistší a méně náchylné k chybám.

Ať se vám dnes v kódu daří!

---

## Claude Code 2.1.352: Stacked reviews and refined control 🛠️

**TL;DR** — This release introduces stacked branch reviews, enhanced MCP tool configuration, and a wide range of stability fixes to streamline your development flow.

**⭐ Highlight of the release**
The new `/code-review --stack` command allows you to review a branch along with its stacked dependencies in one go, with findings grouped by branch or posted as individual PR comments.

**What's new**
* **Granular Control:** You can now set `deny` or `ask` rules for specific parameters within MCP tools (e.g., restricting repository access).
* **Plugin Management:** Organizations can now redirect users to vetted plugin versions from a managed marketplace while preserving settings.
* **Improved Navigation:** `/diff` now uses tabs to manage multiple repositories within a single session.
* **Performance & Polish:** Fast mode is now available for Opus 5.5 and Fable on Google Cloud, Rust support is integrated into `claude-api`, and we've squashed dozens of bugs across the CLI, VS Code, and web sessions.

**Why you'll care**
These updates make working with complex branch structures and shared tool configurations significantly more reliable and intuitive.

Happy coding!

<!-- LATEST:END -->

Browse every past edition in [`/digests`](./digests).

## 🛠️ Run it yourself

1. Fork this repo.
2. Add **Actions secrets** (`Settings → Secrets and variables → Actions`):
   - `OPENROUTER_API_KEY` — from openrouter.ai
   - `RESEND_API_KEY` — from resend.com
   - `MAIL_TO` — where the digest is sent
3. (Optional) Add **Actions variables**: `OPENROUTER_MODEL`, `MAIL_FROM`.
4. Under **Settings → Actions → General → Workflow permissions**, choose **Read and write** so the action can commit each new digest back.
5. Enable Actions, then run **Daily Claude Code Digest → Run workflow** to test.

### 🔑 Getting your keys

- **`OPENROUTER_API_KEY`** — sign up at [openrouter.ai](https://openrouter.ai), open **Keys → Create Key**, and copy the `sk-or-...` value. Add a little credit (the flash models cost a fraction of a cent per digest).
- **`RESEND_API_KEY`** — sign up at [resend.com](https://resend.com), open **API Keys → Create API Key** (permission: *Sending access*), and copy the `re_...` value. It's shown only once.
- **`MAIL_TO`** — the address that receives the digest. On Resend's free tier (no custom domain) you can only send to the email you registered your Resend account with, so use that one to start.

The default sender is `onboarding@resend.dev` (Resend's free-tier address), so you don't need `MAIL_FROM` or a verified domain to get going. Free tier covers 100 emails/day — plenty for one daily digest. Keep every key in GitHub Secrets, never in the code.

Local run (to test before scheduling):

```bash
pip install -r requirements-dev.txt
pytest
```

To run the digest end-to-end locally you must set the environment variables yourself (there's no `.env` auto-loader — `.env.example` just documents what's needed):

```bash
export OPENROUTER_API_KEY=... RESEND_API_KEY=... MAIL_TO=you@example.com
python -m src.main
```

On Windows PowerShell: `$env:OPENROUTER_API_KEY="..."` (etc.) then `python -m src.main`.

## 🧱 Tech

Python · OpenRouter · Resend · GitHub Actions. Tested with `pytest`; every network call is injectable so the suite runs offline.

---

Built by Iva Fischerova.
