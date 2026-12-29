# Rank-and-Rent Website Build Playbook (2026)

**Purpose.** This document is a build specification for rank-and-rent lead generation websites. It is given to an AI assistant editing or building a website. Treat every section as binding rules unless the operator overrides them in chat. The operator runs Compass Camper LLC (Oregon) and follows honest, compliant rank-and-rent practices: no fake reviews, no fake GBPs in cities the operator does not live in, no fabricated credentials, real LLC disclosure in the footer.

**Source of authority.** This playbook is synthesized from a 2026 teardown of 10 live rank-and-rent sites in Ippei Kanehara's portfolio (~150+ sites, 10+ years of operating history) plus 2026 SEO research on Google updates, AI Overviews, and local ranking factors. The playbook keeps what works in his system and strips out the parts that are technically against Google policy or that create reputational/legal exposure.

**Style rules for all content generated under this playbook.**
- No em dashes anywhere. Use commas, periods, parentheses, or "to" instead. Em dashes feel AI-generated.
- Numbers under 10 spelled out. 10 and above use digits.
- Currency formatted as $3,500 with no space after the dollar sign.
- Phone numbers formatted as (XXX) XXX-XXXX with `tel:+1XXXXXXXXXX` links.
- Service URL slugs lowercase with hyphens.
- Service names capitalized consistently across the site.

---

## SECTION 0: VISUAL DESIGN DISTINCTIVENESS (read before building any component)

The prime directive: if a stranger glances at the page for two seconds and thinks "an AI made this," the build failed, no matter how clean the code or the SEO. Every site gets a distinct, subject-specific, human-studio look. The default sleek-generic look, the one the model reaches for on autopilot and the one every other AI-built lead-gen site wears, is the failure mode, not the floor. This is a money rule: the site is the product a tenant judges, a visually identical portfolio is a detectable footprint, and a hand-made set of assets defends a higher exit multiple than one template cloned many times.

The full rules and the executable loop live in two places you must use on every build:

- reference/CLAUDEwebdesign_copy.md: the base design rulebook (the AI-fingerprint bans, the palette and type protocol, the one-signature-element rule, the responsive floor). It rides into every site repo as CLAUDEwebdesign.md.
- The `site-design` skill (in this plugin under skills/): the executable loop that closes the gap prose rules cannot. Bans only get a build to generic-safe, which is still cookie-cutter. Distinctiveness has to be manufactured: pin a design brief tied to the subject and metro, gather three to five concrete exemplars from premium adjacent categories (never from other lead-gen sites), then build section by section against them, translating the treatment onto this site's own tokens, never copying. The skill carries the per-niche exemplar registry.

Two newer tells to treat as bans, on top of the CLAUDEwebdesign list: a plain 2x2 card grid reads as generated (break the grid), and the raw output of a drafting artifact carries a spottable house look (use it for a skeleton only, then rebuild against the exemplars).

Portfolio variance: no two sites share a palette, a type pairing, or a layout archetype. Read the sibling site's design record before building and change a lane on each axis. Capture this site's design record (palette hexes, display-plus-body pairing, the one signature element, the layout archetype) at build-record time.

The gate: run the `site-design-qa` skill on each finished section and once on the full page before the build PR merges. It screenshots the section and returns a pass or fail verdict table against the vibe-check, and never edits unprompted. A build can pass every compliance grep and still ship the templated look, so this visual gate is separate from and additional to the compliance CI. One reconciliation with Section 2: the homepage differentiators block (Section 2, item 5) is a verifiable-specifics list, not a generic slogan section. Give it a concrete subject-specific heading, never the words "Why Choose Us," and it clears the gate.

The design license is visual and editorial only. It never buys a compliance shortcut: the copy, schema, disclosures, and forbidden-language rules are identical in a bold build and a plain one, and COMPLIANCE_STANDARDS.md wins every conflict.


### The fixed hero backdrop (portfolio standard, operator instruction 2026-08-20)

**Every site's hero photograph is a fixed backdrop that the page scrolls over.** It is not a
banner image inside the flow, and it is not repeated per page: one photograph sits behind the
whole site, the hero band is a window onto it, and the content panel slides up over it.

Build it this way, because the obvious way is broken on phones:

1. **A `position: fixed` layer, never `background-attachment: fixed`.** iOS Safari ignores that
   property and Android repaints it badly, which fails on exactly the devices homeowners use.
   The layer holds the image at `width:100%; height:100%; object-fit: cover`, `z-index: -1`.
2. **`html` carries the solid background color; `body` is transparent.** A `body` with a
   background paints straight over the fixed layer and the effect silently disappears.
3. **The content panel is opaque.** Below the hero window, everything sits on the page color so
   type never fights the picture. This is what makes it legible rather than decorative.
4. **A scrim over the backdrop**, darkest where the hero type sits, plus a text shadow on the
   hero heading and lede. A photograph has bright patches wherever it likes, and a long lede
   runs past the darkest part of the gradient on a narrow screen.
5. **One layout prop, not per-page markup**: a tall window on the homepage that renders the
   hero over the photograph, a short window everywhere else. Every page then shares the
   backdrop and only the window height changes.
6. **The backdrop is decoration**: `alt=""` and `aria-hidden`, because the page already says in
   words everything the photograph shows.
7. **Check it by rendering at desktop and mobile widths.** The mobile failure mode is legibility,
   and it does not show up in the source.

The photograph still obeys the image standard in full: no text, no logos, no crew, no branded
vehicles, no faces, and provenance logged in image-licenses.md.

---

## SECTION 1: SITE ARCHITECTURE

### Target URL count on launch

Build to 25 to 45 URLs at launch, not 5 to 10. Thin sites do not rank in 2026. Sterling Sky's safe range is under 50 pages for new domains, scaling to 200 max. Stay in the 25 to 60 range for the first 12 months.

### Two-axis sitemap

Every site has two ranking axes: services and locations. Build out:

| Component | Count | URL pattern |
|---|---|---|
| Core pages | 4 to 6 | `/`, `/about`, `/contact`, `/services`, `/locations`, `/privacy`, `/terms` |
| Service pages | 12 to 25 | `/{service-slug}` |
| City pages | 8 to 20 | `/{city-slug}-{state-abbr}` (e.g., `/broken-arrow-ok`) |
| Neighborhood pages (optional) | 3 to 8 | `/neighborhoods/{neighborhood-slug}` |
| Blog posts (optional) | 0 to 15 | `/blog/{post-slug}` |
| Pillar content (optional) | 1 to 3 | `/{topic-pillar-slug}` |

### URL convention

- Flat structure. Service slugs at the root: `/water-damage-repair`, not `/services/water-damage-repair`. This is Ippei's pattern and it ranks.
- Lowercase, hyphenated.
- City pages use state abbreviation suffix: `/broken-arrow-ok`, `/jenks-ok`.
- No trailing slashes, no `.html` extensions.

