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

### Claude Code 2.1.339: Novinky v ovládání a vylepšení pro VS Code 🚀 | Claude Code 2.1.339: Remote control and VS Code polish 🚀

_Claude Code v2.1.339 — 2026-12-08_

## Claude Code 2.1.339: Novinky v ovládání a vylepšení pro VS Code 🚀

**TL;DR** — Tato aktualizace přináší vzdálené ovládání, podporu modelu Haiku 3.5 a velkou nálož oprav pro plynulejší práci.

**⭐ Hlavní novinka**
Nové „Vzdálené ovládání“ (Remote Control) a příkazy `/background` a `/fork` vám umožní efektivněji spravovat úlohy přímo v Code Mode a sledovat jejich výstup v reálném čase.

**Co je nového**
*   Podpora modelu Haiku 3.5 na Bedrocku, Vertexu a Foundry.
*   Chytřejší dialogy při přepínání mezi účty a organizacemi.
*   Vylepšené rozhraní ve VS Code: vyhledávání v chatu, návrhy úloh a lepší správa relací.
*   Opravy stability, včetně lepších oprav souborů s různými konci řádků (CRLF/LF) a spolehlivější práce s vícenásobným vložením textu.

**Proč vás to bude zajímat**
Claude Code je nyní stabilnější, lépe spolupracuje s vaším prostředím a dává vám větší kontrolu nad tím, jak běží vaše automatizované úlohy.

Ať se vám dnes skvěle kóduje!

---

## Claude Code 2.1.339: Remote control and VS Code polish 🚀

**TL;DR** — This release brings Remote Control, Haiku 3.5 support, and a massive list of fixes to make your workflow smoother.

**⭐ Highlight of the release**
We’ve added Remote Control, along with `/background` and `/fork` commands, giving you real-time visibility and better management for your long-running tasks in Code Mode.

**What's new**
*   Haiku 3.5 is now available via Bedrock, Vertex, and Foundry.
*   Smarter account-switching prompts to keep your sessions organized.
*   Major VS Code improvements, including in-chat search, task suggestions, and a more responsive UI.
*   A huge batch of stability fixes, ranging from better line-ending handling to improved session persistence during reloads.

**Why you'll care**
Everything feels snappier and more reliable, especially if you use VS Code or run background tasks that need constant monitoring.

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
