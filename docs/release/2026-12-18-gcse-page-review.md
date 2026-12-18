# Hull Maths Tutor — GCSE page copy and design review (preview v5)

Owner wording decisions 17–18 December 2026; implementation 18 December. Development preview only. Parent commit `2ea61d4a2abe1552938ecacb4b5b38382605c00c`. Do not merge or publish.

## Approved decisions
| Ref | Decision |
|---|---|
| 1 | GCSE maths tuition in Hull and online |
| 2 | One-to-one lessons for Foundation, Higher and resit students. |
| 3 | Remove redundant hero label. |
| 4 | Enquire about tuition |
| 5 | Reuse homepage credentials, including 16 years' teaching experience, 7 years in departmental leadership, PGCE, QTS and Enhanced DBS checked. |
| 6 | Remove the diagnostic card; rebalance the hero. |
| 7 | Reuse approved How lessons work infographic, without extra copy. |
| 8 | Who I teach; remove small heading. |
| 9 | Foundation: I'll help you build confidence in maths and develop the skills you need to achieve your target grade. |
| 10 | Higher: I'll help you deepen your understanding of maths, tackle more challenging questions and work towards your target grade. |
| 11 | Resits: If you've struggled with GCSE Maths in the past, I'll help you understand where you've gone wrong, rebuild your confidence and work towards a pass. |
| 12 | Remove Grades 3–5 sentence and link on this page; do not delete the linked standalone page. |
| 13 | GCSE tuition prices; remove small heading. |
| 14 | What's included in GCSE tuition? (outlined button; original destination) |
| 15 | Two equal teal and gold cards: in person £40 per hour, online £35 per hour. |
| 16 | Travel up to 6 miles included. £1 per additional mile. |
| 17 | Maths MOT — optional assessment (£45); secondary link to existing assessment page. |
| 18 | Frequently asked questions; remove small heading. |
| 19–20 | Remove redundant Foundation/Higher and resit FAQs. |
| 21–22 | How do online lessons work? / I teach online using Google Meet. Lessons are interactive, with opportunities to work through questions together, ask questions and get feedback. |
| 23 | Do I have to book a Maths MOT first? / No. The Maths MOT is entirely optional. You can start with a regular lesson. |
| 24 | Centred Enquire about tuition button after FAQs. |
| 25 | Hull Maths Tutor \| GCSE Maths Tuition in Hull & Online |
| 26 | Qualified maths teacher with 16 years' experience. GCSE Maths tuition in Hull and online for Foundation, Higher and resit students. |

## Implementation and QA

- Share the approved homepage theme, high-resolution logo, header, five credentials, three-step infographic, FAQ behaviour and footer exactly. Use a centred hero without a replacement card; audience columns stack on smaller viewports; price cards remain equal with a narrow-phone single-column fallback. The CTAs are actual links to the existing homepage enquiry form, not booking confirmations. Retain breadcrumbs.
- The GCSE page consumes its own scoped stylesheet; no homepage, other page, shared stylesheet/script, form, asset, privacy, canonical, structured data, sitemap, build configuration, booking, or educational template changes. No Cal.com integration in this revision.
- 112/112 focused local checks passed: owner wording, exact shared components, metadata, IDs, local routes and target anchors, source-level responsive rules, unchanged other files, JS syntax. Existing Netlify packaging copies the entire GCSE directory, so the new stylesheet is included without a build-config change.
- Actual desktop and mobile browser rendering still needs checking: local Chromium executable is missing; protected Netlify preview requires team login. Do not claim full visual QA until rendered. No actual form submission, analytics event or booking sent.