### Internal linking

- **Footer mega-nav** linking to every Service and every Location on every page. This is hub-and-spoke from the footer.
- Every page receives one link from every other page via this footer.
- In-body contextual linking is optional. Ippei's portfolio mostly skips it.
- Service pages link to 3+ other services and 2 to 3 city pages.
- City pages link to 3+ services and 3 to 4 adjacent cities.

### Navigation menu

- Primary nav: Home, Services (dropdown of all sub-services), Service Areas (dropdown of all cities), About, Contact.
- Phone CTA pinned right in the nav.
- Sticky mobile bar with click-to-call at the bottom of every page.

---

## SECTION 2: HOMEPAGE FORMULA

Word count: 1,800 to 3,000 words.

Section order (12 sections, locked):

1. **Trust strip in header.** Logo and phone with click-to-call. On a rented site only, add "Licensed and Insured" plus the tenant's real license number. A site that sells its leads prints no license or insurance claim here. Never reuse a license number across sites with different niche categories.
2. **H1 with brand + service cluster.** Formula: `{Brand Name}: {Service Type} in {City}, {State}`. Example: "Tulsa Foundation Experts: Foundation Repair, Pier Installation, and Crawl Space Solutions in Tulsa, OK."
3. **Intro paragraph (2 to 3 paragraphs, 100 to 200 words).** Mention years of experience (real numbers only), city name in the first 100 words, and the climate/soil/local condition that drives the niche.
4. **Lead form directly under the hero, as section two.** Exactly six visible fields plus the TCPA consent block. Full spec in SECTION 2A, which is locked and overrides any older field list. This section sits ABOVE the education content, never below it, and the hero button jumps to it rather than linking off to /contact.
5. **Differentiators list (8 to 12 bullets), under a concrete subject-specific heading, never the generic "Why Choose Us" slogan.** Each bullet is a verifiable specific. "48 foundations stabilized in Tulsa County since 2024" beats "1,000+ happy customers." The verifiable-specifics content is required; the generic "Why Choose Us" framing is a banned AI tell (Section 0 and CLAUDEwebdesign), so title this block for the subject, not with the slogan.
6. **Services grid (4 to 10 H3 cards).** Each card has an image, the service name, a 2-paragraph blurb, and a link to the full service page.
7. **Process or "Our Approach" numbered steps (3 to 7 steps).** Inspection, diagnosis, written estimate, work. A rented site may end on the warranty handoff. A site that sells its leads tells people to get any warranty in writing, because we do not know who will do the work.
8. **Cost-range table.** Real local ranges. Foundation repair: steel push piers $1,400 to $2,500 per pier, helical piers $1,500 to $3,000, polyurethane foam jacking $5 to $25 per square foot. Annotate as "{Year} {Metro} market ranges, updated annually."
9. **Testimonials grid (3 to 5).** Use only real testimonials from real customers with explicit consent. Never invent named customers. If no real testimonials exist yet, omit this section. Do not fabricate.
10. **FAQ accordion (5 to 10 Q&As).** Cost, timeline, warranty, materials, process, climate, licensing.
11. **Final CTA + phone repeat.** Form + click-to-call.
12. **Footer.** Phone with click-to-call, 5-social-icon row, full mega-nav of Services and Locations, real LLC disclosure with copyright, and the compliance disclaimer. NO street address, NO business hours, NO Google Maps embed: no operating address appears on any site (operator ruling 2026-07-22), so a map pin would have to be invented, which is the fake-premises tripwire. See Section 8, Service-area map.


### Homepage imagery is not optional (operator instruction, 2026-08-20)

Verbatim: "theres just one boring photo (fine) on the home page but no other septic related photos on the home page. this is bad and should be updated for future builds too. These sites need to be less boring."

**The bar: at least five photographs on the homepage, and each one sits next to the thing it illustrates.** A hero image alone is a failure, whether or not the hero is a fixed backdrop. A homepage that is a wall of text with one picture at the top does not read as a business a contractor would rent.

- **Photograph the subject, not the mood.** The correct equipment for the trade, rendered accurately, in the metro's real setting: the tank going into the ground, the part a homeowner actually sees in their lawn, the thing an inspector opens, the ground after the work. Not stock houses and not abstract textures.
- **Every image earns its position.** Place it beside the section whose question it answers, so it explains rather than decorates. An image dropped in as filler is worse than white space.
- **Reuse across pages is allowed and honest** when the image belongs to the topic in both places, and the homepage instance links on to the page that owns it.
- **The gates do not move.** No text in the image, no crew, no branded vehicles or uniforms, no performed-work read, anonymized people only. Screen the pixels, never the prompt. Full generation standard: `wiki/build/image-generation.md` in compass-kb.
- **Weight is a budget, not an excuse.** Five to seven images at 900px wide in WebP lands around 500 KB, well inside the 1.5 MB page budget. Lazy-load everything below the hero.

The check at build time: scroll the rendered homepage. If two full screens pass with no photograph, the page is not done.
---

## SECTION 2A: LEAD CAPTURE (locked; built in, never retrofitted)

A lead is the product the tenant rents, so every point of conversion rate is rent leverage. These elements ship in the first build batch. They are not a later pass and not optional.

Every item below traces to a defect found on a live portfolio site, which is why the list is specific rather than general advice.

**The form**

1. **Exactly six visible fields: name, phone, email, city, what the job is, and when they want it built** (operator instruction 2026-09-14, which replaced the four-field ask). Phone and email are both required, so a lead that does not answer the phone is still reachable, and the endpoint's spam scoring stops charging 50 points for a submission with neither. Nothing else goes on: these six and no seventh.

1b. **Every visible field is required** (operator instruction 2026-09-18, swept across all 61 sites the same day). Not just phone and email: name, the location field, the job or situation dropdown, the timeline dropdown, any free-text notes box, and the TCPA consent box. The only fields that stay unrequired are hidden tracking inputs and the spam honeypot, and a required honeypot would block every real submission. **Expect submissions per visitor to fall again, on top of the six-field drop.** Same trade as 1a: a partly filled lead nobody can act on is not worth what the raw count implies, whether the site is rented or sells its leads. Reversing is a portfolio re-sweep on measured volume, the operator's call.

1a. **What the four-field rule bought, and what the operator traded it for.** The retired rule was evidence-backed: a phone field alone costs 30 to 48 percent of completions, and every added required field costs more. The trade is deliberate and belongs to the money model rather than to conversion rate. A rented site earns a commission on contracts that close. A site that sells its leads is paid by the company that receives the request (2026-12-29). On both, a lead with two contact channels and a stated timeline is worth more to a contractor than a lead with one channel and no timeline. **Expect submissions per visitor to fall. That is the known price, not a defect to fix by quietly dropping a field.** If it falls far enough to hurt, the decision to reverse is the operator's, made on measured form volume, and it is a portfolio re-sweep rather than a per-site edit.
2. **Every dropdown leads with an empty placeholder option, and keeps a neutral answer inside the list.** The placeholder is `<option value="" disabled selected>Choose one</option>`; the neutral answer, for example "Not sure yet", stays as a real selectable option below it. Both parts matter. A dropdown with no neutral default silently submits its first real option for every visitor who never touches it, which the contractor reads as a stated fact, and a dropdown whose default already holds a real value makes `required` do nothing at all. That second half is the 2026-09-18 correction: before the sweep, every timeline dropdown in the portfolio defaulted to "Not sure yet", so marking it required would have enforced nothing.

