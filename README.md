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

### Chytřejší mazání v Git Bash na Windows 🧹 | Smarter file cleanup for Windows Git Bash 🧹

_Claude Code v2.1.358 — 2026-12-24_

## Chytřejší mazání v Git Bash na Windows 🧹

**TL;DR** — Claude Code nyní lépe rozumí příkazům pro mazání souborů v prostředí Git Bash na Windows.

**⭐ Hlavní novinka**
Claude Code už nebude zbytečně váhat nebo odmítat provedení příkazů typu `rm -rf *` v rámci zřetězených příkazů v Git Bash.

**Co je nového**
* Vylepšili jsme automatický režim, aby správně rozpoznal cíle mazání i v komplexnějších skriptech.
* Claude nyní bezpečněji a sebejistěji provádí příkazy jako `cd out && rm -rf *` bez nutnosti vás ručně zastavovat.

**Proč vás to zajímá**
Ušetříte čas při čištění sestavení a údržbě projektu, protože Claude vás nebude zbytečně přerušovat u rutinních úkolů.

Užijte si plynulejší kódování!

---

## Smarter file cleanup for Windows Git Bash 🧹

**TL;DR** — Claude Code is now much smoother at handling file deletion commands within Git Bash on Windows.

**⭐ Highlight of the release**
Claude Code now intelligently recognizes and executes cleanup commands like `rm -rf *` inside chained shell scripts without unnecessary hesitation.

**What's new**
* Improved the auto mode to correctly identify deletion targets in Git Bash environments.
* Claude will no longer block or ask for confirmation on standard cleanup patterns like `cd out && rm -rf *`.

**Why you'll care**
Your build and maintenance tasks will run much faster now that Claude can handle routine file cleanup tasks without interrupting your flow.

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
