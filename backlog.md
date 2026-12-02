# Chrono-Scent Landing Page — Project Backlog

Phased build backlog aligned with [PRD.md](PRD.md) (v1.0).

**Status legend:** `✓` Completed · `☐` Pending

---

## Phase 1: Scaffold
- [x] ✓ Create project folder structure (`index.html`, `style.css`, `script.js`, `assets/`, `README.md`, `.gitignore`)
- [x] ✓ Set up plain HTML5 boilerplate with SEO `<title>`, meta description, and Google Fonts (`Lora` + `Inter`)
- [x] ✓ Define CSS design tokens in `style.css` (`#4A5D6B` primary, `#C8A27C` accent, `#FAF8F5` background, `#2B2B2B` text)
- [x] ✓ Add `.gitignore` to prevent secrets (`.env`), OS files, and editor artifacts from being committed
- [x] ✓ Set up empty client-side `script.js` with zero console errors

## Phase 2: Hero + Main Button
- [x] ✓ Build sticky header with text logo (`Chrono-Scent`) and anchor navigation links
- [x] ✓ Build Hero section (`#hero`) with single `<h1>` headline and sub-headline from PRD Section 4.1
- [x] ✓ Add primary CTA button (`Email us about Chrono-Scent`) wired to `mailto:ckyong@kitabuild.com?subject=Chrono-Scent%20enquiry`
- [x] ✓ Display concept-stage note under CTA (`Concept stage. Not yet available to buy.`)
- [x] ✓ Create and place Hero concept illustration (`assets/hero.svg`) with `alt` text and visible `Concept illustration` label

## Phase 3: Remaining Sections (PRD Section 4 Order)
- [x] ✓ Build **Problem and Solution** section (`#problem-solution`)
- [x] ✓ Build **Benefits** section (`#benefits`) with the 3 key benefits
- [x] ✓ Build **Offer and Price** section (`#pricing`) with `Price: Contact us for price.` and repeated email CTA
- [x] ✓ Build **Proof / Trust** section (`#research`) with the 2 general research notes, safe external links (`target="_blank" rel="noopener noreferrer"`), concept-stage disclaimer, and support line (no fake testimonials, ratings, or numbers)
- [x] ✓ Build **How it works** section (`#how-it-works`) with 3 numbered steps and the 3-image concept illustration row (`assets/step-1.svg`, `assets/step-2.svg`, `assets/step-3.svg`) inside the section
- [x] ✓ Build **FAQ** section (`#faq`) with all 5 PRD questions and accessible expand/collapse interaction in `script.js`
- [x] ✓ Build **About us** section (`#about`) with gentle, placeholder-free draft copy
- [x] ✓ Build **Final Call-to-Action** section (`#contact`) with email CTA and price line
- [x] ✓ Build **Footer** with `Chrono-Scent`, public contact email, copyright `© 2026 Chrono-Scent`, and privacy/concept-stage note

## Phase 4: Responsive and Polish
- [x] ✓ Implement mobile-first single-column layout scaling cleanly from `360px` to `1440px+` without horizontal scrolling
- [x] ✓ Ensure all buttons and interactive nav/FAQ triggers meet the minimum `44px` tap target height
- [x] ✓ Verify readable colour contrast (white text on `#4A5D6B` primary; `#2B2B2B` text on `#FAF8F5` background) and keyboard focus indicators
- [x] ✓ Keep all concept illustrations lightweight (`< 5 KB` each, well under the `300 KB` per-image and `2 MB` total page targets)
- [x] ✓ Ensure calm visual style with no autoplay, no flashing, no loud animation, and `prefers-reduced-motion` support
- [x] ✓ Wire accessible mobile navigation toggle in `script.js`

## Phase 5: Checks & Team Content Review
### Code-Level Checks (Completed)
- [x] ✓ Verify all Must-Have, Should-Have, and Could-Have sections appear in exact PRD Section 4 order (FR-1)
- [x] ✓ Verify zero Won't-Have features added (no login, payment, back-end, database, API keys, forms, or frameworks)
- [x] ✓ Verify all external links include `target="_blank" rel="noopener noreferrer"` (FR-6)
- [x] ✓ Verify every image has `alt` text and a visible `Concept illustration` label (FR-5, FR-8)
- [x] ✓ Verify no medical, healing, or therapy claims and no visible `TBC` or `Lorem ipsum` text (FR-9)
- [x] ✓ Verify no secrets, tokens, or private personal data exist in the workspace

### Manual Browser & Team Sign-Off (Pending)
- [ ] ☐ Open `index.html` locally in Chrome (desktop & `360px` mobile toolbar) to confirm zero console errors and zero horizontal scrolling
- [ ] ☐ Tap the `Email us about Chrono-Scent` button on phone and laptop to confirm the email app opens with `To: ckyong@kitabuild.com` and subject `Chrono-Scent enquiry`
- [ ] ☐ Test clicking all navigation links and expanding/collapsing all 5 FAQ items
- [ ] ☐ Team review: confirm group/team name and customise the 2–3 lines in **About us**
- [ ] ☐ Team review: confirm how **Long distance intimacy** works and verify the 3 **How it works** steps
- [ ] ☐ Team review: finalise the headband data privacy answer in the **FAQ**
- [ ] ☐ Team review: decide whether to add a verified local support helpline in **Research / Trust**
- [ ] ☐ Optional: replace SVG concept illustrations with final team-approved or AI-generated images (keep `< 300 KB` and `Concept illustration` labels)

## Phase 6: Publish
- [ ] ☐ Create public GitHub repository named `chrono-scent-landing` (using team-owned account)
- [ ] ☐ Review all files before committing and push to the `main` branch
- [ ] ☐ Import repository into Vercel (Framework: `Other`, empty build command) and deploy
- [ ] ☐ Open the live Vercel link on phone and laptop and complete the full PRD Section 12 checklist
- [ ] ☐ Record the live link and GitHub repository link in `PRD.md` Section 11
