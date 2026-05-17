# TROMA Emergency — One-Tap Help Website

> A single-page emergency help website that connects users to the right emergency service instantly with one button tap.

---

## What Is This?

TROMA Emergency is a static HTML website designed to help people in India quickly find and call the correct emergency service during a crisis. Instead of searching for phone numbers under stress, users tap a category button and are shown the exact number to dial — with a single tap to open their phone dialer.

**This website does not provide emergency services directly.** It acts as a fast, clear, mobile-friendly directory that connects people to real government and national emergency helplines.

---

## Features

- **Giant SOS Button** — One tap for any emergency, calls national helpline 112
- **12 Emergency Category Buttons** across 3 sections (Medical, Safety, Support)
- **One-tap dialer** — Each button opens a modal with a tap-to-call link
- **Helpful tips** — Each modal shows safety instructions and alternative numbers
- **Live pulse bar** — Animated status bar indicating 24/7 availability
- **Fully responsive** — Works on mobile, tablet, and desktop
- **No dependencies** — Pure HTML, CSS, and vanilla JavaScript; no frameworks
- **No backend required** — Deploy anywhere as a static file

---

## Emergency Services Covered

### Medical
| Button | Service | Number |
|--------|---------|--------|
| 🆘 SOS | National Emergency | 112 |
| 🚑 Ambulance | Free ambulance (all states) | 108 |
| 🩸 Trauma | Accident / severe injury | 108 |
| 🧠 Mental Health | iCall crisis helpline | 9152987821 |
| ☠️ Poison / OD | National Poison Helpline | 1800-116-117 |

### Safety
| Button | Service | Number |
|--------|---------|--------|
| 🔥 Fire | Fire Brigade | 101 |
| 🚔 Police | Police Emergency | 100 |
| ⛑️ Rescue | NDRF (National Disaster Response Force) | 011-24363260 |
| 🌪️ Disaster | State Disaster Relief / National Emergency | 112 |

### Support
| Button | Service | Number |
|--------|---------|--------|
| 👶 Child Help | CHILDLINE | 1098 |
| 👩 Women's Help | Women's Helpline | 1091 |
| 👴 Elderly Care | Elderline | 14567 |
| 🩺 Blood Bank | Health Helpline / Blood referral | 104 |

---

## File Structure

```
troma-emergency/
├── index.html      # The entire website (single file)
└── README.md       # This file
```

The entire website lives in a single `index.html` file. No build tools, no package manager, no server required.

---

## How to Run

### Option 1 — Open directly in a browser
Just double-click `index.html`. It will open in your default browser.

### Option 2 — Serve locally
If you have Python installed:
```bash
python -m http.server 8080
```
Then open `http://localhost:8080` in your browser.

### Option 3 — Deploy online
Upload `index.html` to any static hosting service:
- **GitHub Pages** — Push to a repo, enable Pages in settings
- **Netlify** — Drag and drop the file at netlify.com/drop
- **Vercel** — `vercel deploy` in the project folder
- **Any web host** — Upload via FTP/cPanel to your hosting account

---

## Customisation Guide

All emergency data is stored in a single JavaScript object near the bottom of `index.html`. To add, remove, or update a service, find the `const S = { ... }` block and edit the relevant entry.

### Each entry has these fields:
```js
ambulance: {
  icon:  '🚑',            // Emoji shown in the button and modal
  color: '#e8190a',        // Accent color (hex) for the modal call button
  title: 'AMBULANCE',      // Heading shown in the modal
  desc:  'For medical emergencies...', // Description in the modal
  num:   '108',            // Display text for the phone number
  tel:   '108',            // Actual number used in the tel: link (digits only)
  note:  'Do not move...'  // Safety tip shown at the bottom of the modal
}
```

### To add a new button:
1. Add a new entry to the `const S = { ... }` object
2. Add a new `.card` block in the HTML inside the relevant section
3. Set `data-c` to one of: `red`, `pink`, `purple`, `teal`, `amber`, `blue`, `green`, `orange`
4. Set `onclick="openModal('your-key')"` matching the key in `S`

### To change a phone number:
Find the service key in `const S`, update both `num` (display) and `tel` (actual digits for dialing).

---

## Design Notes

- **Font**: Bebas Neue (display headings) + DM Sans (body text) — loaded from Google Fonts
- **Theme**: Dark industrial with red accent — communicates urgency without being alarming
- **Colors**: Each category has a unique accent color (red, pink, purple, teal, amber, blue, green, orange)
- **Animations**: Pulsing SOS button, animated ticker bar, hover lift on cards, slide-in modals
- **Mobile-first**: Two-column card grid on small screens, auto-fit grid on desktop

---

## Browser Support

Works in all modern browsers (Chrome, Firefox, Safari, Edge). Requires JavaScript enabled for the modal functionality.

---

## Important Disclaimer

This website connects users to **real government emergency helplines in India**. The numbers listed are accurate as of 2026 but should be verified periodically as helplines may change.

**This is not a substitute for directly calling 112 in a life-threatening situation.**

---

## License

Free to use, modify, and deploy for public welfare purposes.
