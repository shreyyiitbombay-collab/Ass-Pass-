# Aas Paas

**Borrow it from next door.**

*Aas paas* is Hindi for "around, nearby". Aas Paas is a clickable prototype of a neighbourhood app where people lend and borrow everyday things they rarely use: power tools, camping gear, board games, books. It was made for the NoBroker IITB 2026 Product Designer 1 design assignment.

> Great design makes borrowing feel simple and trustworthy for both sides.

## Try it

| | |
|---|---|
| **Live** | https://shreyyiitbombay-collab.github.io/Ass-Pass-/ (GitHub Pages; after an update, hard-refresh or open in a new tab) |
| **Or download** | [`index.html`](index.html), a single self-contained file (about 630 KB). Open it in Chrome or Safari. No install, no build, works offline. |

On a laptop the app sits inside a phone frame, with jump links and demo controls beside it. On a phone it fills the screen. The camera needs permission, and browsers only allow it on `https` pages (the live link) or local files.

## The onboarding: four screens

The goal is the least friction that still keeps what the product depends on: **a verified identity, a verified neighbourhood, and supply**.

1. **Welcome.** The invite from your society (as if you tapped a link in the group chat) and one button: **Continue with Google**.
2. **Your flat.** Google already gave us the name and photo, so the only questions are block and flat number. The flat stays private until a request is accepted.
3. **Scan.** The live camera (never the gallery). One photo of something you rarely use.
4. **Looks right?** One screen with the AI's draft: name, category, the **parts list that becomes the return checklist**, condition, and who can see it. House rules are optional. Publish, and you are in the app.

Decisions behind it:

- **Google is the identity.** No phone number and no OTP: fewer screens, and nothing to type. Calls happen inside the app, so nobody needs a number.
- **Nobody waits on a screen.** Two neighbours confirm you live there in the background. Your profile shows *Verification pending* and flips to *Society verified* with a notification. You can start borrowing straight away.
- **No "skip" for the first item.** Aas Paas only works if neighbours have things to borrow, and onboarding is the one moment of full attention. It is made quick: one photo, AI fills in the rest, and an easy first item (a drill, a board game, even a book) counts. The cost is that it asks a little more up front, and some people who only wanted to look around may not finish. If that proves too steep, the softer alternative is browse first and ask after the first borrow.
- **What was removed:** phone number, OTP, the name and photo form, typing a society link, the approval waiting screen, the "got something idle?" intro, and the "all set" screen.

## What else is in it

- **Borrower journey (hi-fi):** discover → request → chat → live-camera pickup → live countdown → extend or "running late" → live-camera return with a parts check → celebration → "All good?"
- **Home:** search, a photo category carousel, "Needed nearby", and *Near you* (your society plus verified societies within 500 m). *Explore more* extends the reach to 1 or 2 km.
- **Community:** Ask neighbours and Giveaway.
- **My Stuff:** Borrowed, Lent and Listings. **Inbox:** requests, chats and updates. **Profile:** capsules and settings (close circle, hidden from, notifications, account and calls).
- **Lender flow (lo-fi wireframes):** L1 to L6, from the list-an-item wireframes to handling requests.

Product rules the prototype follows: no money anywhere (no prices, fees, deposits or late fees), one positive capsule per person, live photos at pickup and return, every request needs the lender's approval, and exact flat numbers are shared only after acceptance.

## Demo controls

- **Long-press the "SS" avatar** (or use the side panel on desktop) to make a lender accept, decline, suggest a new time or cancel, move the clock forward (for example "2h before due" or "past due"), receive a lender-side request, or reset everything.
- **Jump to any screen:** add `#05`, `#10`, `#L3`, `#ON` and so on to the link, or use the list in the side panel.
- **Skip onboarding** (prototype only) is in the side panel and the demo controls.

## Back button

Back goes up one screen (sheets close first, then you return to Home). On Home, pressing back once shows "Press back again to exit"; a second press within two seconds leaves, so a stray swipe never closes the app. It works in a normal browser tab; inside some preview panels the host app's own back button may still close the preview.

## Notes for reviewers

- **It is a prototype.** Lenders reply on a timer, the "AI" always suggests the same draft (editable), and "Google" is simulated.
- **Single file by design.** Photos (WebP) and fonts are embedded, so there is no network dependency. The file is kept under 1 MiB, because some previews cut off larger files and show a blank page.
- **Quality checks run on every build:** all screens and sheets at several phone sizes (320 to 400 px wide, including short screens) for overflow, clipped or unreachable buttons, tap targets of at least 44 px, WCAG AA text contrast, nested or unclosed HTML, and broken images. The full journey is also driven by touch taps, and thousands of random clicks have been run without errors. A real phone camera has not been tested in automation.

## Credits

- **Design and product:** Shrestha Sharma, IIT Bombay
- **Item photos:**
  - drill, ladder, tent, cycle, books and board game: generated with Figma AI
  - other products: Wikimedia Commons (CC or public domain)
  - game box art and book covers (Catan, Exploding Kittens, Secret Hitler, UNO, Ikigai, Steal Like an Artist): Wikipedia and Google Books, used as placeholders in a non-commercial student prototype
- **Icons:** Lucide (ISC)
- **Fonts:** Montserrat and Anton (SIL Open Font License), embedded
