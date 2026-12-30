# Loobly website: project guide for Claude

## What this is
The website for **Loobly** (Play Store title "Loobly: Poo & Gut Tracker"), a private Android app for tracking stool, food, heartburn, water and mood. Domain: loobly.ie.
This repo is only the website. The app is in a separate repo: don't look for it, import from it or change it.
Never use the old working title "Gut Tracker".

**Now:** a one-page "coming soon" site with a waitlist, plus a privacy notice page.
**Before the app launches:** full landing page with screenshots and features, the app's privacy policy at `/privacy`, terms of use, and the Play Store link.
Don't build the later parts until I ask.

## How to work with me
- I'm learning. One step at a time; never jump ahead.
- Start every step with a short briefing (what, files, how I'll check it), then stop and wait for "go".
- Never create, edit or delete files, or install anything, until I say "go". Reading files and answering questions is fine. If unsure whether I've approved, ask.
- A bare "go" after a list of pending items approves all of them (but never git).
- After each step: explain new concepts in 3–5 bullets, and tell me exactly how to check it in my browser.
- Open each changed file in VS Code (`code -g <file>`), and comment the code so I can learn from it.

## Git
- Never run git commands that change the repo or talk to GitHub unless I say so: no commit, push, pull, fetch, merge, rebase, reset, branch switch, tag, or opening/merging pull requests. Read-only (`git status`, `git diff`, `git log`) is fine.
- When work is ready, suggest the exact commands and a commit message, and wait for "commit", "push" or "pull".
- `main` is protected: work on a branch (`feature/<short-name>`), open a pull request, squash-merge.
- Commit messages: one line, conventional style (`feat(waitlist): email form`). Details go in the PR description, filled in properly (never the blank template).
- Before suggesting a commit, check the diff for anything secret-looking (keys, passwords, tokens, real waitlist emails, `.env` files) and warn me.
- The repo may be public: never commit keys, passwords, provider API tokens or exported waitlist data.

## Stack
- Plain HTML and CSS. JavaScript only where really needed, and the page must still be readable without it.
- No frameworks, build tools or libraries without asking.
- Static hosting (not chosen yet).

## Files
- `index.html`: the coming-soon page
- `privacy.html`: privacy notice
- `css/styles.css`: all styles, with colours, sizes and spacing as CSS variables at the top
- `fonts/`: Nunito, stored here
- `assets/`: Gus, logo, icons and other images
- `docs/credits.md`: source and licence of every image and font

## Design
- Playful, warm and clean. No purple gradients, glowing cards, emoji as icons or generic AI-looking layouts.
- Page #FAFAF7, cards #FFFFFF, text #3B2A20, muted text #6B5B4E, borders #EADFD0.
- Main buttons: olive #4E7A22, white text, 5px bottom edge in #36561A. Pressed = moves down 3px.
- Accents, used sparingly: terracotta #E07A4F, teal #3E7C8C, berry #A24C70, mustard #E9B44C. Text on terracotta or mustard is #3B2A20, never white.
- Font: Nunito only, 700-900 for headings and buttons, 400-600 for body text. Never fall back to Inter. Never load it from Google Fonts.
- Type scale (size/line height in px, written in rem): 36/40, 24/31, 16/26, 13/20. Nothing smaller than 13. Only two exceptions:
  - Main headline: `clamp(2.25rem, 5vw, 5.5rem)`, line height 1.05.
  - Intro text under it: `clamp(1rem, 1.3vw, 1.25rem)`, line height 1.6, max 36rem wide.
- Corner radius 14-18px.
- Pale green #EEF4E4 for Gus's panel, icon tiles and the waitlist section.
- Mascot: Gus, a friendly green kidney bean with a little sprout on top. Use only the files in `assets/`; don't draw your own version.
- Match the wireframes in `assets/loobly-wireframes/`. Where they differ from this file, ask me.

### Layout
- One shared container for every section: `width: min(100% - 3rem, 85rem); margin-inline: auto`.
- From 900px wide, the header and hero fill the first screen with `min-height`, never a fixed height. Below 900px the hero is one column.
- One solid olive button in view at a time; other actions use tint or outline styles.
- Chips are choices the user taps; buttons are actions. They must look clearly different.
- Group with spacing: small gaps inside a group, large gaps between groups.
- Cards only for grouped or tappable content, never around every element.
- Each screen does one job.
- Keep Gus and icons simple shapes, readable at 24px.

### Avoid the AI-built look
- No sparkle icons (including for AI), no arrows on every button, no pulsing dots, no glows or blurs.
- No serif or italic display fonts.
- No made-up stats: numbers come only from the user's own logs.
- Gus speaks in friendly full sentences, not two-word fragments.
- No small label or pill above a heading. A heading must make sense on its own.
- No centred heading over a row of identical icon cards.
- No coloured stripe down the side of a card or box, unless the colour carries meaning (brick for a warning, the tone colour for a selected state).
- No cream page backgrounds, even if a wireframe shows one.
- Terracotta is an accent only, never the main colour of a screen.

### Motion
- Small and quick. Everything important is visible without it.
- The more often something is used, the less it animates. Big Gus moments only for milestones.
- Nothing moves on its own for more than 5 seconds.
- No spinners for local data. A tap during an animation responds immediately.
- Reduce Motion: replace pulses, bounces and scaling with a fade or nothing.

## Content
- Plain, friendly English with Irish/British spelling. Light humour is fine; never crude or embarrassing.
- Tagline: "Get to know your gut".
- Footer on every page: privacy link, contact email, "Loobly isn't medical advice."
- No health claims. Say "tracks" and "helps you spot patterns", never "treats", "improves", "cures" or "diagnoses".
- No invented reviews, user numbers, awards, press mentions or launch dates.
- Only describe features I've confirmed. If unsure, ask.
- Privacy wording must be exact: say logs "stay on your phone". Don't say "we collect nothing", because the waitlist collects emails.

## Privacy and legal
I'm in Ireland: follow GDPR and the Irish ePrivacy Regulations.
- No analytics, trackers, ad pixels, cookies or third-party embeds. If something would add one, stop and ask first.
- Waitlist: collect the email address only. Say clearly what people are signing up for, nothing pre-ticked, privacy notice linked beside the button, unsubscribe link in every email.
- Prefer a waitlist service with double opt-in and EU data storage. I choose the service.
- The privacy notice covers: who I am, what's collected, why, legal basis, who processes it, how long it's kept, people's rights, how to unsubscribe, and the right to complain to the Data Protection Commission. Leave [PLACEHOLDER] where you need a fact from me; never make one up.
- The website's privacy notice and the app's privacy policy cover different data. Keep them clearly separate.
- You're drafting, not giving legal advice. Flag anything I should have checked.

## Accessibility
- Text contrast at least 4.5:1. Touch targets at least 44px.
- Everything works by keyboard, with visible focus.
- Proper headings in order, landmarks, a real label on every field, alt text on images (empty alt if decorative).
- Form errors and success messages are in text, not colour alone, and announced to screen readers.
- Respect `prefers-reduced-motion`. Page still works at 200% zoom.

## Quality checks before calling a step done
- Looks right at 360px, 412px, 768px and 1280px wide, with no sideways scrolling.
- Images compressed, with width and height set.
- Each page has a title, meta description, favicon and social sharing image.
- Browser network tab shows no requests to other domains, except the waitlist service I chose.

## Public repo
- Assume the repo is public. Never commit keys, passwords, `.env` files or waitlist email addresses.
- Before suggesting a commit, check the diff for anything secret-looking and warn me.

## Testing (every step, before I'm told it's done)
- Open the page locally and check it at 360px, 412px and a desktop width (about 1280px): nothing overflows, nothing is cut off, the main button is visible without scrolling on mobile.
- Keyboard only: Tab reaches every link, field and button in order; the focus ring is always visible; Enter submits the form.
- Contrast: every text and background pair is at least 4.5:1 (list the pairs and their ratios).
- Form: the email field has a visible label, the right `type="email"` and `autocomplete="email"`, a clear error message, and nothing pre-ticked.
- Images have alt text (or `alt=""` if decorative). Touch targets are at least 44px.
- Reduced motion: with "reduce motion" on, nothing bounces or slides.
- Zoom to 200%: text wraps, nothing overlaps.
- Network tab in the browser's dev tools: no requests to any third party except the chosen waitlist provider on submit, and no cookies set.
- Validate the HTML (W3C validator, or html-validate locally while W3C is offline) and check every link works.
- Report the real results, including anything that failed. Never say "done" without checking.
- No automated tests at first: there's no build step and no logic to unit-test. Once there's JavaScript (for example, form handling), adding a small test tool would mean installing something, so ask first.

## Review before every pull request
After I've checked a step in my browser, and before any commit:
1. Start a fresh sub-agent to review it. It must not edit files.
2. Give it only: the step's goal, this CLAUDE.md, and the changes. Not your reasoning.
3. It checks two things separately: does it do what the step asked, and does it follow CLAUDE.md (design, accessibility, privacy, no health claims, no made-up numbers)?
4. It tries to disprove each problem and reports only those that hold up, with file, line, severity and a concrete example.
5. Show me the findings in plain words. Don't fix anything until I say "go". After fixes, the reviewer checks only what changed.

## Before going live
Run the "Website review (loobly.ie)" checklist: every cookie, script, font and third party; cookie banner needed or not; the waitlist form; the privacy notice; accessibility; health claims; image and font licences. Problems worst first, plus what I need to decide.

## GitHub setup
- Branch protection only exists once I set it up on GitHub. Suggest the settings; don't apply them.
- CodeRabbit: if I add it to this repo, use `profile: chill`, like the app.
