# legendz-experiences

A static, factual record of an unpaid Legendz Casino redemption ($3,000), with a community submission form for other players reporting similar experiences.

**Live site:** https://kashkoi.github.io/legendz-experiences/

## What is this?

A consumer-protection page documenting:

1. A first-hand timeline of a $3,000 Legendz redemption that has not been paid within their stated 24-hour window.
2. The corresponding email evidence (in `evidence/`).
3. A submission form so other Legendz players can share their own experiences (reviewed before publication).
4. An escalation guide pointing to AskGamblers, state Attorneys General, the FTC, BBB, payment-provider chargebacks, and small claims court.

## Editorial standards

- The timeline and evidence sections describe my own experience and are supported by linked email PDFs.
- Third-party submissions are user-provided. Submissions are reviewed for plausibility before publication; they are not independently audited.
- Right-of-reply requests from Legendz International / Silver Swan Ltd / Platinum Panther LTD will be published alongside the relevant entry within seven days.

## Adding a verified submission

When a submission arrives by email and you've decided to publish it:

1. Open `index.html`.
2. Find the `<section id="submissions">` block.
3. Replace the empty-state paragraph (or append a new entry) following this structure:

```html
<article class="submission">
  <header>
    <span class="sub-name">Mike R., Florida</span>
    <span class="sub-date">Submitted May 4, 2026</span>
  </header>
  <p><strong>Amount:</strong> $1,500 &middot; <strong>Days unpaid:</strong> 18</p>
  <p>On April 16 I requested a redemption…</p>
</article>
```

4. Commit and push. GitHub Pages redeploys automatically.

## License

Site content (text, layout) © 2026 Andre Templeman. Email PDFs are reproduced as evidence of personal correspondence.
"Legendz" and any associated marks belong to their respective owners and are referenced under fair use.
