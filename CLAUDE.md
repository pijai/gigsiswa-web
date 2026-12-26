# gigsiswa-web: map for Claude

GigSiswa's public coming-soon landing page. Plain static HTML/CSS/JS, no framework and no build step; keep it that way. See [README.md](README.md) for running and going live.

- **Sign-ups** post to `POST /api/v1/waitlist` on `stugig-api` (`src/modules/waitlist`); admins read them in `stugig-admin` → Waitlist. The API answers 202 for every valid sign-up (duplicates included) and drops anything that fills the hidden `website` honeypot.
- **Hosting:** https://gigsiswa.com via GitHub Pages from `main` (the `CNAME` file holds the domain; DNS at Shinjiru). Keep `og:url`/`og:image` as full `https://gigsiswa.com/` URLs.
- **Which API:** the `gigsiswa-api` meta tag in `index.html`; on `localhost` the script uses `http://localhost:3000` instead. The site's origin must be in the API's `CORS_ORIGINS`.
- **Brand:** colours and fonts copy the app's tokens (`stugig-mobile/design/tokens.json`). The logo is drawn as text (`.mark`), so it follows dark mode. Students are teal, businesses navy on coral, as in the app. The student is `assets/mascot.png`, cut out from `stugig-mobile/assets/mascot.png`; the shop owner is `assets/business.webp`, cut out from the owner's design image. Both need a light background, so the two panels stay light in dark mode. Everything else is inline SVG.
- **Student/business switch:** `choose()` in `main.js` sets the hero switch, the highlighted panel (first on phones) and the form together. Clicking anything with `data-audience` calls it.
- **Copy** is Malay-English rojak for students and businesses. GigSiswa hasn't launched: there is no log in or sign up, and "Find a Gig" / "Post a Gig" lead to the waitlist with that side picked. Payouts are weekly (`payout.schedule` in `stugig-api`), so don't promise a number of days.
- **Tests:** `node --test` (form and switch logic in `main.js`; keep event wiring inside `wire()` so the module imports in Node).
