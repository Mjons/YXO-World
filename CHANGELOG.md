# Changelog

What changed on yxo.world, newest first. Each entry says what a visitor now sees and which files changed.

GitHub Pages publishes every file committed to this repository, this one included. Keep private notes out of it.

## 2026-12-09: New bio for Natasha on the home page

- The three paragraphs under "Natasha Tsakos." on the home page are replaced with her new bio. It names her work with TED, the United Nations, Google, the G20 Summit, Cirque du Soleil and the Super Bowl, describes SPACE WONDERS as the first theatrical studio for space, and says what she brings to YXO.
- The short description of Natasha that search engines and AI tools read, in the home page's structured data and in `llms.txt`, uses the new wording.
- On the team page, the paragraph under "Space & innovation" in her profile is replaced with two new paragraphs: one on SPACE WONDERS, one on what she brings to YXO. The rest of her team profile is unchanged.
- Not changed: the video and the four tags beside her bio on the home page.

## 2026-12-08: New home page copy

The home page has new copy, written to speak to teens as well as parents. The look of the site is the same: same colours, type, bands and logo. The page copy is all in `index.html`.

### New on the page

- **Hero.** The headline is now "How far outside the box do you dare to dream?" in place of "Think 10× bigger." The kicker is "Imagine. Create." and the paragraph under the headline is new. Two chips, "Ages 13 to 17" and "One full Saturday", replace the four skill chips.
- **Meet Maya and Justin.** Two example teens and what their day looks like. They are invented examples, not past attendees.
- **How the Saturday works.** Three steps: come with a friend, build your own idea, go inside.
- **Hear the sound of your own voice.** The inner-work topics: creativity, mindsets, failure, fear setting and the extraordinary life meditation.
- **Imagine it. Then create it.** A short section on creativity, with a "Permission granted." stamp.
- **Meet Lily.** The founder's quote, her "superpowers" and interests, her photo, and a button to the team page.
- **Final call.** "How far will you dare? Start Saturday." with a register button, just above the footer.

### Changed

- Every register button now reads "Save my seat →". They go to the same places as before.
- The price section opens with "Why wait till college?". The price card lists three new features and a "Coming next" note about memberships and teen coaches.
- The band with the request and waitlist buttons now opens with "A pop-up in a new city every weekend, run by teens who already finished it." The buttons and forms are the same.
- The agenda now comes before the mentor section and Ben's story. Its wording is unchanged.
- The meta description, which search engines show under the page title, matches the new hero.
- On phones, the nav items are slightly smaller so the logo, "Meet the team" and "Save my seat →" fit on one line.

### Removed

- The six-card "Skills that last a lifetime." section. "How the Saturday works" takes its place.

### Not changed

- Date, place and price: Sat, Dec 12, Alpine, NJ, $300 USD per student.
- The agenda, Natasha's section and the Miami video, the parent quotes, Ben's story and the FAQ.
- The registration and thank-you pages, the request and waitlist forms, and the footer.
- The footer tagline, "Think 10× bigger.", on every page.

### Link preview

Added later the same day.

- The picture that shows when someone shares a yxo.world link now carries the new headline, "How far outside the box do you dare to dream?". The new file is `og-image-dream.jpg`. The home, team, terms and privacy pages all point to it.
- The title under the picture on the home page link reads "How far outside the box do you dare to dream? YXO workshops for teens".
- `film/og-image.html` is the template the picture is rendered from. The steps are at the top of that file.
- `og-image-dec12.jpg`, the old picture, stays in the repository so links shared earlier keep their preview.

## Earlier changes

A summary from the commit history. Run `git log` for the full list.

### December 2026

- Dec 2: The Alpine registration page says the total shown is before any discount code.
- Dec 1: The Miami workshop video is on the home page. `FORMS.md` documents the `NJ100` Alpine code.

### November 2026

- Nov 23: Added the Dec 12 in-person cohort in Alpine, NJ, and put the Dec 5 virtual cohort on hold. The Terms name New York law. The FAQ and the waitlist form were updated to match.
- Nov 18: Applied the new YXO logo, "Your Extraordinary Opportunity", and updated the film to match.
- Nov 17: Opened the Dec 5 virtual cohort on Zoom. The YXO film took the place of Natasha's TEDx talk.

### October 2026

- Oct 29: Added the Privacy Policy, the KPI dashboard and the brand film project. Closed compliance gaps in the Miami registration flow.
- Oct 24 to 26: Added the Miami registration form before Stripe checkout, analytics, and the Meta Pixel for the Miami ads. Updated Lily's bio.
- Oct 21 to 22: Restyled the site to the YXO brand. Added the team page, structured data and `llms.txt`. Took Austin off the site and led with Miami.
- Oct 5 to 13: Added rotating parent quotes and John Gleber's story. Moved the forms to the YXO Formspree account.

### March to September 2026

- September: Added Stripe registration links, a confirmation step around payment, link-preview images, and details for the Austin, TX event.
- June: Removed the $200 pricing.
- March: First version of the landing page, with the workshop request and waitlist forms.
