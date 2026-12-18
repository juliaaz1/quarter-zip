# Quarter Zip

Coming-soon page for **Quarter Zip**, an iPhone app for calls on crypto prices, played with credits.
Skip the portfolio. Out-call the group chat. Make the Finals.

One static page, same setup as getziri.com: `index.html` plus a `media/` folder. No build step.
Live on GitHub Pages from `main`, root folder.

## Things to switch on later

| What | Where | Until then |
|---|---|---|
| Promo video | `media/qz-landscape.mp4` (41 s, 16:9, with music) | Plays muted on a loop while on screen, with a Sound on button; with reduced motion it waits for play. |
| Waitlist | `SIGNUP_API` at the top of the script in `index.html`, once the sign-up endpoint and `privacy.html` are live | "The waitlist opens soon. Everyone on it gets in on launch day." |
| Rules, privacy, terms | New pages, linked from the footer | Footer says they come before launch |
| Domain | Add a `CNAME` file, point DNS at GitHub Pages, make the `og:image` line absolute | juliaaz1.github.io/quarter-zip |

## Waitlist

One button: Join the waitlist. The form asks for email and state only. The endpoint takes
`POST {"email", "state", "ref", "website"}` (`website` is a spam trap that should stay empty) and answers `{"invite": "CODE"}`.
After signing up, people get an invite link (`?ref=CODE`) for their group chat; the page sends `ref` with each sign-up so
groups can move up the list together. Everyone on the list gets in on one launch day.

## Copy rules

- Free to play: calls on crypto prices, played with credits. Don't list specific coins. No brokerage, no paid entry.
- Ways to play: friends and groups (QR codes, status, free group chat), friend brackets of 4 or 8, quick duels, 6-player tables, ghost matches. Flight mode and Nail it are previews.
- Scoring is the Desk Score: your result from your calls, plus up to 40% from Read the room.
- Headline: monthly Seasons and Season Finals Weekend (Saturday group stage, Sunday 5 pm Pacific live final for the top 8). Friend groups have their own season table and a team prize.
- Waitlist, then a free beta where every player is a Founder. Everyone on the waitlist gets in on launch day. iPhone first. 18+.
- Finals get a cash prize later. Don't say what funds the prize pot. Don't claim there's nothing to buy or that buying never helps anyone win. The closing line says "make the Finals, win and then cash out" (Julia, Dec 18). No prize amounts or "win money" until official rules are published. No absolute claims like "pure skill" or "guaranteed".
- Never "bet", "wager", "gamble", "casino", "odds", "trading", "binary options" or "can't lose", and no real companies, brands, media outlets or people.
- Rules, privacy policy and terms are posted before launch.

## Media

| File | What it is |
|---|---|
| `qz-poster.jpg` | Video poster (friend bracket semifinal, 84 to 61) |
| `og-image.jpg` | 1200×630 link preview |
| `app-*.webp` | App screens: friends, fast round, Read the room, friend bracket semifinal, season, Finals Weekend, quick duel, 6-player table, ghost match, friend bracket, Flight mode, Nail it |
| `guy-*.jpg` | The characters playing from the couch, coffee line, office and podcast studio |
| `avatar-*.webp` | Round chat avatars of the four characters |
| `logo-qz.png`, `favicon.png`, `apple-touch-icon.png` | QZ logo and icons |
