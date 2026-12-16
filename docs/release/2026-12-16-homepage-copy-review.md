# Hull Maths Tutor — approved homepage copy review
Version 1.0 | Owner wording decisions 16 December 2026 | Development preview only

Base: production source on main at f4bfd4ca0e5c7ff335dc22561a1b898f2d206b1f (also the current Netlify production commit at the time of verification). This record captures approved website-facing decisions, not permission to publish. Preserve the Human / Hull website design, existing assets, public paths, social links, and approved Gold Standard video templates. No educational assets are modified. No production environment settings, citations or hosted business profiles changed.

## Owner-approved decisions
| Ref | Final wording / action |
|---|---|
| 1 | Hi, I'm Amir, a qualified maths teacher based in Hull. |
| 2 | Helping you make sense of maths. |
| 3 | Whether you're preparing for an exam, struggling with a particular topic or simply looking to build your confidence in maths, I'm here to help. / I offer one-to-one GCSE, A-Level and Functional Skills maths tuition in Hull and online. (SEO adjustment approved.) |
| 4 | Enquire about tuition |
| 5 | A bit about me |
| 6 | Remove supporting tagline. |
| Credentials (section 2; ref 38) | Retain 16 years' teaching experience, 7 years in departmental leadership, PGCE Secondary Mathematics and Enhanced DBS checked; add Qualified Teacher Status (QTS). |
| 7 | Remove eyebrow. |
| 8 | What I teach |
| 9 | Remove services introduction. |
| 10 | GCSE Maths |
| 11 | Whether you're working towards a pass or aiming for a Grade 9, I'll help you identify what you need to work on and build your confidence. |
| 12 | £40 in person, £35 online, per hour. |
| 13 | Find out more |
| 14 | A-Level Maths |
| 15 | I'll help you develop a deeper understanding of A-Level Maths, tackle more challenging questions and become a more confident, independent learner. |
| 16 | £50 in person, £45 online, per hour. |
| 17 | Find out more |
| 18 | Functional Skills Maths |
| 19 | Returning to maths after some time away can be daunting. I'll help you build your confidence and develop the skills you need for your Functional Skills qualification. |
| 20 | £50 in person, £45 online, per hour; remove "from". |
| 21 | Find out more |
| 22 | Remove duplicate one-to-one sentence. |
| 23 | What's included in GCSE tuition? |
| 24 | Remove eyebrow. |
| 25 | How lessons work |
| 26–32 | Replace entire explanation/three stages with exactly: Find out what's holding you back. / Fix the problem. / Make sure it sticks. No introductory sentence, extra descriptions or quote. |
| 33 | Remove eyebrow. |
| 34 | About me |
| 35 | For me, the most rewarding part of teaching is seeing students go from feeling overwhelmed by maths to actually enjoying it. / It's about more than maths. It's about developing the confidence and resilience to face challenges, knowing they're equipped to overcome them. That's something they can carry into other areas of their lives. |
| 36 | More about me |
| 37 | Remove secondary teaching statement and description. |
| 38 | Remove qualifications paragraph, relocate QTS to credentials. |
| 39 | Remove repeated experience paragraph. |
| 40–43 | Superseded by subsequent approval: remove homepage Maths MOT promo entirely; retain standalone £45 service and existing URL, optional link on GCSE page. Keep citations and Google Business Profile unchanged. |
| 44 | Remove eyebrow. |
| 45 | A free GCSE Maths guide for parents |
| 46 | It can be difficult to know how best to support your child with their maths. I've put together a free guide to help. |
| 47 | Get your free guide |
| 48 | Remove eyebrow. |
| 49 | Frequently asked questions |
| 50 | Where do you teach? / I offer in-person tuition in Hull and surrounding areas, plus online lessons across the UK. |
| 51 | What ages do you teach? / I teach secondary school students, college students and adults. |
| 52 | Do you teach A-Level Maths? / Yes. I teach all three areas of A-Level Maths — Pure Maths, Statistics and Mechanics — and also support students resitting their exams. |
| 53 | Remove Maths MOT FAQ from homepage. |
| 54 | How much does tuition cost? / My hourly rates are: table with GCSE £40/£35, A-Level £50/£45, Functional Skills £50/£45 (in person/online); Find out what's included in GCSE tuition. |
| 55 | Remove eyebrow. |
| 56 | Get in touch |
| 57 | Fill in the form below and I'll get back to you. |
| 58 | Remove redundant enquiry heading; keep accessible form name. |
| 59 | Your name |
| 60 | Email address |
| 61 | Phone number (optional) |
| 62 | Remove tuition dropdown completely. |
| 63 | Message |
| 64 | Send enquiry |
| 65 | For information about how your enquiry is processed, please read my privacy policy. |
| 66 | Remove footer tagline. |
| 67 | GCSE, A-Level & Functional Skills Maths |
| 68 | Hull, surrounding areas and online |
| 69 | Retain phone number and email address, with links. |
| 70 | Home · GCSE tuition prices · Free parent guide |
| 71 | Retain privacy, legal and privacy settings links. |
| 72 | Retain copyright, with automatic year (static fallback). |
| 73 | Home · GCSE Maths · A-Level Maths · Functional Skills Maths · About me · Get in touch |
| 74a | Hull Maths Tutor |
| 74b | A Parent's Guide to GCSE Maths |
| 74c | Understanding GCSE Maths and how to support your child |
| 74d | Remove Free parent resource label. |
| 75 | Hull Maths Tutor \| GCSE, A-Level & Functional Skills Maths |
| 76 | Qualified maths teacher with 16 years' experience. One-to-one GCSE, A-Level and Functional Skills Maths tuition in Hull and online. |

