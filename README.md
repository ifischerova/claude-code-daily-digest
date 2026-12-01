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

### Claude Code 2.1.334: Lepší vyhledávání a velká vylepšení 🚀 | Claude Code 2.1.334: Search, stability, and UI polish 🚀

_Claude Code v2.1.334 — 2026-12-02_

## Claude Code 2.1.334: Lepší vyhledávání a velká vylepšení 🚀

**TL;DR** — Nová verze přináší vyhledávání v modelech, vylepšenou podporu pro Windows na Arm a spoustu oprav stability.

**⭐ Highlight of the release** — Nyní můžete v seznamu modelů pohodlně vyhledávat pomocí nového vyhledávacího pole, což oceníte zejména při práci s větším množstvím modelů.

**What's new**
* **Lepší ovládání:** Přidáno vyhledávání v `/model` a možnost nastavit velikost automatické komprese okna v `/config`.
* **Windows na Arm:** Podpora pro `/desktop` a příkaz `claude --desktop`.
* **Kód a recenze:** Podpora pro `REVIEW.md` na úrovni složek v `/code-review`.
* **Stabilita:** Opraveny chyby při obnovování relací, problémy s mTLS certifikáty a chyby při práci s git worktrees.
* **VS Code:** Nový vzhled chatu nyní obsahuje Mermaid diagramy, lepší zobrazení průběhu práce a snazší správu relací.

**Why you'll care** — Tato aktualizace výrazně zrychluje navigaci v rozhraní a řeší celou řadu otravných drobných chyb, které vás dosud mohly zdržovat od práce.

Ať se vám dnes dobře kóduje!

---

## Claude Code 2.1.334: Search, stability, and UI polish 🚀

**TL;DR** — This release adds model searching, Windows on Arm support, and a massive list of stability improvements for your workflow.

**⭐ Highlight of the release** — You can now use a search box in the `/model` menu to quickly find specific models or IDs, saving you from scrolling through long lists.

**What's new**
* **Better configuration:** You can now set the auto-compact window size directly via `/config`.
* **Windows on Arm:** Full support for `/desktop` and `claude --desktop`.
* **Code Reviews:** Added support for folder-level `REVIEW.md` files.
* **Reliability:** Fixed numerous session-resuming bugs, mTLS certificate handling, and git worktree inconsistencies.
* **VS Code Updates:** The new chat look now supports Mermaid diagrams, improved progress tracking, and better session management.

**Why you'll care** — These changes make the tool feel faster and more reliable, especially if you juggle multiple models or work in complex repository structures.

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
