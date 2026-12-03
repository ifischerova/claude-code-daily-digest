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

### Claude Code 2.1.335: Vylepšené ovládání a novinky pro vaši produktivitu 🚀 | Claude Code 2.1.335: Faster navigation and better tool integration 🚀

_Claude Code v2.1.335 — 2026-12-03_

## Claude Code 2.1.335: Vylepšené ovládání a novinky pro vaši produktivitu 🚀

**TL;DR** — Tato aktualizace přináší chytřejší našeptávání příkazů, lepší prohlížení souborů a desítky oprav pro plynulejší práci.

**⭐ Hlavní novinka**
Nyní můžete v terminálu (mimo VS Code) kliknout na cestu k souboru přímo v odpovědi Claude, čímž se soubor otevře v bočním panelu vedle chatu – ideální pro rychlou kontrolu kódu.

**Co je nového**
* **Chytřejší našeptávání:** Příkazy jako `/model`, `/mcp` nebo `/config` nyní podporují doplňování tabulátorem.
* **Snadnější správa MCP:** Přidejte vzdálené MCP servery přímo z terminálu pomocí `claude mcp add --web`.
* **Vylepšený audit:** Nový příkaz `/claude-api harness-audit` pomáhá najít a opravit starší kód agentů.
* **Lepší podpora Linuxu:** Přidána podpora pro `/desktop` přímo v prostředí Linuxu.
* **Optimalizace pro Windows:** Vylepšená práce s Git Bash a lepší manipulace s dlouhými příkazy.

**Proč na tom záleží**
Claude Code je zase o kus intuitivnější, od rychlejší navigace v terminálu až po méně třecích ploch při práci s projekty na různých operačních systémech.

Užijte si kódování s novou verzí!

---

## Claude Code 2.1.335: Faster navigation and better tool integration 🚀

**TL;DR** — This release introduces tab completion for commands, click-to-view file navigation, and a massive list of stability improvements.

**⭐ Highlight of the release**
When working in a terminal outside of VS Code, you can now click any file path in a chat response to instantly view the file side-by-side with your conversation.

**What's new**
* **Command auto-complete:** Tab completion is now available for `/model`, `/effort`, `/mcp`, and other common commands.
* **Streamlined MCP:** Add remote MCP servers directly from your terminal with `claude mcp add --web`.
* **Agent health:** Use `/claude-api harness-audit` to detect and fix legacy agent code that might be holding you back.
* **Linux support:** Added native `/desktop` support for Linux environments.
* **Windows polish:** Improved Git Bash command handling and fixed several path-related issues for a smoother experience.

**Why you'll care**
These changes remove the friction of jumping between your editor and terminal, helping you stay in the flow while Claude handles the heavy lifting.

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
