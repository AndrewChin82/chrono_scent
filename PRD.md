# Chrono-Scent: Landing Page PRD v1.0

## 0. Document Control
| Item | Detail |
|---|---|
| Project | Chrono-Scent one-page landing page |
| Team | TBC (group name) |
| Date | 2 December 2026 |
| Version | 1.0 (workshop prototype) |
| Website language | English only |
| Built by | AI coding agent (Google Antigravity; backup: Google AI Studio), reviewed by the team |
| Status | Draft for build |

## 1. Summary and Goal
- **What it is:** A one-page landing page for Chrono-Scent, a concept stage bedside scent diffuser paired with a headband that reads the emotional signature of a chosen memory, so a matching scent can be released.
- **Single conversion goal:** Visitor taps the "Email us" button to enquire (opens an email to ckyong@kitabuild.com).
- **Success looks like:** the page opens live on a public free-hosting link, works on phone and laptop, and the main button works.

## 2. Customer and Positioning
- **Target customer:** Grieving individuals who want a gentle way to feel close to a cherished memory.
- **Their problem:** Photos and videos capture sight and sound, but scent, the sense most directly wired to the brain's emotional and memory centres, cannot be recorded, archived or replayed.
- **Positioning sentence:** For grieving individuals who miss the scent of a cherished memory, Chrono-Scent is a bedside scent experience that recreates the emotional feel of that memory, unlike photos, videos or ordinary perfume that cannot hold a memory's scent.

## 3. Scope (MoSCoW)
| Priority | Items |
|---|---|
| Must-Have | Hero · Problem and Solution · Benefits · Trust (research background and concept stage note) · Final Call-to-Action (email button, price line) · Footer with contact |
| Should-Have | How it works (3 steps) · FAQ · About us (team story) |
| Could-Have | Concept image row (3 images) shown inside the How it works section, not as a separate section |
| Won't-Have (this version) | Login, payment or checkout, database, back-end, user accounts, admin panel, chatbot with API key, multi-page site, contact form that sends email by itself (needs a back-end; replaced by a `mailto:` button), language switch, medical or therapy claims |

## 4. Page Structure and Draft Copy
Build the sections in this order. All text below is DRAFT COPY for the team to review.

### 4.1 Hero
- Headline: "Some memories have a scent. Now they can come back."
- Sub-headline: "Chrono-Scent is a concept that turns the feeling of a cherished memory into a scent you can return to, whenever you need a quiet moment."
- Main button: label "Email us about Chrono-Scent" → opens `mailto:ckyong@kitabuild.com?subject=Chrono-Scent%20enquiry`
- Small label under button: "Concept stage. Not yet available to buy."
- Image: AI generated or free licence image of a bedside diffuser in a calm room, with a visible "Concept illustration" label. Filename `assets/hero.jpg` (or placeholder).

### 4.2 Problem and Solution
- Problem: "Photos hold what you saw. Videos hold what you heard. But scent, the sense most closely tied to memory and emotion, cannot be saved or replayed."
- Solution: "Chrono-Scent is designed to read the emotional signature of a memory you choose, then release a matching scent from a bedside diffuser."

### 4.3 Benefits
1. **Instant emotional grounding:** a familiar scent to settle into during a hard moment.
2. **Long distance intimacy:** a way to feel close to someone who is far away. (TBC: team to confirm how this works before launch.)
3. **Gentle recall:** revisit a cherished memory at your own pace. Not a medical treatment.

### 4.4 Offer and Price
- Display: "Price: Contact us for price." Button repeats the email action.

### 4.5 Proof / Trust
- No real customer feedback, numbers or product photos exist yet. **NO fake testimonials, ratings, awards or numbers.**
- Short research note (general background, not proof that Chrono-Scent works):
  - "Research using brain imaging found stronger activity in memory and emotion areas of the brain when people recalled a memory triggered by a personally meaningful scent." Source: https://pubmed.ncbi.nlm.nih.gov/14670575/
  - "Signals from the nose travel to the brain regions linked to memory and emotion." Source: https://www.scientificamerican.com/article/smells-like-old-times
- Concept stage note: "Chrono-Scent is a concept in development. It is not a medical device and does not replace professional support."
- Support line (suggestion, team to confirm): "If you are struggling, please reach out to someone you trust or a local support service." Specific helpline: TBC (team must verify before adding).

### 4.6 Other chosen sections
**How it works (DRAFT, team to confirm each step):**
1. Choose a memory you want to return to.
2. The headband reads the emotional signature of that memory.
3. The bedside diffuser releases a matching scent.
- Concept image row: 3 images, each labelled "Concept illustration".