2a. **The timeline control is a dropdown, never a free-text box or a date picker.** A free-text box returns unsortable prose and a date picker asks for a precision nobody has before a contractor has seen the lot. Five options plus the neutral default, worded so the contractor can sort by them: as soon as possible, within three months, three to six months, more than six months out, and pricing it for a budget. That last one is the valuable one: it tells a contractor which leads to call last without the homeowner having to say so.
3. **Check required flags and select defaults, not just the field count.** One live site had phone optional while email was required. Under item 1b every visible field is required, so the defect to look for now is any visible control without `required`, and any dropdown marked required whose default option carries a real value, which passes validation without the visitor ever choosing. The 2026-09-18 sweep made 228 such fixes across 61 sites, and 10 of those sites had a TCPA consent box that was not required at all. **Sweep the portfolio by branch name, not by default branch:** two site repos default to a `claude/scaffold-*` docs branch while the live site is on `main`, so a sweep that clones default branches skips them and reports a clean run.

3a. **Every form carries a spam honeypot, and it has to be genuinely invisible.** The lead endpoint scores a filled honeypot at 100, its single strongest signal, and a form without one gives it nothing to score. Take the field out of the layout and collapse it to an empty box on the input itself, not only on its wrapper: an ancestor with `overflow: hidden` clips what a person sees but does not change the child's layout box, so a honeypot collapsed only at the wrapper still measures as a real field and will trip a tap-target or field-count check. Keep it out of the tab order and off autocomplete, and prefer that to `display: none`, which some bots read as a field to skip. **And never mark it required.** Item 1b makes every visible field required, and the 2026-09-18 sweep that applied it also put `required` on the invisible honeypot on three sites (alamometalbuildings.com, thegutterreport.com, woodfloorreport.com). An empty required input the visitor cannot see or focus fails browser validation, so every real submission on those three sites was blocked for two days until it was found and fixed on 2026-09-20. A render check cannot see this by counting fields or by visibility; it has to fill every visible field and ask the browser whether the form validates (`form.checkValidity()`), and it has to assert the honeypot carries no `required` attribute. The Central Texas render-check.mjs does both; carry that check into every future build.

**Placement and the ask inventory**

4. **The homepage form sits directly under the hero, as section two**, before any education content. The hero's primary button jumps to the form anchor rather than routing to /contact.
5. **Every page a visitor can reach carries at least one ask**: a form, a call link, or a CTA band. Count the pages with no ask before tuning the ones that have one. Hub pages are the usual miss: a /locations hub that several town pages link into is a real landing page and needs the CTA band.

**The phone**

6. **Sticky mobile call bar that prints the digits**, never a "Call Now" label. A local area code is itself local proof, and the number is what a homeowner dials from a second device.
7. **Check the breakpoint.** The bar renders through tablet widths, not only below the smallest breakpoint.
8. **A desktop phone line directly under the form**: "Prefer to talk? Call (XXX) XXX-XXXX". The sticky bar is mobile only, so without this a desktop visitor sees no number below the header.
8a. **Call, never text. No `sms:` link anywhere on any site, ever** (operator instruction 2026-08-11). The published numbers do not receive texts, so "Call or text", "Text us", "Or text your name to ..." and every variant is a channel that silently drops the lead. Say call. This also covers copy that only implies it, such as a privacy page listing "call and text records if you contact our phone number", because a reader takes that as permission. One site shipped an `sms:` link and a text invitation on all 27 of its pages. Check the BUILT HTML: `grep -r "sms:" dist` must return nothing. Consent copy is a separate matter, see Section 11.

**What the copy may and may not promise**

9. **The routing line prints under every form submit and in the sitewide CTA band.** One shared config string, not per-page copy. Which line depends on the kind of site (COMPLIANCE_STANDARDS.md, "Two kinds of site"):
   - **A site that sells its leads (the default since 2026-12-29):** "A local [NICHE] business serving [market] will reach out about your project." A site that already says how fast requests go out may keep that as its own sentence, about our sending and never about their calling: "Requests usually go out within about an hour during the day."
   - **A rented site:** "Your request goes to a [licensed or independent] local [trade] contractor serving [market], not a national lead list."

   The rented line used to be the only one, on the reasoning that the site controls its own routing so it is always true. It is only true on a rented site.
10. **On a rented site, choosing "licensed" or "independent" is a threshold test, not a does-the-state-license-it question.** A site that sells its leads uses neither word in this line, because we do not know who will call. The test: does EVERY contractor the promise could route to actually hold the license. A state license that attaches only above a dollar threshold fails the test when typical jobs fall below it. Worked cases: Louisiana residential roofing attaches at $7,500 and Mississippi at $10,000, so both print "licensed"; Tennessee contractors attach at $25,000 and North Carolina general contractors at $40,000, above most jobs in those trades, so both print "independent"; a permit or registry with no dollar floor (a septic installer permit, a state radon license) prints "licensed". Where the state licenses nothing in the trade, print "independent". **Where a verified public registry exists, name the registry instead of a license status**, which is stronger and sidesteps the question entirely.
11. **Never promise contractor behavior.** No response times, no "call answered live", no "same-day estimate", no "contacts you within one business day", until a signed tenant commits to it in writing. The site can promise its own routing; it cannot promise someone else's conduct. The one exception is the line in item 9, which says a local business will reach out and never says when.
12. **No text-us line** until inbound SMS is confirmed to reach a human who reads it. A printed text ask on a voice-only number swallows homeowners' messages silently.

**Consent and the pages that describe the form**

