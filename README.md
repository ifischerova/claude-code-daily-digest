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

### Claude Code 2.1.341: Stabilita a hladší ovládání 🚀 | Claude Code 2.1.341: Better performance and stability 🚀

_Claude Code v2.1.341 — 2026-12-10_

## Claude Code 2.1.341: Stabilita a hladší ovládání 🚀

**TL;DR** — Tato aktualizace přináší desítky oprav chyb a vylepšení stability, díky kterým je Claude Code spolehlivější a rychlejší.

**⭐ Highlight of the release** — Výrazně jsme zrychlili a zefektivnili proces „komprimace“ (compaction) konverzací, takže Claude nyní zvládne velké projekty a spoustu obrázků bez zbytečného zasekávání.

**What's new**
* **Lepší správa paměti:** Opravili jsme úniky paměti při úpravách velkých souborů.
* **Stabilnější relace:** Vyřešili jsme problémy s padáním pozadí relací, synchronizací pluginů a odhlašováním vzdálených MCP serverů.
* **Chytřejší ovládání:** Claude nyní lépe respektuje vaše nastavení a bezpečněji pracuje se soubory na Windows i macOS.
* **Vylepšené UI v VS Code:** Psaní zpráv je nyní plynulejší a Claude lépe rozumí otevřeným souborům.

**Why you'll care**
Claude Code je nyní mnohem stabilnější při dlouhodobé práci, lépe zvládá velké projekty a méně často vás bude obtěžovat technickými zádrhely.

Ať se vám dnes skvěle kóduje!

---

## Claude Code 2.1.341: Better performance and stability 🚀

**TL;DR** — This release is packed with dozens of fixes and performance improvements to make your workflow smoother and more reliable.

**⭐ Highlight of the release** — We've significantly improved the speed and reliability of conversation compaction, meaning Claude now handles large projects and image-heavy chats without thrashing.

**What's new**
* **Memory & Stability:** Fixed memory leaks during large file edits and resolved issues with background sessions disconnecting or repeating tool calls.
* **Better Integration:** Plugins and MCP servers are now more resilient, and VS Code chat is more responsive to your active editor state.
* **Smart Defaults:** Claude now handles sandboxed commands more safely and respects your folder trust settings more consistently across platforms.
* **UI Refinements:** Improved keyboard handling and visual feedback when Claude asks for your permission or plan approval.

**Why you'll care**
You’ll spend less time troubleshooting session state and more time building, thanks to a much more stable and predictable Claude Code experience.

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
