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

### Claude Code 2.1.347: Lepší kontrola a chytřejší nástroje 🛠️ | Claude Code 2.1.347: Smarter safety and better control 🛠️

_Claude Code v2.1.347 — 2026-12-14_

## Claude Code 2.1.347: Lepší kontrola a chytřejší nástroje 🛠️

**TL;DR** — Tato aktualizace přináší lepší bezpečnostní pojistky, vylepšené ovládání subagentů a novou možnost testovat recenze kódu.

**⭐ Highlight of the release**
Nyní můžete použít `/eval-builder` (beta) k otestování příkazu `/code-review` na vašich minulých pull requestech a ověřit, zda úpravy v `REVIEW.md` skutečně vedou k lepším výsledkům.

**What's new**
* **Bezpečnost:** Claude nyní automaticky odmítne smazat (`rm`) váš domovský adresář nebo systémové složky.
* **Lepší kontrola:** Claude vás upozorní, pokud se pokusí pokračovat v konverzaci pod jiným účtem nebo organizací.
* **MCP vylepšení:** Podpora pro MCP úlohy (dlouhotrvající úkoly) v subagentech a lepší správa dovedností z MCP serverů.
* **VS Code:** Přidáno tlačítko „Zobrazit starší zprávy“ a vylepšené vyhledávání v Artifactech podle názvu.
* **Opravy:** Vyřešeno zamrzání při psaní, vylepšena stabilita subagentů a opraveny chyby při manipulaci s Jupyter notebooky.

**Why you'll care**
Práce s Claudem je nyní bezpečnější díky novým ochranným prvkům a díky vylepšenému `/code-review` můžete efektivněji ladit své workflow.

Ať se vám dnes skvěle kóduje!

---

## Claude Code 2.1.347: Smarter safety and better control 🛠️

**TL;DR** — This release adds critical safety guardrails, refined subagent management, and a new way to test your code review configurations.

**⭐ Highlight of the release**
We’ve introduced `/eval-builder` (beta), allowing you to test `/code-review` against past pull requests to see if changes to your `REVIEW.md` actually improve the feedback you receive.

**What's new**
* **Safety First:** Claude now refuses to `rm` your home directory or top-level system folders, even if requested in a script.
* **Context Awareness:** You’ll get a prompt if Claude attempts to continue a session under a different account or organization.
* **MCP Power:** Long-running MCP tasks are now supported in subagents, and Claude can now search for artifacts by title.
* **VS Code Updates:** Added a "Show older messages" button for long sessions and improved the speed of the UI.
* **Reliability:** Fixed numerous bugs, including typing freezes, subagent state issues, and Jupyter notebook cell overwrites.

**Why you'll care**
These updates make Claude Code feel more like a robust development partner, protecting your system while giving you more precision over how it reviews your code.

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
