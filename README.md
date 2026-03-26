# Landing Page Builder
### A Claude Code Skill by [@tenfoldmarc](https://www.instagram.com/tenfoldmarc)

Build a complete lead magnet landing page in one conversation. Tell Claude what you're giving away, it writes the copy, builds a Next.js page with an opt-in form, and optionally deploys it to Vercel. You go from idea to live page without writing a single line of code.

---

## What It Does

1. You describe your lead magnet (free guide, checklist, tool, etc.)
2. Claude writes the landing page copy and shows you for approval
3. Builds a full Next.js page: landing page + thank you page + form submission
4. Picks fonts, colors, and layout based on your brand
5. Shows you a local preview before deploying
6. Deploys to Vercel (optional) — gives you a live URL

---

## Requirements

- A Mac, Linux, or Windows computer
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed and working
- [Node.js](https://nodejs.org) v18+ installed
- A webhook URL for form submissions (GoHighLevel, Zapier, Make, n8n, or any URL that accepts POST)

**Optional:**
- [Vercel CLI](https://vercel.com/docs/cli) for one-command deployment (`npm i -g vercel`)

Don't worry about checking these manually — the skill verifies everything on first run.

---

## Install

### Step 1 — Open your terminal

**Mac:** Press `Command + Space`, type **Terminal**, hit Enter.
**Windows:** Press `Win + R`, type **cmd**, hit Enter. (If you have Git Bash, use that instead.)
**Linux:** Open your terminal app.

### Step 2 — Run this command

```bash
git clone https://github.com/tenfoldmarc/landing-page-skill ~/.claude/skills/landing-page
```

### Step 3 — Open Claude Code

```bash
claude
```

### Step 4 — Run the skill

```
/landing-page
```

First run asks for your brand name, colors, and form webhook setup.

---

## Usage

**Build a page for a free guide:**
```
/landing-page
I have a free guide on "How to Automate Your Sales Pipeline with AI"
Here's the link: https://notion.so/my-guide
```

**Build a page from scratch (Claude writes the copy):**
```
/landing-page
Build a landing page for a free 7-day email course on Instagram growth for small businesses
```

---

## Works With

The form submission webhook works with any service that accepts POST requests:

- **GoHighLevel** — sends name, email, source, and tags
- **Zapier** — trigger a Zap on form submission
- **Make (Integromat)** — trigger a scenario
- **n8n** — trigger a workflow
- **Custom API** — any endpoint that accepts JSON POST

---

## Updating

```bash
cd ~/.claude/skills/landing-page && git pull
```

---

## Built By

[@tenfoldmarc](https://www.instagram.com/tenfoldmarc) — Follow for daily AI automation walkthroughs. Real systems, not theory.
