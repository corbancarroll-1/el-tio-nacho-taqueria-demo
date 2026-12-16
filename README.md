# Taquería Tío Nacho: demo website

Concept site for **Taquería Tío Nacho**, 112 Woodmont Dr, Georgetown, TX 78628 ((512) 831-1581).
Plain HTML/CSS/JS, no build step. Preview with `python3 -m http.server`.

## The pitch (pain points it fixes)
- Three different sets of hours online (Google, pickup apps, a visitor note) → one hours table with a live "open now" badge in Central Time.
- Prices only on the laminated menu (a reviewer was surprised by $4 tacos) → full menu with every price, in tabs.
- 451 five-star reviews nobody sees off Google Maps → rating counters and review section.
- Tap-to-call "call ahead for pickup" everywhere.

## Real vs. guessed
| Item | Source |
|---|---|
| Address, phone, 4.5★ / 623 reviews / 451 five-star | Google Maps, Dec 2026 |
| Hours Mon–Fri 6:30–8, Sat 6:30–4, Sun closed | Google listing. **Confirm** (other sources disagree) |
| Menu items and prices | Customer photos of the in-store menu, date unknown. **Confirm** |
| Weekend menudo, breakfast taco fillings | Reviews. **Confirm** |
| Review quotes | Paraphrased from Google reviews. Swap for real quotes with permission |
| Photos | Google Maps contributor photos. **Replace with the shop's own before launch** |

## Stack
Bowlby One + Instrument Sans (self-hosted, OFL). Strict CSP, no third-party hosts, headers in `_headers` and `vercel.json`. Semantic HTML, skip link, keyboard tabs, visible focus, reduced-motion support.
