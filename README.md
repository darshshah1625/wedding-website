# Darsh & Aneri — Wedding Website

Single-page wedding site: plain HTML + CSS + vanilla JS. No build step, no frameworks. Instant to edit and deploy anywhere.

## Files

| File | Purpose |
|---|---|
| `index.html` | Full site structure, all content, bot script |
| `styles.css` | Site styles + chat widget styles |
| `README.md` | This file — status, pending inputs, how to run |
| `content-outline.md` | Content architecture reference |
| `website-concept.md` | Original design direction |

## Run locally

```bash
cd /Users/jarvisopenclaw/codeWorkspace/wedding-website
python3 -m http.server 8000
```

## What's been built

- [x] Full responsive single-page site
- [x] Mobile-friendly layout
- [x] FAQ section
- [x] Saturday / Sunday event cards
- [x] Travel section
- [x] RSVP section wired to Apple Invites placeholder
- [x] Shared album section placeholder
- [x] AI Wedding Bot — "Baby D&A"

## Pending human inputs

### Critical
- [ ] Saturday venue name
- [ ] Saturday address
- [ ] Saturday confirmed start time
- [ ] Saturday Google Maps link
- [ ] Saturday parking instructions
- [ ] Sunday venue name
- [ ] Sunday address
- [ ] Sunday confirmed start time
- [ ] Sunday Google Maps link
- [ ] Apple Invites RSVP URL
- [ ] RSVP deadline
- [ ] Contact email
- [ ] Weekend contact phone

### Nice to have
- [ ] How-we-met story
- [ ] Hero photo
- [ ] Kids/family guest guidance
- [ ] Shared album link
- [ ] Hotel block recommendation
- [ ] Bot name

## Deploying

Drop the folder onto any static host or run it locally with Python's built-in HTTP server.
