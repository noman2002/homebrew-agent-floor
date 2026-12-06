<div align="center">

# 🏢 Agent Floor

### Your Claude Code agents, in one pixel office.

**See every session. Answer what's waiting. Never miss a "Do you want to proceed?" again.**

[![macOS](https://img.shields.io/badge/macOS-supported-black?logo=apple)](#install)
[![Homebrew](https://img.shields.io/badge/brew-noman2002%2Fagent--floor-FBB040?logo=homebrew&logoColor=white)](#install)
[![Claude Code](https://img.shields.io/badge/works%20with-Claude%20Code-D97757)](#how-it-works)
[![Local-first](https://img.shields.io/badge/runs-100%25%20local-2C7D52)](#privacy--safety)
[![Free](https://img.shields.io/badge/price-free-3B82F6)](#license)

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.png">
  <img alt="Agent Floor: a pixel office with agents at their desks and a Needs-you queue on the right" src="assets/hero-light.png" width="100%">
</picture>

<br><br>

```bash
brew install noman2002/agent-floor/agent-floor
cd your-project && agent-floor
```
<sub>That's the whole setup. The second command builds the office, hires the team and opens it in your browser.</sub>

</div>

---

## Running five Claude sessions at once?

You know the routine. One terminal is waiting on a permission prompt. Another finished ten minutes ago. A third has been "thinking" for a suspiciously long time. You cycle through tabs to find out which one needs you.

**Agent Floor turns that into one screen.** Every Claude Code session on your Mac becomes a little avatar on its project's floor. Anything that's waiting on you lands in a single queue, and you can answer it from your browser, your phone, or the terminal, whichever is closest.

<div align="center">
  <img src="assets/floor.gif" alt="Animated pixel office: agents working at desks, walking to the QA lab and lounge" width="85%">
  <br><sub>Each project gets a wing: CTO office, design studio, dev pod and QA lab. Agents walk where their work is.</sub>
</div>

---

## ✨ What you get

<table>
<tr>
<td width="50%" valign="top">

### 🔔 One "Needs you" queue
Permission requests, questions Claude asks you, finished turns and stuck agents from **every project, in one list**. High-risk commands like `git push` or `rm -r` sit at the top in red.

- **Approve from anywhere.** Click it in the browser and the terminal dialog closes by itself. Answer in the terminal and the browser item clears.
- **"Always allow"** for exact commands you trust, so the queue gets quieter over time.
- **High-risk commands always ask you.** No rule can auto-approve them.

</td>
<td width="50%" valign="top">
<img src="assets/needs-you.png" alt="Needs-you queue with a high-risk git push approval, a question and a finished session">
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="assets/plans.png" alt="Ask CTO chat: your request and the team's to-do list, one task verified by QA and one still being checked">
</td>
<td width="50%" valign="top">

### 👩‍💼 Just ask the CTO
Every project gets a team: a **CTO**, **developers**, **QA** and a **designer**, already sitting at their desks. Click the CTO (it says *Ask me*) and type what you want, or pick a starter idea like *"Run flutter test and fix whatever fails"*.

- It's a chat, like your editor's agent panel. The CTO reads the code and **replies with a short plan**. Want changes? Just reply. Happy? **Start team**.
- Pick **Plan first** to review every plan, or **Auto-run** to let the team start as soon as the plan is ready.
- **Developers** work in parallel, each in its own sandboxed git worktree and `af/*` branch, using your project's real test command (detected automatically).
- **QA** runs the tests itself. A task turns green only when QA verifies it, not when the dev says so.
- When it's done you get a copy-ready `git diff` per branch. **Nothing is ever pushed or merged for you.**

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📱 Works on your phone
Pair your phone by scanning a QR code, add it to your home screen, and approve from the couch. With [Tailscale](https://tailscale.com), it works away from home too, over an encrypted link with no ports opened.

With Tailscale you can also turn on push alerts, which tell you when something high-risk is waiting even when the page is closed.

</td>
<td width="50%" valign="top">
<p align="center">
<img src="assets/phone-needs-you.png" alt="Phone: Needs-you queue" width="45%">
&nbsp;
<img src="assets/phone-floor.png" alt="Phone: one project wing" width="45%">
</p>
</td>
</tr>
</table>

### And also
| | |
|---|---|
| ⏪ **Replay** | Scrub back through the last hours of the floor: who did what, and when. |
| 💸 **Usage & budgets** | Token use per agent and per project, with a daily budget per wing. |
| 🧭 **Stuck detection** | Agents that go silent or loop on the same command turn red, with the reason. |
| 🏗️ **Grows with you** | Run `agent-floor` in another project and it gets its own wing. Repos Claude is already working in show up in the lobby with a **Give it a team** button. Two wings per floor; more projects add floors. |
| 🔌 **Claude Code plugin** | Optional. `/agent-floor:floor` shows status right inside Claude. |

---

## 🚀 Install

```bash
brew install noman2002/agent-floor/agent-floor
```
If Homebrew asks you to trust the tap, run `brew trust noman2002/agent-floor` and then the install again.
You need **Node.js 22.5 or newer** (`brew install node`; fnm, nvm and volta also work).

## ▶️ Quick start

```bash
cd your-project
agent-floor
```

```
  Agent Floor: setting up your office

  ✓ Started Agent Floor in the background  http://127.0.0.1:4317
  Connect Claude Code (so your sessions show up on the floor)?
    Adds small hooks to ~/.claude/settings.json. A backup is kept; undo with "agent-floor uninstall-hooks".
    Connect? [Y/n] y
  ✓ Claude Code is connected
  ✓ your-project has a wing on Floor 1: CTO, developers, QA and a designer
      Detected: Flutter · tests run with "flutter test"

  Opened the floor in your browser. Tell the CTO what to build.
```

Then tell the CTO what to build, or just run `claude` in the project as usual and watch your session walk in.

- Try it with no real project first: `agent-floor demo --open` gives you a fully simulated office.
- Stop it: `agent-floor stop`. Run it at login instead: `brew services start agent-floor`. Check everything: `agent-floor doctor`.

---

## 🧠 How it works

```mermaid
flowchart LR
    A["Claude Code sessions<br/>(your terminals)"] -- "hooks (curl, ~11 ms)" --> S["Agent Floor<br/>local server · 127.0.0.1"]
    S --> W["Browser floor"]
    S -- "Tailscale (optional)" --> P["Your phone"]
    W -- "approve / deny" --> S
    P -- "approve / deny" --> S
    S -- "decision" --> A
    S -. "launches for a plan" .-> T["CTO · devs · QA<br/>(sandboxed worktrees)"]
```

Claude Code's own hooks report each event to a small local server. When Claude would show a permission dialog, the same request also appears in your queue, and the first answer from any device wins.

---

## 🔒 Privacy & safety

- **100% local.** No account and no cloud server. Your code never leaves your Mac.
- **Never slows Claude down.** If Agent Floor is off or crashed, hooks fail silently and Claude carries on as normal.
- **Asks before touching your settings.** Connecting Claude Code is a yes/no question with a backup, and is never done when no person is at the terminal.
- **Approvals need a paired device.** Browsers and phones pair with one-time codes, and the floor blocks agents from contacting it.
- **Launched agents are sandboxed.** They can only write inside their own worktree, with no network access.
- **Secrets are redacted** before anything is stored. History is kept for 30 days in `~/.agent-floor`.

---

## ❓ FAQ

<details>
<summary><b>Does it cost anything?</b></summary>

Agent Floor itself is free. Agents it launches for a plan run on your own Claude Code login. The "API value" figures on the floor are estimates of token use, not charges.
</details>

<details>
<summary><b>Will it slow down Claude Code?</b></summary>

No. Each hook is a single local `curl` that adds about 11 ms. When Agent Floor isn't running, hooks exit silently and add nothing noticeable.
</details>

<details>
<summary><b>Linux or Windows?</b></summary>

macOS only for now.
</details>

<details>
<summary><b>Does it work with sessions I already have open?</b></summary>

Sessions pick up the hooks when they start, so restart sessions that were already open the first time you connect Claude Code. New sessions show up straight away.
</details>

<details>
<summary><b><code>brew update</code> shows a conflict for noman2002/agent-floor</b></summary>

The tap's history was reset on 6 Dec 2026. If you tapped it before then, run this once:

```bash
T="$(brew --repo noman2002/agent-floor)"
git -C "$T" rebase --abort 2>/dev/null; git -C "$T" fetch origin && git -C "$T" checkout -f main && git -C "$T" reset --hard origin/main
brew upgrade agent-floor
```
</details>

<details>
<summary><b>How do I remove it?</b></summary>

```bash
agent-floor stop; agent-floor uninstall-hooks
brew services stop agent-floor; brew uninstall agent-floor; brew untap noman2002/agent-floor
rm -rf ~/.agent-floor
```
</details>

---

## License

Free to install and use. The source code is private. See [LICENSE](LICENSE).

<div align="center"><sub>Built for people who run too many agents at once.</sub></div>
