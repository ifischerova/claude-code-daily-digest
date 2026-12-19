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

### Claude Code 2.1.353: Vylepšené ovládání a přehlednější rozhraní ✨ | Claude Code 2.1.353: Enhanced controls and polish 🚀

_Claude Code v2.1.353 — 2026-12-19_

## Claude Code 2.1.353: Vylepšené ovládání a přehlednější rozhraní ✨

**TL;DR** — Nejnovější verze přináší podporu pro MCP nástroje, lepší kontrolu nad sandboxem a řadu oprav pro hladší vývojářský zážitek.

**⭐ Highlight of the release** — MCP (Model Context Protocol) servery jsou nyní plně dostupné, což vám umožní snadno propojit Claude Code s vašimi vlastními nástroji a daty.

**What's new**
* **Lepší interakce:** Přidána klávesová zkratka `ctrl+x d` pro rychlé zamítnutí blokovaného příkazu a přechod na další úkol.
* **Vizuální vylepšení:** V terminálech jako Ghostty či kitty nyní uvidíte náhledy obrázků a tooltipy u odkazů.
* **Chytřejší sandbox:** Opravena chyba, která občas neoprávněně blokovala přístup k síti, a vylepšeno zobrazení důvodů zamítnutí příkazu.
* **Diagnostika:** Příkaz `claude doctor` nyní lépe odhalí problémy s nastavením oprávnění a nekompatibilními cestami.

**Why you'll care**
Claude Code je zase o kus stabilnější a intuitivnější – ať už jde o práci s externími daty přes MCP, nebo o méně „boje“ se zabezpečením sandboxu při běžném kódování.

Šťastné kódování!

---

## Claude Code 2.1.353: Enhanced controls and polish 🚀

**TL;DR** — This release brings general availability for MCP servers, improved sandbox management, and a massive list of fixes for a smoother workflow.

**⭐ Highlight of the release** — MCP (Model Context Protocol) server support is now generally available, allowing you to seamlessly connect Claude Code with your custom tools and data.

**What's new**
* **Faster workflow:** Use `ctrl+x d` to quickly deny a blocked site/command and jump straight to the next prompt.
* **Visual polish:** Added image thumbnails and hover tooltips for links in supported terminals (Ghostty/kitty).
* **Smarter sandbox:** Fixed a regression that caused over-aggressive network blocking and improved how permission prompts explain why a command was stopped.
* **Better diagnostics:** `claude doctor` now provides clearer warnings for configuration issues and managed settings.

**Why you'll care**
With better MCP integration and a more refined UI, Claude Code feels more like a natural extension of your terminal, letting you focus on building rather than troubleshooting the tool itself.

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
