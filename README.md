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

### Claude Code 2.1.346: Lepší stabilita a plynulejší práce 🚀 | Claude Code 2.1.346: Smoother workflows and better stability 🚀

_Claude Code v2.1.346 — 2026-12-11_

## Claude Code 2.1.346: Lepší stabilita a plynulejší práce 🚀

**TL;DR** — Tato aktualizace přináší desítky oprav stability, vylepšení sandboxu pro macOS a Linux a hladší integraci s VS Code.

**⭐ Hlavní novinka**
Nyní můžete v sandboxu na macOS povolit klonování a vytváření Git repozitářů přímo ve vašem projektu pomocí nastavení `sandbox.allowNewRepositories`.

**Co je nového**
* **Lepší kontrola:** Claude vás nyní upozorní, pokud při odinstalaci pluginu zůstala zachována tajná data nebo nastavení.
* **Pokročilé sledování:** Přidali jsme podporu pro OpenTelemetry, která vám pomůže lépe ladit systémové prompty a chyby v trasování.
* **Stabilita VS Code:** Opravili jsme ztrátu textu při restartu rozšíření a vylepšili reakce na souběžné úpravy souborů.
* **Opravy sandboxu:** Vyřešili jsme problémy se zápisem do skrytých systémových složek na Linuxu a zlepšili chování macOS keychainu.

**Proč na tom záleží**
Claude Code je nyní mnohem spolehlivější při práci v komplexních prostředích a méně často vás „vyhodí“ ze soustředění díky opravám chyb, které způsobovaly nechtěné přerušení konverzací nebo ztrátu změn.

Ať se vám dnes kódování daří!

---

## Claude Code 2.1.346: Smoother workflows and better stability 🚀

**TL;DR** — This release brings a massive wave of stability fixes, improved macOS sandbox capabilities, and a more robust VS Code experience.

**⭐ Highlight of the release**
We’ve added `sandbox.allowNewRepositories` for macOS, allowing sandboxed commands to clone or create Git repositories directly within your project.

**What's new**
* **Cleaner uninstalls:** Added warnings when uninstalling plugins to ensure you don't leave behind secrets or saved options.
* **Better observability:** New OpenTelemetry support for system prompts and tool details makes debugging your sessions much easier.
* **VS Code reliability:** Fixed issues where unsent text could be lost on restart and improved how Claude handles concurrent file edits.
* **Sandbox hardening:** Resolved various edge cases with Git, SSH, and system path access across macOS and Linux.

**Why you'll care**
We've squashed dozens of pesky bugs that caused Claude to lose context, misinterpret commands, or struggle with large file operations, making your daily coding flow significantly more predictable.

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
