# ReallyWise workspace

Working copies of every page that belongs to the ReallyWise product (formerly Infina AI property US),
kept here so the rebrand can happen without touching the Infina AI company site at the repo root.
Files marked done in the status table below are rebranded to the ReallyWise guideline (v1.0). Everything else is still a plain
duplicate of the root files. The brand source of truth is `brand/`.

## Rebrand status
| File | Status |
|---|---|
| `reallywise.html`, `nav.js`, `footer.js` | Done. One page with three views: the homepage (no hash), the listing agents tab (`#listing-agent`) and the buyer agents tab (`#buyer-agent`). The logo and `#home` go to the homepage; `#mission`, `#fight`, `#tools` and `#endings` are homepage anchors (reachable by link, not from the menu). `nav.js` and `footer.js` are the `rw-nav` and `rw-footer` components and only serve ReallyWise pages |
| `property-expert-demo-tour.html`, `property-expert-admin-demo-tour.html` | Done (assistant name Realisa kept) |
| `property-expert-presentation.html` | Done. MVP pitch deck: Property Expert and Realisa only (no Home Concierge), built around the ReallyWise mission: capture every lead and turn it into a hot lead (a booked viewing), deepen every relationship, multiply your capacity, close more deals. Light hero with `uploads/home-hero-agent.jpg`. One Capture and convert slide (from a conversation to a hot lead) and a Realisa slide with its intro video. 13 slides on the web, 10 PDF pages (`uploads/ReallyWise-Property-Expert-Presentation.pdf`). Plays the Property Expert promo and lead capture videos and the Realisa intro |
| `property-expert-presentation-v1.html` | Saved v1 of the MVP deck (Nov 19, 2026), frozen; its PDF is `uploads/ReallyWise-Property-Expert-Presentation-v1.pdf` and the git tag is `reallywise-mvp-deck-v1`. Edit `property-expert-presentation.html` for new versions |
| `property-expert-short.html` | Short version of the MVP deck: hero, Your AI team, Property Expert, Realisa, How it works, thank you. 6 slides and a 6-page PDF (`uploads/ReallyWise-Property-Expert-Short.pdf`). Cut from the full deck by `deck-src/build-property-expert-short.py`; buttons for the demos link to the full deck |
| `home-search.html` | Done. Buyer-facing listing marketplace prototype (Dec 2026). Location is typed in the area picker (ZIP code, city or neighborhood, with suggestions; 35 San Francisco Bay Area ZIPs with approximate centers in `ZIPS`), and the AI assistant also picks up a ZIP from a message such as "homes near 94618". Market: San Francisco Bay Area (areas San Francisco, East Bay, Peninsula, South Bay; six sample homes in Noe Valley, Inner Sunset, Rockridge, Walnut Creek, Foster City and Evergreen San Jose). Buyer content follows California practice: C.A.R. purchase agreement, contingencies and a 3% deposit into escrow, disclosure package (TDS, SPQ, natural hazard report), Prop 13 tax reset and supplemental bill, homeowners' exemption. Buyer's guide tab (`#guides`, articles at `#guide-<slug>`): a ChatGPT-style chat box that answers from the guides and reviews. The six-step journey (goal, budget and loan, area, analyze homes, offer, inspect and close) stays visible in a sidebar with suggested questions per step and an asked count, so buyers know what to ask; on mobile the steps become a chip row. Answers are built from `ARTICLES` (steps, numbers worked out for the buyer, pros and cons, checklists, area scorecards, matching homes, a link to the full guide). Personalization comes from the About you panel (goal, payment, timeline, own or with an agent, saved in localStorage), the Realisa search criteria and the area; typing a ZIP or neighborhood in the chat switches the area. Articles: how-to guides plus home, neighborhood and market reviews, data in `ARTICLES`. Videos for the hero go in `uploads/videos/<listing id>.mp4` (see the README there). Just listed block at the top of the right half (on the market 14 days or less, homes that fit the brief first, then homes in your area, then the freshest): one large home with its video, Ask AI and Book a tour, three smaller tiles under it, a swipeable row on mobile. AI-native Homes page, split in two halves: Realisa on the left (sticky), homes on the right; on mobile Realisa is on top and the homes below. Realisa's panel holds the buyer brief (what Realisa understood as editable chips: area, budget, bedrooms, must-haves, no HOA, goal and payment; shared with the Buyer's guide), every card explains itself (fit label instead of a percentage, Why it fits, Trade-offs from the brief and the disclosures, Not known yet with an Ask the agent button that forwards the question from the home's chat), homes grouped by meaning when there is a brief (best fits near you, worth the drive, over budget but worth a look, close with more trade-offs, not a fit), and up to two proactive suggestions in Realisa's panel instead of a sort menu (budget stretch, one fewer bedroom, hide HOA homes, the one question that reorders the list most, act fast on fresh listings). List view: homes ranked by area first (in your area, nearby, farther out; area picker in the top bar) and an AI home match assistant (Realisa) that reads a plain-language request (budget, beds, baths, neighborhood, must-haves) and ranks homes with a match score and reasons. Detail view (`#home/<id>`): split screen, home details on the left and the listing agent's AI Property Expert chat on the right (answers link to the section they come from), with tour booking straight on the listing agent's calendar (modal or slots offered in the chat). Mobile: chat opens as a full-screen sheet. All data and AI answers are mocked in the page script |
| everything else | Not started |

Navy on the landing page follows guideline v2: Navy 900 `#012976`, Navy 700 `#013A9E`, Navy 500 `#33599F`, Navy 100 `#E4E9F3` (hover navy `#011F59` is derived).

Landing page follows guideline v2: Inter for headings and UI (Montserrat only for large numbers), DM Sans for text and buttons, DM Mono for data, logo at least 140px wide, soft corners, surface `#F4F6FB` and line `#DBE1EE`.

The homepage hero is full-bleed like the two tabs and reads its photo from `uploads/home-hero.jpg`. The photo was generated with Gemini (gemini-3-pro-image): an agent shaking hands with a couple in front of a craftsman home, white clouds at the top left like the two tab heroes. Swap the file to change it; nothing else needs to change. Overlay, brightness and clear area defaults are the same as the tabs.

`property-expert-demo-tour.html` is also rebranded to guideline v2 (fonts, navy and green, ReallyWise logo and favicon, chat-bubble avatar, sentence-case labels, factual school line, estimate disclaimer). The assistant is still called Realisa. `property-expert-admin-demo-tour.html` is rebranded the same way (logo in the left nav, claim buttons in Insight Green). The other four demo pages are not rebranded yet.

Defaults used for the landing page, change them in one place if the answer differs:
- Text name is "ReallyWise" (no ".ai"); `reallywise.ai` is used only as the domain in canonical, Open Graph and JSON-LD.
- "Property Expert" and "Home Concierge" stay as feature names.
- No Vietnamese `hreflang` alternate, since the brand copy is US English.
- The Open Graph image and JSON-LD logo point at `https://reallywise.ai/...`, which does not exist until the site is deployed there.

## Layout
| Path | What it is | Copied from |
|---|---|---|
| `brand/ReallyWise-Brand-Guideline.html` | Brand guideline v2 (replaces v1; App icon is now the white-background version, the navy one is "Bản nền màu") | uploaded by the team |
| `brand/Really_Wise_Logo.svg`, `brand/Really_Wise_Logo_white.svg` | Primary logo and its white version (chat-house mark with "reallyWise"; rebalanced version, Nov 17, 3479x698, ratio 4.98:1) | uploaded by the team |
| `brand/reallywise-app-icon.svg`, `brand/reallywise-app-icon-color.svg`, `brand/reallywise-favicon.svg` | Chat-bubble app icon: white-background version (primary), navy-background version, and the favicon (the same artwork as the app icon). Extracted from the guideline v2; the favicon and apple-touch icon on the landing page use these | guideline v2 |
| `brand/reallywise-logo-primary.png`, `-reversed.png`, `-mono.png` | Logo PNGs rendered from the logo SVGs. Reversed comes from the white SVG; mono is derived by recoloring | rendered from `Really_Wise_Logo.svg` |
| `reallywise.html` | Product landing page | `realsalex-v2.html` (renamed) |
| `nav.js`, `footer.js` | Shared nav and footer web components | `nav.js`, `footer.js` |
| `property-expert-demo*.html`, `property-expert-admin-demo*.html` | Six demo pages: notification flow, long Hob tour, short tour, each with its admin page | same names at the root |
| `dashboard/` | Static export of the agent dashboard (62 pages) | `dashboard/` |
| `investor-overview.html`, `product-presentation.html` | Pitch pages | same names at the root |
| `scripts/build-presentation-pdf.mjs` | Builds a PDF from a presentation page: `node scripts/build-presentation-pdf.mjs [page] [pdf name]`, defaults to `product-presentation.html` and `AI-Property-Product-Presentation.pdf` | `scripts/` |
| `uploads/property-expert-promo.mp4`, `-lead-capture.mp4` and their posters | The Property Expert videos (1:12 promo, 1:11 lead capture) | the video artifacts |
| `uploads/realisa-intro.mp4`, `realisa-intro-poster.jpg`, `realisa-intro-card.jpg` | Realisa intro video (1:08) and stills | branch `claude/stoic-mayer-d2yx6f` |
| `realsalex-mockups/` | Dashboard, deal room and email mockups | `realsalex-mockups/` |
| `wordpress-theme/infina-ai-news/` | News blog block theme | `wordpress-theme/infina-ai-news/` |
| `uploads/` | Only the images, video and PDF these pages reference | `uploads/` |

## Notes
- The MVP deck is generated: edit `deck-src/property-expert-slides.html` (slides) or `deck-src/build-property-expert-presentation.py` (brand styles, scripts), then run `python3 reallywise/deck-src/build-property-expert-presentation.py` and rebuild its PDF. For the short version, then run `python3 reallywise/deck-src/build-property-expert-short.py` and `node scripts/build-presentation-pdf.mjs property-expert-short.html ReallyWise-Property-Expert-Short.pdf` from `reallywise/`. The build reuses the root `product-presentation.html` for the slide engine and the live demo slides.
- Paths stay relative, so each page opens from this folder the same way it does from the root.
- The WordPress theme keeps its original folder name and `style.css` header for now. Rename both before installing
  it next to the original theme, or the two will conflict.
- Rebuild the PDFs from this folder with `node scripts/build-presentation-pdf.mjs` and `node scripts/build-presentation-pdf.mjs property-expert-presentation.html ReallyWise-Property-Expert-Presentation.pdf` (Playwright with Chromium required).