13. **The consent block sits beside a required checkbox that starts empty, and its exact wording is saved with every lead** in a hidden field named `consent_text`, built from the same constant as the label (operator instruction 2026-12-29). On a site that sells its leads it names the site brand, the lead buyer, and a local [NICHE] business. Templates and the saved-record rules: COMPLIANCE_STANDARDS.md.
13a. **The consent block names exactly the channels the form collects, and never names text messaging** (operator instruction 2026-08-11, unchanged). The form now collects an email, so the consent names the phone number and the email address, and the opt-out is asking to be removed during any call or replying to any email. No form on any site consents to texts, because the numbers do not send them, and "reply STOP to any text" points at a mechanism that does not exist. Canonical templates: COMPLIANCE_STANDARDS.md. **The field and the consent move in the same commit, in both directions:** consent naming a channel the form does not collect is over-disclosure, and a form collecting a channel the consent does not name is contacting people on a channel they never agreed to. The second is the worse one.
13b. **Sweep the copy that describes who gets the request.** Changing the consent changes what the rest of the site may say. When a site moves from rented to selling its leads, look for "we do not sell your information" on the privacy page and in the CTA band, "not a national lead list" under the form, "one request, one contractor" in a hero, "we confirm the builder is on the roster" on an about page, "licensed", "certified" or "insured" said of whoever calls or does the job, the rented-site footer, and the same claims again in FAQ answers, the FAQ schema, thank-you pages, meta descriptions and `llms.txt`. Search the BUILT site for all of them, not the form component.
14. **Sweep the copy that describes the fields.** The privacy page's collected-data list and its how-you-hear-back section, any how-it-works step, the form's own lead-in line, any "put it in your message" instruction, and the contact page's meta description all have to match the six fields. Live sites have shipped a privacy policy pointing at a free-text box that no longer existed, and the 2026-09-14 sweep found four separate places on one site still describing a four-field form, including a meta description reading "Four fields, no email". **Grep for the old field count and for "no email" before opening the pull request**, because the form component is the one place this change is obvious and every other place is silent.

**The gate that makes all of it real**

15. **A form that renders is not a form that delivers.** Every site posts to the portfolio lead endpoint, `https://compass-leads.pages.dev/submit`, which writes the lead to our own database and emails the operator in about two seconds. There is no per-site access key to provision (Web3Forms was retired portfolio-wide on 2026-08-11), so what has to be true instead is that the form's `action` is the endpoint, the Turnstile site key is real, the deployment actually shipped, and a test submission has landed in the inbox before launch. Ten portfolio sites once shipped with a placeholder key and rendered live-looking forms that posted nowhere, invisible from the outside. If the build gates the form behind a readiness constant, that constant must be confirmed to have at least one importer: a gate nothing consumes reads as protection and provides none.

**Rejected, do not build**

| Rejected | Reason |
| --- | --- |
| Chat widgets and callback widgets | Only manned chat converts. An unattended widget on a site nobody staffs creates response-time failures |
| Multi-step or quote-builder forms | Still rejected, but the reason narrowed on 2026-09-14. The evidence says multi-step only outperforms at six or more fields, and the ask is now exactly six, so it sits on the line rather than clearly the wrong side of it. Build single-step until measured form volume on the six-field ask says otherwise; do not split a six-field form on theory |
| Trust badges, association logos, review widgets | Fabrication is forbidden, and review stars have been unavailable to self-serving markup since 2019 |
| Countdown timers and urgency theater | Fake urgency is a named low-quality signal |

---

## SECTION 3: SERVICE PAGE FORMULA

Word count: 1,200 to 1,800 words per service page.

H1 formula: `{Specific Service} in {City}, {State}`. Example: "Pier and Beam Foundation Repair in Tulsa, OK."

Meta title: `{Service Name} in {City}, {State} | {Brand}`. Cap at 60 characters.

Meta description: One sentence on the service, one trust signal, CTA, phone. Cap at 155 characters.

Section order:

