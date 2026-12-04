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

### Claude Code 2.1.336: Vylepšení pro týmy a hladší práce 🚀 | Claude Code 2.1.336: Enterprise polish and stability 🚀

_Claude Code v2.1.336 — 2026-12-04_

## Claude Code 2.1.336: Vylepšení pro týmy a hladší práce 🚀

**TL;DR** — Tato aktualizace přináší lepší podporu pro firemní správu, opravuje řadu chyb a zrychluje odezvu v terminálu i VS Code.

**⭐ Highlight of the release** — Vylepšená podpora pro organizace spravované přes Anthropic Enterprise Admin Console, včetně flexibilnějšího přihlašování a správy nastavení.

**What's new**
*   **Firemní správa:** Lepší integrace s podnikovými konzolemi, včetně podpory vlastních URL pro Bedrock a další cloudové platformy.
*   **Produktivita:** Vyhledávání v příkazech `/help` a přehlednější terminál s klikatelnými názvy souborů.
*   **Stabilita:** Oprava zamrzání při rozsáhlých úpravách kódu a lepší správa dlouhotrvajících procesů.
*   **VS Code:** Nové ovládací prvky v rozhraní, tlačítka pro rychlé akce a celkové zrychlení odezvy.

**Why you'll care**
Práce s Claude Code je teď stabilnější a předvídatelnější, a to zejména pokud pracujete v rámci firemních IT infrastruktur.

Ať se vám dnes v kódu daří!

---

## Claude Code 2.1.336: Enterprise polish and stability 🚀

**TL;DR** — This release brings robust support for managed organizations, a smoother VS Code experience, and dozens of stability fixes.

**⭐ Highlight of the release** — Enhanced support for organizations managed via Anthropic's Enterprise Admin Console, including flexible base URL configurations and streamlined identity provider sign-ins.

**What's new**
*   **Enterprise Features:** Better organizational control, including status line visibility and managed hooks for enterprise users.
*   **Usability:** Searchable command lists in `/help`, clickable file names in the terminal, and artifact tracking for quick access.
*   **Stability:** Resolved freezes during large file edits and improved handling of sluggish git worktrees.
*   **VS Code:** A refined UI with new "Try again" flows, improved diff views, and faster session loading.

**Why you'll care**
Whether you're working in a complex enterprise environment or just want a snappier, more reliable coding assistant, this update removes the friction from your daily workflow.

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
