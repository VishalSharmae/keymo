# Keymo ⌨

> Fix your writing instantly — without leaving your keyboard.

Keymo is a macOS menu bar app that rewrites your text in any application using a single keyboard shortcut. No tab switching. No copy-pasting. Just select, press **⌘⇧K**, and your writing is fixed in under 3 seconds.

---

## What it does

Select any text anywhere on your Mac — Slack, Gmail, Notion, VS Code, Notes, anywhere — press **⌘⇧K**, pick a rewrite style, and the improved text is injected back instantly.

**Rewrite modes:**
- **Casual** — sounds natural, like a real person
- **Professional** — clear, confident, polished
- **Polite** — respectful without losing the point
- **Shorter** — cuts the fluff, keeps the meaning
- **Fix Grammar** — corrects errors, preserves your voice

**Quick presets:**
- **Summarize** — one line summary
- **Bullet Points** — converts prose to bullets
- **Polite but Firm** — assertive and respectful

**Context-aware:** Keymo detects which app you're writing in and adapts the tone automatically. Writing in Slack? Output is concise and conversational. Writing an email? Output is structured and professional.

---

## System requirements

| Requirement | Version |
|-------------|---------|
| macOS | Ventura 13.0 or later |
| Chip | Apple Silicon (M1/M2/M3) or Intel |
| Internet | Required (for AI rewrites) |

---

## Installation

### Step 1 — Download

Download `Keymo.dmg` from the [latest release](https://github.com/vishalsharmae/keymo/releases/latest).

### Step 2 — Install

1. Open the downloaded `Keymo.dmg` file
2. Drag **Keymo** into your **Applications** folder
3. Eject the DMG

### Step 3 — Open (first time only)

Because Keymo is distributed outside the App Store, macOS will show a security warning the first time.

**Option A — System Settings (recommended):**
1. Double-click Keymo in Applications
2. Click **OK** on the warning dialog
3. Go to **System Settings → Privacy & Security**
4. Scroll down to the Security section
5. Click **Open Anyway** next to the Keymo message
6. Enter your Mac password → click **Open**

**Option B — Terminal (faster & recommeded):**
```bash
xattr -cr /Applications/Keymo.app
```
Then double-click Keymo — it opens immediately.

> You only need to do this once. After the first open, Keymo launches normally.

---

## Setup

Keymo needs two permissions to work. You'll be walked through these in the onboarding screen when you first launch the app.

### Accessibility
Allows Keymo to read your selected text and inject the rewritten result back into your app.

```
System Settings → Privacy & Security → Accessibility → Keymo → ON
```

### Input Monitoring
Allows Keymo to detect the ⌘⇧K shortcut system-wide.

```
System Settings → Privacy & Security → Input Monitoring → Keymo → ON
```

> **Privacy note:** Keymo only reads text you explicitly select. It never reads your screen, clipboard history, or anything else. Input Monitoring only listens for the ⌘⇧K key combination — nothing else is recorded.

---

## How to use

```
1. Select any text in any app
         ↓
2. Press ⌘⇧K
         ↓
3. Keymo popup appears near your cursor
         ↓
4. Click a rewrite mode (Casual / Professional / Polite / etc.)
         ↓
5. Result streams in instantly
         ↓
6. Click Apply — text is replaced in your app
         ↓
7. Keep writing
```

**Total time: under 2 seconds.**

### Keyboard shortcuts inside the popup

| Key | Action |
|-----|--------|
| `⌘⇧K` | Open popup |
| `Enter` | Apply result |
| `R` | Try again |
| `Escape` | Dismiss |

---

## Usage limits (free tier)

Keymo is free to use with the following limits:

| Window | Limit |
|--------|-------|
| Per minute | 15 rewrites |
| Per hour | 100 rewrites |
| Per day | 500 rewrites |

When you hit a limit, the popup shows exactly when it resets.

**Keymo Pro** with unlimited rewrites is coming soon.

---

## Tips

**Works best when you:**
- Select a complete sentence or paragraph (not just one word)
- Use Fix Grammar for quick corrections
- Use Shorter before sending long Slack messages
- Use Professional for anything going to your manager

**The context badge matters:**
The app name shown in the popup header (Slack, Gmail, etc.) tells you which tone profile is active. If it shows the wrong app, the rewrite still works — it just uses a neutral professional tone.

---

## Menu bar

Keymo lives in your menu bar (top right of your screen). Click the **⌨** icon to:
- Check that Keymo is running
- Open Preferences
- Quit Keymo

**Keymo at login:** To have Keymo start automatically, go to:
```
System Settings → General → Login Items → add Keymo
```

---

## Troubleshooting

**Popup doesn't appear when I press ⌘⇧K**
- Check Keymo is running (look for ⌨ in menu bar)
- Check Input Monitoring permission is ON
- Stop and restart Keymo from the menu bar

**"No text selected" message**
- Make sure you've selected text before pressing the shortcut
- Try selecting with mouse drag rather than keyboard

**Rewrite result doesn't replace my text**
- Make sure your cursor was in an editable text field when you pressed ⌘⇧K
- Works in most apps — does not work in PDFs or read-only views

**App shows "limit reached"**
- You've hit the hourly or daily free tier limit
- The popup shows the exact reset time
- Keymo Pro with unlimited rewrites is coming soon

**Permission toggles are greyed out**
- Your Mac may be managed by your company's IT (MDM)
- Ask your IT team to allow Accessibility and Input Monitoring for Keymo
- Or test on a personal Mac

---

## Privacy

- Your text is sent to our AI server for processing and immediately discarded
- We do not store, log, or sell your writing
- We do not track which apps you use
- Keymo never reads text you haven't explicitly selected

---

## Support

Found a bug or have a question?

- **GitHub Issues:** [github.com/vishalsharmae/keymo/issues](https://github.com/vishalsharmae/keymo/issues)
- **Email:** vishalamt1@gmail.com

---

## Changelog

### v1.0.0
- Initial release
- 5 rewrite modes + 3 presets
- Context-aware output for Slack, Gmail, GitHub, Jira
- Streaming results
- macOS Ventura and later

---

*Made with ⌨ by Vishal*
