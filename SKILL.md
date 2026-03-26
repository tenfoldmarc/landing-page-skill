---
name: landing-page
description: "Build a complete lead magnet landing page system: landing page, thank you page, form with webhook submission, and optional deployment. From idea to live page in one conversation."
---

# Lead Magnet Landing Page Builder

Build a complete lead magnet landing page: landing page with opt-in form, thank you page, and optional deployment to Vercel. Tell Claude what you're giving away and it handles the rest.

## Step 0 — First-Time Setup

Check if `~/.claude/skills/landing-page/config.json` exists.

**If it exists:** Read it, load preferences. Skip to Step 1.

**If it does NOT exist:** Run this setup:

1. Say:
   ```
   Welcome to /landing-page! Let's get you set up. This takes about 3 minutes and only happens once.
   ```

2. Ask:
   - "What's your name or brand name?"
   - "What's your Instagram or social handle?" (for the thank you page follow CTA)
   - "Do you have a preferred color scheme? Give me 2-3 hex colors, or describe the vibe (e.g. 'dark and premium', 'clean and bright'). Say 'skip' to pick fresh each time."
   - "Where do your form submissions go? Options:"
     ```
     A) GHL webhook URL — I'll send form data to your GoHighLevel webhook
     B) Custom webhook — any URL that accepts POST requests (Zapier, Make, n8n, etc.)
     C) No webhook — I'll just build the page with a static thank you redirect
     ```

3. Check if Node.js is installed (needed for Next.js pages):
   - Run `which node`
   - If missing: "Node.js is required to build and preview the page. Download from https://nodejs.org"
   - If found, check version: `node -v` — needs v18+

4. Check if Vercel CLI is available (optional, for deployment):
   - Run `which vercel` or `npx vercel --version`
   - If available → "Vercel CLI found. I can deploy your page live."
   - If not → "Vercel CLI not found. I'll build the page locally — you can deploy manually later or install Vercel with `npm i -g vercel`."

5. Save config:
   ```json
   {
     "brand": "Brand Name",
     "handle": "@handle",
     "colorScheme": { "primary": "#0f1f0e", "accent": "#3d8b37", "highlight": "#c8a84e" },
     "webhookType": "ghl",
     "webhookUrl": null,
     "vercelAvailable": true,
     "setupComplete": true,
     "setupDate": "2026-03-26"
   }
   ```
   Note: `webhookUrl` is set per-page, not during setup (different pages may use different webhooks).

6. Say: "Setup complete! What lead magnet are we building a page for?"

---

## Step 1 — What Are We Giving Away?

Ask:

```
What's the lead magnet?

A) I HAVE A LINK — Give me the URL and I'll build the landing page for it
B) DESCRIBE IT — Tell me what it is and I'll write the copy and build the page

What's the link or description?
```

Save whatever they provide as the `GUIDE_LINK` (if A) or the `TOPIC` (if B).

---

## Step 2 — Gather Landing Page Details

If they gave a topic (option B), also ask:
- "What specifically does this guide/resource cover?" (for bullet points)
- "Who is it for?" (for targeting the copy)

Then ask everyone:
- "What's the webhook URL for this page's form?" (or use default from config if they have one)
- Suggest a URL-friendly tag for the lead magnet (e.g., `ai-automation-guide`). Let them approve or change it.

Tell the user:
```
I'll write the landing page copy, build the page, and show you a preview before deploying.

Here's what I'll create:
- Landing page with name + email form
- Thank you page
- Form submission to your webhook
```

---

## Step 3 — Write the Copy

Write high-converting landing page copy:

1. **Badge text** — Short category label (e.g., "FREE AUTOMATION GUIDE")
2. **Headline** — Bold, benefit-driven, 2-3 lines
3. **Subheadline** — 1-2 sentences explaining what they get
4. **3-5 bullet points** — Specific things they'll learn/get
5. **Form heading** — e.g. "Get The Free Guide"
6. **CTA button text** — e.g. "Send Me The Guide"

Present the full copy for approval:

```
Here's the landing page copy:

BADGE: [badge text]

HEADLINE:
[line 1]
[line 2]
[line 3 — in accent color]

SUBHEADLINE:
[subheadline text]

BULLETS:
✓ [bullet 1]
✓ [bullet 2]
✓ [bullet 3]

CTA BUTTON: [button text]

Want me to change anything, or should I build the page?
```

**Wait for approval before building.**

---

## Step 4 — Build the Landing Page

Create a Next.js project at `~/Desktop/[slug]-landing/`.

### Design System