**FAQ (DRAFT):**
- What is Chrono-Scent? "A concept for a bedside diffuser and headband that turns the emotional feel of a memory into a scent."
- Can I buy it now? "Not yet. It is at concept stage. Email us to ask about updates."
- Is it a medical treatment? "No. It is not a medical device and does not replace professional support."
- How much does it cost? "Contact us for price."
- What happens to my data? "TBC. The team must decide and write this answer before launch."

**About us (DRAFT):** "TBC: 2 to 3 lines from the team on who you are and why you care about grief and memory."

### 4.7 Final Call-to-Action
- Line: "Want to know more, or be first to hear about Chrono-Scent? Send us an email."
- Button: same action as the hero button (`mailto:` link). Price line: "Contact us for price."

### 4.8 Footer
- Chrono-Scent · Email: ckyong@kitabuild.com · `© 2026 Chrono-Scent`
- Small note: "Concept stage. Not a medical device. This page does not collect your data; the email button opens your own email app."

## 5. Design Specification
- **Style:** Clean and modern, calm and gentle (grief sensitive). Mostly white space, one soft accent.
- **Colours (proposed, team may change):** primary `#4A5D6B`, accent `#C8A27C`, background `#FAF8F5`, text `#2B2B2B` (check contrast: white text on primary, dark text on background)
- **Fonts:** heading Lora, body Inter (Google Fonts, max 2). Fallback to system serif and sans.
- **Layout:** mobile-first, one column on phone, centred content on laptop, generous spacing, buttons at least 44 px tall. No autoplay, no flashing, no loud animation.
- **Images:** free licence images (licence checked, credit noted if required) or AI generated images. Every AI image carries a visible "Concept illustration" label. Each image has `alt` text and is compressed (target under 300 KB). No logos, characters or photos taken from other brands or Google image search.
- **Logo:** text logo "Chrono-Scent" (no image logo yet).

## 6. Tech Stack and Constraints (fixed)
- Static site: `index.html`, `style.css`, `script.js`, folder `assets/`
- Plain HTML5, CSS3 and JavaScript only. **No framework, no build step, no npm install required.**
- No back-end, no database, no API keys, no secrets anywhere in the code
- Contact only through the `mailto:` link
- Folder structure:
  - `index.html`
  - `style.css`
  - `script.js`
  - `assets/` (images, logo)
  - `README.md`
  - `.gitignore`
- Repository: GitHub, **public**
- Hosting: Vercel, free tier

## 7. Functional Requirements
| ID | Requirement | Acceptance test |
|---|---|---|
| FR-1 | Page shows all Must-Have sections in the order in Section 4 | Scroll top to bottom, nothing missing |
| FR-2 | Main button performs the conversion action | Tap button on phone: email app opens with To ckyong@kitabuild.com and subject "Chrono-Scent enquiry" |
| FR-3 | Navigation links (if any) scroll to the right section | Click each link |
| FR-4 | Page is responsive from 360 px to 1440 px wide | Browser device toolbar at phone, tablet and laptop sizes: no sideways scrolling, no overlapping text |
| FR-5 | All images load and have `alt` text | Check each image |
| FR-6 | External links open safely (`target="_blank"` with `rel="noopener noreferrer"`) | Inspect links |
| FR-7 | FAQ items expand and collapse | Click each question |
| FR-8 | Every AI generated image shows a "Concept illustration" label | Check each image |
| FR-9 | No text claims the product treats, heals or cures anything | Read all copy against the Won't-Have list |

## 8. Non-Functional Requirements
- Opens with **no errors** in the browser console
- Total page size reasonable on mobile data (target under 2 MB including images)
- Basic SEO: `<title>`, meta description, one `<h1>`, logical heading order
- Basic accessibility: readable contrast, `alt` text, buttons reachable by keyboard
- Works in current Chrome on phone and laptop

## 9. Security and Content Safety (light-touch, sized for a static page)
**Project:**
- No passwords, tokens, API keys or `.env` files in the repository. `.gitignore` is present.
- The repository is public: only public information goes in. No IC numbers, personal addresses or private phone numbers.
- The email shown (ckyong@kitabuild.com) is owned by the team and approved for public display. Expect spam; team to be aware.
- This version collects no personal data on the page.
- No fake testimonials, fake ratings, fake awards, or "guaranteed" claims that are not true.
- No medical or therapy claims. Grief is a sensitive topic: keep wording gentle and honest.
- Images, fonts and logos are own work, AI generated and labelled, or have a free licence the team has checked.

**Working with the AI agent:**
- Never paste passwords, tokens or API keys into any AI chat or file.
- Keep the agent set to **ask before running terminal commands** (do not allow auto-run), if the tool has this setting.
- **Review every change** before accepting it. No "accept all".
- Do not let the agent install packages or add libraries that this PRD does not need.
- If the agent wants to open an unknown website or run an unexpected command, stop and ask the trainer.

