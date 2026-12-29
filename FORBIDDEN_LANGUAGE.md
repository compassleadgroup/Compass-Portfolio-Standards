# FORBIDDEN_LANGUAGE.md

Version 1.0. Effective July 2, 2026.

Quick reference banned language checklist, extracted from COMPLIANCE_STANDARDS.md so every command and audit checks one place. Banned everywhere: page copy, headings, alt text, metadata, schema descriptions, image captions, and code comments.

## Vetting and endorsement claims (banned)

- [ ] vetted
- [ ] our network
- [ ] pre-screened
- [ ] pre-qualified
- [ ] hand-selected
- [ ] carefully selected
- [ ] top-rated
- [ ] best contractors in [city] (and any "best [trade] in [city]" variant)
- [ ] trusted partners

## First-person work claims (banned)

The brand never performs the work, so the brand never says it does:

- [ ] we diagnose
- [ ] we repair
- [ ] we install
- [ ] we level
- [ ] we fix
- [ ] any equivalent first-person trade claim (we replace, we inspect, we remediate, we build, our crews, our technicians)

Correct framing: "a contractor who works your county diagnoses..." or "local contractors handle...". Write "licensed" only where the law requires the license for that work, as a fact about the law and never as a promise about who will call. On a rented site it may also describe the contractor renting it, if that contractor holds the license.

Note, 2026-08-22: this line used to model "the contractor we connect you with", and that phrasing is retired. It is compliant but it narrates the handoff, which costs conversion on hire-intent queries. Name who does the work; do not describe how the lead reaches them. See VOICE.md, "Sell the outcome, not the mechanism". The ban on first-person trade claims above is unchanged and is not what that section relaxes.

## Fabricated trust signals (banned)

- [ ] fake testimonials or named reviews
- [ ] tenure claims of any kind
- [ ] "since [year]"
- [ ] "decades of experience"
- [ ] stock photos labeled as our team or our crew
- [ ] fabricated certifications, awards, or BBB ratings
- [ ] jobs-completed or customers-served counters

## Promises about a homeowner's request (banned on a site that sells its leads)

Added 2026-12-29. True on a rented site, false on one that sells its leads. Which is which: COMPLIANCE_STANDARDS.md, "Two kinds of site".

- [ ] we do not sell your information (or details, request, name, number), to anyone or to "data brokers"
- [ ] not a national lead list, not a call list, not a lead broker
- [ ] one request, one contractor; one contractor, not five; you will not be called by several companies
- [ ] your request goes straight to, or directly to, a contractor
- [ ] we check, confirm, choose or set requirements for the contractor who calls
- [ ] contractor license numbers are available on request
- [ ] the contractors we connect people with, or whoever calls or does the job, are licensed, certified or insured (a fact about the law, or advice on what to check, is fine)

Correct framing: "A local [NICHE] business will reach out about your project."

## Formatting (banned)

- [ ] em dash character (U+2014), anywhere, including alt text and code comments

## How to use this list

- Building: write copy that never needs these phrases. On a rented site, credit a license or certification to the contractor who holds it. On a site that sells its leads, mention one only as a fact about the law or as hiring advice.
- Auditing: grep for each term case-insensitively across the whole repo, including .astro, .ts, .md, and config files. Any hit is a fail with file and line.
