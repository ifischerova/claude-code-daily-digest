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

### Claude Code 2.1.337: Rychlejší pluginy a lepší ovládání 🚀 | Claude Code 2.1.337: Plugins in the terminal and UI polish 🚀

_Claude Code v2.1.337 — 2026-12-05_

## Claude Code 2.1.337: Rychlejší pluginy a lepší ovládání 🚀

**TL;DR** — Tato aktualizace přináší instalaci pluginů přímo z terminálu, lepší stabilitu a spoustu oprav pro plynulejší práci.

**⭐ Hlavní novinka**
Nyní můžete instalovat pluginy přímo z terminálu pomocí příkazu `/plugin install <adresa>`, což vám umožní přidat nové schopnosti bez nutnosti restartu nebo složitého nastavování.

**Co je nového**
*   **Snadnější pluginy:** Instalujte pluginy přes git adresy a používejte je okamžitě.
*   **Práce na pozadí:** Přidána možnost „Run in background“ pro úlohy, které nechcete mít stále na očích.
*   **Lepší rozhraní:** Vylepšené ovládání oken (scroll, tlačítka) a přehlednější notifikace označené značkou `∷`.
*   **Opravy VS Code:** Vyřešili jsme desítky drobných problémů s UI, zasekáváním kurzoru a spolehlivostí přihlašování.
*   **Vyšší stabilita:** Opraveny pády při práci s dlouhými diffy a chyby v git operacích.

**Proč vás to zajímá**
Claude Code je nyní mnohem svižnější a méně „otravný“ při každodenním kódování, zejména pokud využíváte pluginy nebo pracujete v VS Code.

Ať se vám dnes skvěle kóduje!

---

## Claude Code 2.1.337: Plugins in the terminal and UI polish 🚀

**TL;DR** — This release brings terminal-based plugin installation, background task improvements, and a massive set of stability fixes.

**⭐ Highlight of the release**
You can now install plugins directly from your terminal using `/plugin install <git address>`, letting you add new capabilities to your workflow in seconds without a restart.

**What's new**
*   **Plugin power:** Quickly fetch and run plugins using git URLs or repository paths.
*   **Background execution:** New "Run in background" option for tasks, keeping your main workspace clean.
*   **Polished UI:** Improved scrolling, better button handling, and standardized `∷` markers for system notices.
*   **VS Code fixes:** Resolved numerous UI glitches, cursor jumps, and authentication issues to make the extension feel native.
*   **Stability:** Fixed various crashes related to large diffs, slow git status, and session handling.

**Why you'll care**
Your coding flow will be smoother and less interrupted, with better tool management and a much more reliable experience inside VS Code.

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