Use the colors from config, or pick fresh ones based on the brand/vibe. Rules:
- NEVER use Arial, Roboto, Inter, or system fonts — pick distinctive Google Fonts
- One dominant color + one sharp accent. Not safe, balanced palettes.
- Atmospheric backgrounds — layered gradients or geometric patterns. Never flat solid colors.
- FadeUp animations on load with staggered delays. CSS-only.

### Project Structure

```
[slug]-landing/
├── app/
│   ├── layout.tsx        # Metadata, Google Fonts
│   ├── globals.css       # Color system as CSS variables
│   ├── page.tsx          # Landing page with form
│   ├── thank-you/
│   │   └── page.tsx      # Thank you page
│   └── api/
│       └── submit/
│           └── route.ts  # Webhook forwarding
├── package.json
├── tsconfig.json
├── next.config.ts
└── .gitignore
```

### Landing Page Layout

**Left column (copy from Step 3):**
1. Badge pill (uppercase, border, small text)
2. Large headline (bold, high contrast, accent color on last line)
3. Subheadline paragraph
4. Bullet points with checkmarks

**Right column (form card):**
1. Card with contrasting background + border
2. Form heading
3. Subtitle: "Enter your info and we'll send it straight to your inbox."
4. First Name input
5. Email Address input
6. CTA button
7. "No spam. Unsubscribe anytime." footer

### Thank You Page

Centered card:
1. Success icon (checkmark)
2. "Check Your Email" heading
3. "Your free guide is on its way. Check your inbox (and spam folder, just in case)."
4. Follow CTA: "While you wait — follow [handle from config] for more."
5. Back to home link

### API Route (`/api/submit/route.ts`)

Forward form submissions to the user's webhook:

```typescript
import { NextResponse } from "next/server";

export async function POST(request: Request) {
  try {
    const { firstName, email } = await request.json();

    if (!firstName || !email) {
      return NextResponse.json(
        { error: "Name and email are required" },
        { status: 400 }
      );
    }

    const webhookUrl = process.env.WEBHOOK_URL;

    if (!webhookUrl) {
      console.error("WEBHOOK_URL not set");
      return NextResponse.json({ error: "Server configuration error" }, { status: 500 });
    }

    // Forward to webhook — works with GHL, Zapier, Make, n8n, etc.
    await fetch(webhookUrl, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({
        firstName,
        email,
        source: "[LEAD_MAGNET_NAME] Landing Page",
        tags: ["[LEAD_MAGNET_TAG]", "lead-magnet"],
      }),
    });

    return NextResponse.json({ success: true });
  } catch (err) {
    console.error("Submit error:", err);
    return NextResponse.json({ error: "Internal server error" }, { status: 500 });
  }
}
```

Replace `[LEAD_MAGNET_NAME]` and `[LEAD_MAGNET_TAG]` with actual values.

---

## Step 5 — Preview

Start the dev server and open in browser:

```bash
cd ~/Desktop/[slug]-landing && npm install && npm run dev
```

Tell the user:
```
The page is running at http://localhost:3000 — take a look.

Once you approve, I can:
1. Deploy to Vercel (if available)
2. Give you the files to deploy yourself

Want to change anything, or should I deploy?
```

**Wait for approval.**

---

## Step 6 — Deploy (Optional)

If Vercel CLI is available and user wants to deploy:

```bash
cd ~/Desktop/[slug]-landing
git init && git add -A && git commit -m "Lead magnet landing page"
npx vercel --yes
```

Then add the webhook URL as an env var:
```bash
printf '%s' "[WEBHOOK_URL]" | npx vercel env add WEBHOOK_URL production
npx vercel --prod --yes
```

If Vercel is NOT available, tell the user:
```
Your page is built at ~/Desktop/[slug]-landing/

To deploy:
- Vercel: `npm i -g vercel && vercel --prod`
- Netlify: drag the .next folder to netlify.com/drop
- Or host anywhere that supports Next.js
```

---

## Step 7 — Deliver

Give the final summary:

```
Your landing page is live!

LANDING PAGE: [URL or localhost]
THANK YOU PAGE: [URL]/thank-you
LEAD MAGNET: [GUIDE_LINK]
WEBHOOK: [webhook URL]

The form collects first name + email and sends it to your webhook.
```

---

## Rules

- Always show copy for approval before building the page
- Always show the page preview before deploying
- Never hardcode webhook URLs or API keys in the source code — use environment variables
- Pick distinctive fonts and colors every time — never default to the same look
- Pages must be fully responsive — test mobile layout mentally before delivering
- Keep animations CSS-only — no JS animation libraries

---
Built by [@tenfoldmarc](https://instagram.com/tenfoldmarc). Follow for daily AI automation builds — real systems, not theory.
