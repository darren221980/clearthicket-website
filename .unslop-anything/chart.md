# Chart

Stack: Static HTML, CSS and vanilla JS. No build step, no dependencies. Hosted on GitHub Pages at clearthicket.co.uk (CNAME).
Platforms: Web, phone to desktop. Dark only (the "forest" theme in themes.css); no light mode.
Visits: on
Screenshots: headless Chrome (C:\Program Files\Google\Chrome\Application\chrome.exe). Chrome will not open a window narrower than 500 px, so for 375 and 768, load the page inside an iframe of that width.

## Top tasks
1. Find out what an app does and install it from Google Play (home -> app page -> Google Play).
2. Read an app's privacy policy or support page, often arriving straight from the Play listing (app/privacy.html, app/support.html).
3. Learn who makes the apps and how to get in touch (about.html, contact.html).

## Users and context
Android users weighing up an app, often on their phone and often coming from a Play listing. Most care about price, privacy and whether the app works; few want technical detail.

## Brand
- Color: forest green. Primary #2FBF71, accent #86D97F, background #06140F, surfaces #0E2119 / #162B22 (themes.css, [data-theme="forest"]). The ring gradient #1E9E5A -> #86D97F comes from the logo mark.
- Type: Manrope (Google Fonts) for everything. Material Symbols Rounded for icons.
- Keep: the logo (images/brand/logo-horizontal.svg), the forest palette, the app icons as the main visuals, one-off pricing with no subscriptions.
- Voice: British English. One person (Darren) runs the studio.
- Privacy wording must match what the apps do: no accounts, no ads, no analytics, data stored on the phone; photos and text sent for AI go from the phone to Google Gemini with the user's own key.

## App status (2026-11-26)
- Live on Google Play: LeafRescue, BreatheRun.
- Closed testing: Hobnote ("Coming soon" is correct).
- Coming soon: Mendwise.
- Not public yet: ForkTrace, Serum Sense, Clearspoken. Only their privacy pages are published, for their Play listings; they are deliberately not linked from the home page.

## Accepted
- Unlinked privacy pages for ForkTrace, Serum Sense and Clearspoken: needed by their Play listings, apps not public yet. Darren, 2026-11-26.

## Off limits
- None stated yet.

## Accepted (2026-12-15)
- `outline: none` on `main:focus` (style.css, breatherun/style.css): skip-link target, not a control. Darren, 2026-12-15.
- `margin-right:4px` RTL hit: English-only site.
- Hobnote privacy wording: the 5 free cloud AI imports go straight from the phone to Google Gemini, no Clear Thicket server. So "no backend servers" in hobnote/privacy.html is true. Darren, 2026-12-15.
