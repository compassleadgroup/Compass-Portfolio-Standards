---
description: Run the pre-launch compliance checklist against a site and return pass or fail per item
---

Run the pre-launch compliance checklist against the current site repo and return a pass or fail verdict per item. This command reports; it does not fix or ship anything.

## Guardrails (non-negotiable)

- Do not fix anything automatically unless the operator explicitly asks.
- Do not merge. Do not deploy. No Wrangler. No Cloudflare Direct Upload.
- No em dashes (U+2014) in anything you write, including this report.

## Read first (live, at run time)

From the compass-standards repo (compassleadgroup/Compass-Portfolio-Standards, default branch), via local clone or the available GitHub tools:

1. COMPLIANCE_STANDARDS.md (authoritative)
2. FORBIDDEN_LANGUAGE.md
3. SCHEMA_WHITELIST.md

## Scan the whole site repo for

1. Forbidden language anywhere in copy or alt text. Use the full list in FORBIDDEN_LANGUAGE.md and grep case-insensitively across all source files (.astro, .ts, .md, config).
2. First-person work claims: we diagnose, we repair, we install, we level, we fix, and equivalents.
3. Wrong schema: any LocalBusiness, contractor-specific category, Review, AggregateRating, or Rating. Also check that ProfessionalService and Service descriptions say the business connects homeowners with independent local contractors, and on a site that sells its leads never call them licensed, certified or insured.
4. A page with no footer disclaimer, the wrong footer for the kind of site it is, or a form with no TCPA consent block. There is no header disclosure strip (retired 2026-08-23), so do not fail a page for lacking one. Check that the copy matches the exact templates in the Required Page Elements section of COMPLIANCE_STANDARDS.md.
5. Consent block issues: no checkbox, a pre-checked or optional checkbox, a missing or broken /privacy link, consent hidden in fine print or below the submit button, or a hidden `consent_text` field that is missing or does not match the visible wording word for word.
5a. Contradictions about who gets the request. Decide which kind of site it is (COMPLIANCE_STANDARDS.md, "Two kinds of site"), then search the built site for any line that belongs to the other kind: "do not sell", "lead list", "one contractor", "straight to", "goes to a", "referral fee", "license numbers", "we confirm", "every contractor we work with", and every "licensed", "certified", "registered" or "insured" that describes who will call or do the job rather than the law. Check FAQ answers, FAQ schema, meta descriptions, the thank-you page and llms.txt, not just the form.
6. Fake reviews, named testimonials, invented case studies, fake team members, stock-photo bios, "since [year]" or jobs-completed counters, unverified awards or badges.
7. Em dashes anywhere, including code comments and alt text (search for the U+2014 character).

## Output

A pass or fail table, one row per checklist item above. For each failure, list:

- The file
- The line number
- The exact fix

End with an overall verdict: READY or NOT READY for launch. Do not fix automatically unless the operator asks. Do not deploy.