## 10. Build Plan (phases for the agent)
1. **Scaffold:** create the file structure and a working empty page. Stop and show the preview.
2. **Hero + main button:** build and test the email action first. Stop and show the preview.
3. **Remaining sections** in the order of Section 4.
4. **Responsive and polish:** phone first, then laptop, spacing, colours, images.
5. **Checks:** run through Section 12 and fix problems.
6. **Publish:** push to the GitHub repo and deploy on Vercel (Section 11).

## 11. Repository and Free Hosting
1. Create a GitHub account using a group email the team owns (never share the password or token with any AI). Username: TBC.
2. Create a **public** GitHub repository named `chrono-scent-landing`.
3. Put the project files in the main branch.
4. Hosting: Vercel. Sign in with GitHub, import the repository, choose "Other" as the framework, leave the build command empty, and deploy.
5. Open the live link on a phone and confirm it matches the local preview.
6. Free-plan limits change. Vercel's free Hobby plan is meant for non commercial use, so the team checks Vercel's current terms before using the page for a real business. Backup: GitHub Pages.
- **Live link:** TBC (filled in after publishing)
- **Repo link:** TBC

## 12. Test Checklist (manual, before presenting)
- [ ] Opens on phone and on laptop from the live link
- [ ] Main button works (tap it, email app opens with the right address and subject)
- [ ] Every section present, no spelling mistakes, no placeholder text such as "Lorem ipsum" or "TBC" left visible
- [ ] No sideways scrolling on phone width
- [ ] Images load, text is readable, every AI image labelled "Concept illustration"
- [ ] No medical or therapy claims anywhere
- [ ] Contact details are correct and public-safe
- [ ] No secrets or private data in the repository

## 13. Definition of Done
Done means: the page is live on a free-hosting link, all Must-Have sections work, the main button works, the Section 12 checklist is fully ticked, and the team can explain the target customer, the marketing angle and how they improved the page with AI.

## 14. Risks and Mitigations
| Risk | Likelihood | Mitigation |
|---|---|---|
| Prompt too vague, agent adds unwanted features | High | Follow this PRD only; Won't-Have list is binding |
| Agent free usage limit runs out | Medium | Switch to Google AI Studio with the backup prompt in the Appendix |
| Page looks broken on phone | Medium | Build mobile-first, test at phone width after every phase |
| Missing images or content | Medium | Use labelled placeholders; replace later |
| Wording sounds like a medical or "it works" claim to a vulnerable audience | Medium | FR-9, concept stage notes, gentle wording, team review |
| Secret or private data pushed to public repo | Low | Section 9 rules; review before every commit |

## 15. Future Features (not in this version)
Online payment or pre-order, waitlist database, login, contact form with automatic email, bilingual switch, blog. Each would need a back-end and moves to a later full-stack project.

## 16. Open Items and Assumptions
- Open (TBC):
  - Team or group name
  - How "long distance intimacy" actually works (confirm before launch)
  - Confirm the 3 "How it works" steps match the real concept
  - FAQ answer on data privacy (the headband reads neural signals)
  - About us story (2 to 3 lines)
  - A verified local support resource or helpline, if the team wants to add one
  - GitHub username, live link and repo link
- Assumptions made by default:
  - Product is concept stage and not yet for sale (not stated by the team; confirm)
  - Proof: none exists yet (Q6 option D), plus a general research note with sources
  - Price display: "Contact us for price"
  - Conversion: `mailto:` button instead of a contact form, because a form that emails by itself needs a back-end
  - Palette, fonts and the text logo are proposals
  - GitHub account to be created by the team
  - Concept images sit inside the How it works section so the page stays at 9 sections

## Appendix A: Kickoff Prompt for the AI Coding Agent (paste into Antigravity)
"You are building a one-page business landing page. Read the file PRD.md fully before doing anything. Follow it exactly: static HTML, CSS and JavaScript only, no frameworks, no back-end, no installs, no new features beyond the PRD. Do Phase 1 (Scaffold) only, then stop and show me the preview. Ask me before running any terminal command. If anything in the PRD is unclear, ask me instead of guessing."

Then, one phase at a time: "Now do Phase 2." / "Now do Phase 3." and so on.

## Appendix B: Backup Prompt for Google AI Studio
"Read the PRD below. Build this as plain HTML, CSS and JavaScript in exactly three files (`index.html`, `style.css`, `script.js`). Do not use React, Vue, Node or any build tool. Follow the scope in the PRD and add nothing extra. Show each file in a separate code block with its file name. [Paste the full PRD here]"
Then copy each file into the project folder and continue the build plan.
