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

### Aktualizace Claude Code 2.1.340 je tady 🚀 | Claude Code 2.1.340 is here 🚀

_Claude Code v2.1.340 — 2026-12-09_

## Aktualizace Claude Code 2.1.340 je tady 🚀

**TL;DR** — Tato verze přináší vylepšenou stabilitu, podporu Google přihlašování pro firemní účty a řadu oprav pro hladší zážitek z práce.

**⭐ Hlavní novinka**
Nyní můžete využívat přihlašování přes Google pro organizace využívající Vertex AI, což zjednodušuje správu přístupů bez nutnosti manuálního nastavování gcloud pověření.

**Co je nového**
*   **Správa a bezpečnost:** Administrátoři mohou nyní uzamknout úroveň úsilí (effort level) a vyžadovat načtení nastavení organizace.
*   **Vyšší stabilita:** Opravili jsme desítky chyb, včetně pádů na macOS s čipy Apple, problémů s Git příkazy a zamrzání při práci s dlouhými soubory.
*   **Vylepšení pro Windows:** Snížili jsme paměťovou náročnost o 25 % a opravili problémy s nástroji MCP a síťovými disky.
*   **Web a VS Code:** Vylepšili jsme odezvu v prohlížeči a stabilitu rozšíření pro VS Code.

**Proč na tom záleží**
Claude Code je nyní spolehlivější, bezpečnější pro firemní nasazení a celkově rychlejší – ať už pracujete lokálně, nebo v cloudu.

Ať se vám dnes daří psát skvělý kód!

---

## Claude Code 2.1.340 is here 🚀

**TL;DR** — This update focuses on enterprise-grade security, improved Windows performance, and a massive set of reliability fixes to keep your workflow smooth.

**⭐ Highlight of the release**
We’ve added Google sign-in for organizations using Vertex AI, making it easier than ever to manage your team's access via the Anthropic Enterprise Admin Console.

**What's new**
*   **Admin Controls:** Admins can now lock effort levels and enforce mandatory setting loads to ensure team compliance.
*   **Windows Gains:** We’ve reduced memory usage by ~25% per session and fixed persistent issues with MCP tools and network drives.
*   **Better Stability:** We squashed dozens of bugs, including crashes on Apple silicon, hangs during Git operations, and issues where long files caused the interface to freeze.
*   **Platform Refinements:** Improved the VS Code extension experience and added live output for cloud sessions in the web interface.

**Why you'll care**
Your coding assistant is now more robust, predictable, and better equipped to handle complex enterprise environments without getting in your way.

Happy coding, and enjoy the smoother experience!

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
