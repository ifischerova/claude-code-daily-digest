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

### Claude Code 2.1.348: Vylepšené ovládání a stabilita 🚀 | Claude Code 2.1.348: Smoother workflows and UI polish 🚀

_Claude Code v2.1.348 — 2026-12-16_

## Claude Code 2.1.348: Vylepšené ovládání a stabilita 🚀

**TL;DR** — Tato verze přináší desítky oprav stability, nové klávesové zkratky a lepší podporu pro VS Code a vzdálené relace.

**⭐ Highlight of the release** — Výrazně jsme vylepšili spolehlivost „automatického režimu“ a opravili řadu chyb, které způsobovaly nechtěné přerušení práce nebo chyby při síťové komunikaci.

**What's new**
* **Nové zkratky:** Použijte `Shift+Left` pro výběr textu a `Ctrl+]` pro otevření odkazů v režimu celé obrazovky.
* **Bezpečnější konfigurace:** Pokud se poškodí soubor `~/.claude.json`, Claude se nyní pokusí o automatickou obnovu ze zálohy.
* **Lepší VS Code:** Nový vzhled chatu s bublinami a přehlednější správa změn v Gitu.
* **Opravy:** Vyřešili jsme problémy s pamětí, zasekáváním příkazů na pozadí a chyby při čtení UTF-16 souborů.

**Why you'll care** — Váš pracovní postup bude díky těmto opravám plynulejší a Claude bude lépe rozumět vašim záměrům bez zbytečných výpadků.

Užívejte si kódování s novým Claudem!

---

## Claude Code 2.1.348: Smoother workflows and UI polish 🚀

**TL;DR** — This release brings dozens of stability fixes, handy new keyboard shortcuts, and a fresh UI update for VS Code.

**⭐ Highlight of the release** — Massive improvements to auto-mode reliability, ensuring your plans proceed smoothly without being blocked by unnecessary permission triggers or network hiccups.

**What's new**
* **New shortcuts:** Use `Shift+Left` at an empty prompt to select text and `Ctrl+]` to open links in fullscreen.
* **Config recovery:** Claude can now automatically restore a damaged `~/.claude.json` from your latest backup instead of exiting.
* **VS Code improvements:** A new bubble-style chat UI and better integration for reviewing session changes in Git.
* **Bug squashing:** Resolved issues with background commands hanging, memory leaks, and incorrect handling of UTF-16 files.

**Why you'll care** — These changes make Claude Code feel more robust and predictable, letting you focus on building instead of debugging your tools.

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