## Technical reconciliation
- No dedicated A-Level page exists in the base source. Main navigation goes to the A-Level card; its "Find out more" opens the approved A-Level FAQ. Distinct accessible names retain each service context.
- Retain all URLs, canonicals, sitemap, privacy and social links. The approved common main navigation and brand service label are synchronised across HTML pages; other copy on secondary pages awaits review.
- GCSE page had multiple prominent MOT calls-to-action. Replace these with one optional link in the price area and clarify the existing FAQ; leave its £45 dedicated page available. Its enquiry button still works through the general message form.
- Functional Skills dedicated page had a from-£45 offer and matching schema. Update these to the confirmed fixed £45 rate for consistency.
- Removing the service dropdown changes the form payload. Keep the Netlify form name, URL, POST method, honeypot, required fields and successful redirect unchanged. For old known service-specific enquiry URLs, an editable message is prefilled only when blank. Remove the reference to the selected service from the privacy notice. This is factual synchronisation, not a legal compliance certification.
- Homepage cover is HTML, not the underlying PDF. Update only the homepage cover copy; preserve the existing Year 11 guide download and resource, whose dedicated landing page and PDF title still require a separate review.
- Retain unreviewed visual location label (Hull / UK), existing service number styling, skip link, status and privacy controls; do not alter the consent implementation.
- Minor CSS updates are homepage-scoped to accommodate the fifth credential, paragraph spacing and price table. Existing fonts, colours, photographs and logo preserved. About text placed in the right column with heading on the left; stacking remains the existing mobile layout.

## Verification and remaining gates
- Repository source reviewed against the live production commit.
- 317 static checks passed (approved content/heading/price/form/SEO/anchor routes/ARIA/duplicate IDs); JS syntax checked.
- Local Chromium executable unavailable; actual browser/responsive rendering, keyboard/mobile review, consent behaviour and real form delivery remain to be tested. No real enquiry or analytics event sent.
- Build, protected preview and production deploy identity must be verified in Netlify; do not merge or publish without further owner approval.
- Preserve prior release checklist and production build guards unchanged.