1. **Hero.** Breadcrumb (`Home > Services > {Service Name}`), H1, 1 to 2 sentence subheadline with pain signal and free inspection CTA, two CTAs (form button + phone).
2. **What is this service (200 to 300 words).** Plain language explanation. Reference the local climate/soil/condition context.
3. **Why {City} homes need this service (250 to 350 words, UNIQUE PER SERVICE).** Reference 2 to 3 specific neighborhoods, housing eras, or local conditions where this issue is common.
4. **Methods/types we handle (4 to 6 sub-items, 50 to 100 words each).** Grid format. Each sub-item explains a method, material, or variant of the service.
5. **Our process (5-step numbered list, service-specific, realistic timeframes).**
6. **Cost expectations (3 to 4 tiers within the service's price range).** Honest framing: "Final cost depends on {variables}. A free inspection gives you a real number."
7. **Service area (8 to 12 cities served, links to top 4 city pages).**
8. **FAQ (5 to 7 service-specific questions with FAQPage schema, 40 to 80 words per answer).**
9. **Final CTA + form.**

Internal links out: homepage, 3+ other service pages, 2 to 3 city pages.

Schema: Service + FAQPage + BreadcrumbList.

---

## SECTION 4: CITY PAGE FORMULA

Word count: 900 to 1,400 words. At least 500 words genuinely unique per page. 30 to 40% unique content threshold to survive Sterling Sky's doorway audits.

URL pattern: `/{city-slug}-{state-abbr}` (e.g., `/broken-arrow-ok`).

H1 formula: `{Service Type} in {City}, {State}`.

Section order:

1. **Hero.** Breadcrumb (`Home > Service Areas > {City}`), H1, subheadline with city name + local condition + free inspection CTA, two CTAs.
2. **Why {City} homes have {Problem} (200 to 300 words, UNIQUE PER CITY).** Three required hyperlocal pegs:
   - **Demographics**: population, area in square miles, median household income. Cite source ("according to the 2020 Census").
   - **Named neighborhoods and landmarks**: 3 to 5 specific neighborhoods or local landmarks. Real names only.
   - **Climate/environmental angle**: rainfall, freeze-thaw cycles, soil composition, seismic activity. Cite source (NWS, USGS, etc.).
3. **{Service} services we provide in {City} (6-service grid, 50 to 100 words per card).** Each card explains how that service applies to this specific city.
4. **Common {Problem} issues in {City} (150 to 250 words, UNIQUE PER CITY).** 5 to 7 issues specific to this city's housing stock, soil, or climate.
5. **Our process for {City} homeowners (4-step process, boilerplate OK).**
6. **Nearby areas we serve (4 to 5 links to adjacent city pages).**
7. **FAQ (3 to 4 questions, UNIQUE PER CITY).**
8. **Final CTA + form.**

Schema: LocalBusiness or ProfessionalService with `areaServed = {City}` + FAQPage + BreadcrumbList.

### Verifiable local facts to weave in

Never invent. Pull from real sources:

- **Census 2020 data**: population, area, demographics, median income, owner-occupied rate.
- **National Weather Service** for the regional office: rainfall, temperature, climate normals.
- **USGS** for soil composition, seismic activity, geological formations.
- **Wikipedia** for incorporated date, named neighborhoods, landmarks, founding history.
- **City government website** for landmarks, parks, major employers.
- **Local Chamber of Commerce** for top employer lists.
- **State building code** references for code-related claims.

Cite inline casually: "according to the 2020 Census," "NWS Tulsa office reports an annual average of 42 inches of rainfall," "per the Oklahoma Geological Survey."

---

## SECTION 5: NEIGHBORHOOD PAGES (OPTIONAL)

For metros where neighborhoods have distinct identities, build 3 to 8 neighborhood pages. Examples for Tulsa: Maple Ridge, Brookside, Florence Park, Lortondale, Riverside.

URL pattern: `/neighborhoods/{neighborhood-slug}`.

H1 formula: `{Service Type} in {Neighborhood} {City}`. Example: "Foundation Repair in Maple Ridge Tulsa."

Word count: 600 to 900 words.

Required content:

- Era of housing stock in that neighborhood (1920s mansions, 1950s bungalows, 1980s ranch homes, etc.).
- 2 to 3 specific subdivisions or street names.
- Why this neighborhood's housing stock has this problem (soil type, age, foundation type).
- 3-service grid of services relevant to that housing stock.
- Internal links to the parent city page, 2 to 3 service pages, 2 adjacent neighborhoods.

---

## SECTION 6: SCHEMA MARKUP

JSON-LD only. Inject via the site's base layout (Astro `<slot>` head, WordPress functions.php, etc.).

### Required on every page

- **BreadcrumbList** showing the page's path back to the homepage.

### Homepage

- **LocalBusiness** with subtype matching the niche: HomeAndConstructionBusiness, RoofingContractor, FlooringContractor, GeneralContractor, FinancialService, etc.
- **Organization** with `sameAs` array linking to all five social profiles (Facebook, Instagram, X, Pinterest, YouTube).
- **WebSite** with SearchAction.

### Service pages

- **Service** with `serviceType`, `areaServed`, `provider` referencing the LLC.
- **FAQPage** matching the visible FAQ section.
- **BreadcrumbList**.

### City pages

- **LocalBusiness** or **ProfessionalService** with `areaServed` set to the city.
- **FAQPage** matching the visible FAQ.
- **BreadcrumbList**.

### Blog posts

- **Article** with `author` (use brand-as-author or named writer with honest bio).
- **BreadcrumbList**.

### Never use

- **AggregateRating** without real verifiable third-party reviews. Fake review schema is a Google policy violation actively penalized.
- **Review** schema on self-hosted testimonials. Use only for third-party verified reviews.
- **LocalBusiness** schema in a city the operator does not have a real physical presence in. Use **Service** with `areaServed` instead.

### Schema validation

Run every template through Google's Rich Results Test before publishing. Fix all errors and warnings.

---

## SECTION 7: TRUST SIGNAL STACK

### Header strip (every page)

- Phone with click-to-call link.
- On a rented site only: the tenant's real license number, and "Insured & Bonded" if that is true of the tenant. A site that sells its leads prints neither, and no "Licensed and Insured" placeholder, because we do not know who will call.

### Body trust signals

- Specific verifiable claims only. "48 foundations stabilized since 2024" beats "1,000+ happy customers."
- Manufacturer certifications named specifically when real: GAF, Owens Corning, CertainTeed, Atlas, ECP, Earth Contact Products.
- Industry standards cited specifically: ASTM C94, ACI 318, ICC-ES reports, IRC 2018, state-specific building codes.
- Years in business: only real numbers tied to Compass Camper LLC or the tenant.

### Footer

- Real LLC ownership disclosure: "© 2026 Compass Camper LLC. All Rights Reserved."
- Compliance disclaimer: the template for the kind of site it is, in COMPLIANCE_STANDARDS.md, "Footer disclaimer (every page)".
- Phone with click-to-call. Name, phone, and URL only: no street address on any site, ever (operator ruling 2026-07-22). No embedded map, see Section 8.
- Contact email, always compassleadgroup@gmail.com, never a per-domain brand address. Full rule in Section 11.
- No business hours. Published hours imply staffed premises this entity does not have.
- 5-social-icon row.

### Trust language

**Allowed:**
- Licensed local contractors
- Licensed and insured contractors
- A licensed contractor in your area
- The contractor you're matched with
- Independent licensed professionals
- We connect homeowners with...
- Free, no-obligation inspection from a licensed contractor

On a site that sells its leads, the lines that say licensed, insured or matched are only for statements about the trade or the law, never about who will call or do the job (COMPLIANCE_STANDARDS.md, "Allowed language").

**Forbidden:**
- Vetted / pre-screened / hand-selected (creates legal exposure without documented vetting process)
- Top-rated / best contractors (unless backed by real documented ranking)
- Trusted partners (creates implicit warranty obligations)
- First-person work claims: "we diagnose," "we repair," "we install," "we fix"
- Fake testimonials with invented names
- Stock photos labeled as "our team" or "our crew"
- "Since [year]" claims that don't reflect Compass Camper LLC's actual formation date

---

## SECTION 8: TECHNICAL SEO

### Core Web Vitals targets

- LCP under 2.5 seconds on mobile.
- INP under 200 milliseconds.
- CLS under 0.1.
- Total page weight under 1.5 MB.

### Image pipeline

- All images WebP or AVIF format, never PNG or JPG except for logos and graphics with transparency.
- Filename pattern: `{descriptive-keyword}-{width}w.webp`. Example: `tulsa-foundation-repair-1920w.webp`.
- Hero images max 1920px width.
- Lazy-load every image below the fold.
- Descriptive alt text mentioning relevant keywords.

### Page speed

- Inline critical CSS for above-the-fold content.
- Defer non-critical JavaScript.
- Use Cloudflare or similar CDN.
- Minify HTML, CSS, JS.

### Indexing

- Auto-generated `/sitemap-index.xml` referencing all sub-sitemaps.
- `/robots.txt` allowing all crawlers, referencing the sitemap, blocking `/admin`, `/preview`, `/drafts`.
- Self-canonical tag on every page.
- No `noindex` anywhere except `/thank-you`.

### Service-area map (NOT a Google Maps embed)

- **No site ships a Google Maps embed** (decision 2026-07-26). It is not a ranking factor, there is no map pack to feed under the organic-only doctrine, and a place embed renders exactly one thing: a pin at an address. No address is displayed on any site, so the pin would have to be invented, which is the fake-premises tripwire and the "pretending to be a real business" signal the June 2026 spam update penalizes. It also costs a client-side API key per site and several hundred KB of render-blocking third-party JavaScript against the Core Web Vitals budget above.
- **Approved substitute** when a build wants the local-reassurance visual: a static, self-hosted service-area map (SVG or WebP) of the counties served. No pin, no office icon, no hours. Alt text says service area, never location. Pair it with `areaServed` on the whitelisted Organization or ProfessionalService schema. Hand-drawn beats stock here.

### Analytics

- GA4 from day one.
- Google Search Console verified.
- Bing Webmaster Tools verified.
- Call tracking is Twilio, the plan of record, provisioned at traction rather than at launch. Do not budget for CallRail or CallSling: this portfolio runs no paid tools except DataForSEO, which is a standing portfolio-level exception, not a per-site line item.

---

## SECTION 9: CONTENT PATTERNS

### Cost-range tables are the highest-ROI block

Every service page should have a cost-range table. Format:

| Method | Per-Unit Cost | Typical Total |
|---|---|---|
| Method A | $X to $Y | $X,XXX to $Y,YYY |
| Method B | $X to $Y | $X,XXX to $Y,YYY |

Annotate with the year and metro: "{Year} {City} market ranges, updated annually." Re-source numbers from primary publishers, not other rank-and-rent sites.

### FAQ blocks

Every service page and city page has an FAQ block. Topics:

- Cost (with real ranges)
- Timeline (in days or weeks)
- Warranty (transferability matters)
- Materials or methods
- Process and what to expect
- Climate or local condition
- Licensing and insurance
- Financing options

Match the FAQ block to FAQPage schema exactly. Schema with questions not on the page is a structured-data abuse violation.

### Named-project galleries

For each tenant who has real documented past projects, build a gallery section:

- Project name (no addresses)
- Project value (real, not invented)
- Date completed (real)
- Photo (with client consent)
- 2-sentence project description

Beats every "20+ years of experience" claim. Real specifics outperform vague claims.

### Cost tables vs blog posts

Skip the blog for the first 6 months on a new site. Build topical authority into service and city pages instead. After 6 months, add 1 to 2 blog posts per month on long-tail informational queries that don't fit a service or city page.

---

## SECTION 10: BRAND ENTITY ESTABLISHMENT

### Social profiles (create all five in week 1)

- Facebook business page
- Instagram business
- X / Twitter
- Pinterest
- YouTube

Each profile gets:
- Brand name in handle
- Site URL in bio
- NAP in About
- 8 to 12 service photos uploaded

These accounts satisfy the Organization schema `sameAs` array. They do not need ongoing posting. Their function is brand entity reinforcement.

### Citations (manual, top 25 only)

- Google Business Profile (real address only)
- Yelp
- BBB (Accredited if budget allows)
- Angi
- Houzz
- Thumbtack
- Porch
- HomeAdvisor / Angi Pro
- Manta
- Hotfrog
- Foursquare
- Apple Maps Business
- Bing Places
- Nextdoor business profile
- Niche-specific directories (e.g., Foundation Repair Network for foundation)
- Real estate adjacent (Zillow / Trulia pro for relevant verticals)

Skip mass directory submissions. Skip "500 citations for $99" services. ROI flattens after 25 citations.

### Link building

- Local sponsorships: chambers, charities, school boosters, Little League. $0 to $250 sponsorships earn do-follow .org links worth more than dozens of generic guest posts.
- Featured.com pitches (free, HARO replacement).
- Genuine local guest posts on real-traffic blogs.
- One linkable asset per site: cost calculator, risk map, or annual price index.
- Skip PBNs, marketplace niche edits, scholarship links, mass forum spam. All algorithmically neutralized in 2026.

---

## SECTION 11: LEGAL AND COMPLIANCE

### Footer disclaimer (every page)

The two templates, one for a site that sells its leads (the default) and one for a rented site, are in COMPLIANCE_STANDARDS.md, "Footer disclaimer (every page)". Copy the one that fits, word for word. This section used to carry its own version, which promised licensed contractors on every site; it was removed on 2026-12-29 so the two files cannot disagree.

### Contact email (locked; one address, portfolio-wide)

**Every site publishes compassleadgroup@gmail.com and no other address.** It is the operating entity's real monitored inbox, and it is what COMPLIANCE_STANDARDS.md means by a real monitored email address for privacy requests, which is not optional. That file carries the requirement; this section only says which address satisfies it.

1. **Never invent a mailbox from the domain.** No `info@`, `quotes@`, `hello@`, `contact@`, `privacy@`, `legal@` or `INBOX@` at the site's own domain. Nobody creates those mailboxes, so the address is dead the day it ships and a homeowner or a regulator writing to it reaches nothing. This is the most repeated defect in the portfolio's history: 10 live sites published a dead mailbox, several for months, until the 2026-08-11 sweep.
2. **Never use compasscamperconcepts@gmail.com.** That is the operator's session account, not the business address, and it must not appear on a published page, in a signature, or in a template (operator correction 2026-07-30). Five sites carried it for 12 days after that ruling.
3. **One config value, imported by every page that shows it.** Put the address in the site config beside the phone. The legal pages, contact page, footer and schema all import it. Never type it into a page.
4. **Name the config key `email`.** Not `emailPlaceholder`, and nothing else that reads as a stand-in. One site held its real published address under `emailPlaceholder`, which invites the next build to read it as a dummy and swap a brand address back in.
5. **A site with no email is not a clean site, it is a non-compliant one.** Sending privacy requests to a contact form and a phone number does not satisfy the rule. Two sites shipped that way.
6. **Never add a "create a domain email forwarder" task to a launch checklist or brief.** There is no per-domain mailbox to set up. Eight repos carried that task and it is what kept regenerating the invented addresses.

### Privacy and Terms

- `/privacy` page with standard privacy policy. Identify Compass Camper LLC as operator. Governing law: Oregon.
- `/terms` page with standard terms of service. Identify Compass Camper LLC as operator.
- Both pages, plus `/about` and `/contact` where they exist, print the contact email above for privacy and data requests.

- On a site that sells its leads, both pages also carry the exact paragraphs in COMPLIANCE_STANDARDS.md, and neither page may say that information is not sold.

### TCPA consent block

Every form carries a consent checkbox, required and not pre-checked, with the exact wording saved in a hidden `consent_text` field. The templates live in COMPLIANCE_STANDARDS.md, "Form privacy/consent block", and nowhere else. (An older template printed here until 2026-12-29 named Compass Camper LLC "and its partner contractors". It matched neither the standard nor any live site, so it is gone.)

### Forbidden

- No fake Google Business Profiles in cities the operator does not have a real physical presence in. This triggered Google v. Hu / Rafadigital / GMBEye in 2023, federal Lanham Act exposure.
- No fake testimonials with invented customer names.
- No AI-generated headshots passed off as real team members.
- No fabricated "Since [year]" company tenure claims.
- No fabricated certifications, awards, or BBB ratings.
- No reused contractor license numbers across non-overlapping license classes.
- No "Monday to Sunday 24 hours" claims unless literally true.

---

## SECTION 12: CONTENT GENERATION RULES

### When writing service pages

- Reference the local climate/soil/condition in the first 100 words.
- Name at least one specific neighborhood or local landmark.
- Use one real source citation (Census, NWS, USGS, building code).
- Include a cost-range table.
- Include an FAQ block matching FAQPage schema.
- Internal link to homepage, 3+ other services, 2 to 3 cities.

### When writing city pages

- First 100 words mentions the city name 2 to 3 times naturally.
- Include real population, area, and median income with Census 2020 citation.
- Name 3 to 5 specific neighborhoods or landmarks.
- Reference a climate fact with NWS citation.
- 30 to 40% genuinely unique content vs boilerplate.
- FAQ block with 3 to 4 city-specific questions.

### When writing blog posts

- Target one specific long-tail informational query per post.
- 1,200 to 2,500 words.
- Include at least 2 real source citations.
- Link to 2 to 3 relevant service or city pages.
- Use brand-as-author or honest named-writer bio. Never fabricate a persona.

### AI content rules

- Raw unedited AI content does not rank as of March 2024 (scaled content abuse policy).
- AI-drafted + human-edited works. The human editing layer must add: first-party data, real photos, named author, locally verifiable detail.
- Sterling Sky's reword prompt for city pages: "Reword all this content and replace all instances of 'City 1' with '{Target City}.' Make sure it's written in the same language style, tone, and reading level."
- Per-page human time after AI draft: 20 to 40 minutes adding intro/conclusion rewrite, 1 to 2 paragraphs local context, 1 to 3 real photos, GBP embed, one project-specific case.

---

## SECTION 13: CORE WEB VITALS AND PERFORMANCE BUDGET

| Metric | Target | Maximum |
|---|---|---|
| LCP (mobile) | Under 2.0s | Under 2.5s |
| INP | Under 150ms | Under 200ms |
| CLS | Under 0.05 | Under 0.1 |
| Total page weight | Under 1.0 MB | Under 1.5 MB |
| Time to Interactive | Under 3.0s | Under 4.0s |
| Hero image weight | Under 150 KB | Under 250 KB |
| Total JS payload | Under 200 KB | Under 350 KB |
| Total CSS payload | Under 50 KB | Under 100 KB |

### How to hit these

- Static-generated site (Astro, Hugo) or WordPress with a lean theme (Astra, GeneratePress, Kadence).
- Cloudflare CDN.
- WebP/AVIF images, lazy-loaded.
- Inline critical CSS, defer the rest.
- No heavy page builders (Elementor, Divi, WPBakery add 200+ KB of bloat).
- No render-blocking third-party scripts above the fold.

---

## SECTION 14: LAUNCH CHECKLIST

Before pushing a site live, verify every item:

### Architecture
- [ ] 25 to 45 URLs published
- [ ] Sitemap.xml auto-generated and reachable
- [ ] Robots.txt allows crawlers, references sitemap
- [ ] Footer mega-nav links to every Service and Location
- [ ] Footer carries no street address, no business hours, and no map embed
- [ ] Every SECTION 2A lead-capture item verified on the BUILT HTML and on a 375px render, including the sticky bar printing digits and a test submission that landed in the inbox

### Content
- [ ] Homepage has all 12 sections
- [ ] Every service page has cost table + FAQ + internal links
- [ ] Every city page has Census + landmark + climate weave
- [ ] No fake testimonials anywhere
- [ ] No invented certifications or licenses

### Schema
- [ ] Service schema on every relevant page. LocalBusiness is BANNED, see SCHEMA_WHITELIST.md
- [ ] FAQPage schema matches visible FAQ on every page
- [ ] BreadcrumbList schema on every interior page
- [ ] Organization schema with `sameAs` to 5 socials on homepage
- [ ] Every template validated through Google Rich Results Test

### Technical
- [ ] LCP under 2.5s on mobile (test via PageSpeed Insights)
- [ ] CLS under 0.1
- [ ] All images WebP/AVIF
- [ ] Self-canonical tag on every page
- [ ] No noindex except /thank-you

### Trust
- [ ] Footer disclaimer present (Section 11)
- [ ] Privacy and Terms pages live
- [ ] Contact email is compassleadgroup@gmail.com everywhere it appears, checked on the BUILT HTML with a grep for `@` across `dist`. Any address at the site's own domain is a fail (Section 11)
- [ ] No `sms:` link and no texting invitation anywhere, checked on the BUILT HTML: `grep -r "sms:" dist` returns nothing (SECTION 2A item 8a)
- [ ] TCPA consent on every form: required checkbox, not pre-checked, exact wording saved in `consent_text`
- [ ] Nothing on the built site contradicts the consent (SECTION 2A item 13b)
- [ ] Real LLC copyright in footer
- [ ] No reused license numbers from other sites

### Analytics
- [ ] GA4 installed and firing
- [ ] Search Console verified
- [ ] Bing Webmaster Tools verified
- [ ] CallRail or CallSling on tracked phone

### Brand
- [ ] 5 social profiles created with NAP and link
- [ ] Top 10 citations submitted manually
- [ ] GBP claimed at real address (or omitted entirely if no real presence)

---

## SECTION 15: VERTICAL-SPECIFIC NOTES

### Home services (foundation, roofing, HVAC, plumbing, flooring, etc.)

- LocalBusiness schema subtype: HomeAndConstructionBusiness, plus specific (RoofingContractor, HVACBusiness, Plumber).
- Cost tables are mandatory (high-intent transactional queries).
- Climate angle is mandatory (soil type, freeze-thaw, rainfall, seismic).
- Average tickets $3,000+ support $750 to $3,000 per month rent.

### Financial services (business loans, mortgages, etc.)

- LocalBusiness schema subtype: FinancialService.
- YMYL content rules apply: stronger E-E-A-T signals required.
- NMLS number or state financial license must be displayed for finance verticals if the tenant is licensed.
- No fabricated APR or rate claims.
- Cost/product tables (loan type, amount range, term length, typical rate) are featured-snippet bait.
- Industry data citations (SBA Office of Advocacy state profiles, BLS) refreshed annually.

### High-ticket niches (foundation, water damage, restoration)

- Insurance angle is a content goldmine ("Does homeowners insurance cover {problem}?").
- Emergency 24/7 framing only if the tenant truly offers it.
- Lead values $100 to $500+ per qualified call support $1,500 to $5,000 per month rent.

### Low-ticket niches (handyman, junk removal)

- Skip these verticals. Rent ceiling under $800/month makes them not worth the build time.

---

## SECTION 16: TENANT-MODE OVERLAY

Once a tenant contractor is signed, layer in these changes (do NOT do these in pre-tenant mode):

- First, move the site from selling its leads to rented, in one commit: consent, saved wording, routing line, footer, /privacy, /terms, /about and how-we-make-money (TENANT_ACTIVATION.md, "Take the lead buyer off the site").
- Swap branded phone number to tenant-routed CallRail tracking number.
- Display tenant's real contractor license number with the disclosure: "Work performed by {Tenant Business Name}, License #{number}, fully insured and bonded."
- Add tenant's real GBP review embed (if tenant has 10+ reviews on their GBP).
- Replace generic stock photos with tenant's real project photos (with consent).
- Add tenant's real "About the contractor" section linking to their GBP.

Footer disclaimer: copy the rented-site template in COMPLIANCE_STANDARDS.md, "Footer disclaimer (every page)", word for word. You may add one sentence after it: "Requests from this site go to {Tenant Business Name}, License #{number}."

---

## SECTION 17: COMMON FAILURE MODES TO AVOID

These are the patterns that get rank-and-rent sites penalized or that erode conversion. Audit against this list before publishing any change.

1. **Identical city pages with only the city name swapped.** Sterling Sky has documented manual penalties for this even with reworded content. Every city page needs unique demographics, neighborhoods, and climate context.
2. **AI-generated content with no human edit layer.** Captured by Google's March 2024 scaled content abuse policy regardless of detection method.
3. **Hallucinated neighborhoods, landmarks, or demographics.** AI will invent these. Verify every local fact against a primary source (Census, Wikipedia, city government, NWS).
4. **FAQ schema with answers not visible on the page.** Spammy structured data filter, sharper enforcement post-Feb 2026 core update.
5. **AggregateRating without verified third-party reviews.** Active Google policy violation.
6. **Mass directory submissions (500 citations for $99).** Algorithmically neutralized. Wastes budget without warning.
7. **Exact-match anchor text spam.** Now a negative signal. Keep anchor mix at 60 to 75% branded, 10 to 15% naked URL, 10 to 25% keyword.
8. **PBN links to money sites.** Works 3 months then catastrophic. Tier-2 only if at all.
9. **Mass "near me" doorway pages.** Sterling Sky 8,186-business study (2025): hiding GBP address is negatively correlated with rankings.
10. **Reused trust signals across sites.** One license number across multiple non-overlapping CSLB classes is detectable and damaging at scale.
11. **"24/7" claims that aren't true.** Easy to disprove and erodes trust on inspection.
12. **Stock photo testimonials with invented names.** Reverse image search exposes this immediately.
14. **Inviting a text to a number that cannot receive one.** "Call or text" and an `sms:` link read as a convenience and are a dead end: the message goes nowhere and the lead is lost with no error anyone sees. Say call. SECTION 2A item 8a.
13. **An invented contact email at the site's own domain.** `info@`, `quotes@` and `hello@` look right and reach nothing, because the mailbox is never created. It publishes a dead contact channel on the privacy page, in the schema, and everywhere a homeowner or a regulator would look. Ten sites did this. The address is always compassleadgroup@gmail.com, Section 11.

---

## SECTION 18: ITERATION RULES

After launch, evaluate the site monthly:

### Month 1 to 3 (sandbox)

- Expect page 5 to 10 rankings for primary commercial keywords.
- Longtail starts appearing in months 2 to 3.
- Do not add new pages aggressively. Focus on indexing the launched pages, citations, and 2 to 4 quality backlinks per month.

### Month 3 to 6 (climb)

- Primary city+service to page 1 to 2 in lower-competition metros (75K to 250K population).
- Add 2 to 4 service-city pages per week, hit 30 to 40 page inventory.
- Link velocity 1 to 3 per month from local sponsorships, Featured.com pitches, real guest posts.

### Month 6 to 12 (maturity)

- Pause new pages. Refresh existing pages with new photos, updated cost ranges, fresh FAQs.
- 1 to 2 quality backlinks per month.
- Begin renter conversations at 5+ qualified calls per month or 1,000+ monthly organic visits.

### Diagnostic benchmarks

- **<70% pages indexed after month 3:** Pages too thin or similar. Rewrite worst 20%.
- **30%+ traffic drop in 2 weeks of core update:** Audit for scaled-content patterns, consolidate or 410 weakest pages.
- **Stuck at #11 to 25 after 90 days:** Off-page authority gap. Pursue editorial links from local publishers.
- **Page 1 ranking but under 5 calls per week:** Conversion architecture problem. Audit form (reduce fields), shorten hero, A/B test phone-CTA placement.
- **20+ citations + 5+ community links, no map pack at month 6:** GBP, proximity, or reviews issue, not links. Stop adding links, audit GBP.
- **100+ journalist pitches, zero placements:** Pitch problem. Re-read Reporter Outreach + Content Factory frameworks. Pitches are likely generic, slow, or wrong queries.

---

## SECTION 19: EXAMPLE OUTPUT STRUCTURE FOR AN EDITING TASK

When the operator asks the AI to edit a website using this playbook, follow this order:

1. **Audit current state.** Run through Section 14 (Launch Checklist) on the existing site. Identify gaps.
2. **Prioritize fixes by impact:** schema and trust signals first (quick wins), then content depth (service and city pages), then technical (Core Web Vitals), then link building (slow burn).
3. **Make changes batch by batch.** Don't change 50 things at once. Ship in batches of 5 to 10 changes with deployment in between.
4. **Validate after each batch.** Rich Results Test, PageSpeed Insights, manual visual QA on mobile and desktop.
5. **Report what was changed.** List each change, what file or section was affected, and the rationale tied to a section of this playbook.

---

## SECTION 20: QUICK REFERENCE TABLES

### Service page word counts by competition

| Competition level | Service page words | City page words |
|---|---|---|
| Low (75K to 250K pop) | 1,000 to 1,400 | 800 to 1,000 |
| Medium (250K to 1M pop) | 1,400 to 1,800 | 1,000 to 1,400 |
| High (1M+ pop or PI law) | 1,800 to 2,500 | 1,400 to 2,000 |

### Page count thresholds

| Page count | Risk level |
|---|---|
| Under 50 | Safe for new domains |
| 50 to 200 | Risky, quality-dependent |
| 200+ | Expect index suppression unless each page has genuinely unique data |

### Link velocity (referring domains added per month)

| Site age | Safe velocity | Max velocity |
|---|---|---|
| Months 1 to 2 | 1 to 3 | 5 |
| Months 3 to 6 | 3 to 5 | 8 |
| Months 6 to 12 | 4 to 8 | 12 |
| 12+ months | 5 to 14.5% of total RDs per month | 15% |

### Rent ranges by tier (2026 market)

| Tier | Population | Niche | Typical rent |
|---|---|---|---|
| Tier 3 | Under 250K | Low ticket | $250 to $600/mo |
| Tier 2 | 250K to 1M | Mid ticket | $500 to $1,500/mo |
| Tier 2 | 250K to 1M | High ticket | $1,000 to $3,000/mo |
| Tier 1 | 1M+ | High ticket | $2,000 to $5,000/mo |
| Specialty | Major metro | Restoration/medical/legal | $3,000 to $10,000/mo |

---

## END OF PLAYBOOK

Apply every section as binding rules. If the operator asks for an exception, ask why and document it. If a rule conflicts with new Google guidance after this playbook's date, defer to the newer guidance and note the deviation.

**Last updated:** July 2026 (Section 0 visual design distinctiveness added)
**Operating entity:** Compass Camper LLC (Oregon)
**Compliance basis:** Google QRG Sept 11, 2025; Google March 2024 core update + spam policies; Google Site Reputation Abuse policy (Nov 19, 2024 expansion); Whitespark 2026 Local Ranking Factors; Sterling Sky doorway penalty case studies.
