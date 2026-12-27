# Launchpad AI — website package

Static website for Cloudflare Pages, deployed from the root of the GitHub repository.

## Business and positioning
Launchpad AI is an independent digital publisher and affiliate-marketing business. It helps entrepreneurs, freelancers, creators, startups, and small-business owners evaluate AI tools and business software. It is not a marketing agency and does not provide client marketing services.

Canonical website: https://launchpadai.bid  
Brand tagline: **LAUNCH IDEAS. SCALE IMPACT.**

Preserve the approved visual identity and existing brand assets. Do not redesign or rename the brand without explicit direction.

## Website structure
- `index.html` — homepage and primary entry points
- `start-here.html` — beginner route through the site
- `ai-tools.html` — AI tools hub
- `ai-marketing-tools.html` — AI marketing tools guide
- `business-tools.html` — business software category hub
- `guides.html` — guide library and free resource index
- `small-business-software-stack.html` — core business software selection guide
- `how-to-evaluate-ai-tools.html` — AI evaluation checklist
- `website-vs-all-in-one-platform.html` — website builder versus all-in-one platform guide
- `small-business-ai-starter-kit.html` — printable free AI field guide
- `systeme-io.html` — disclosed Systeme.io overview using the owner's affiliate URL
- `about.html`, `disclosure.html`, `editorial-standards.html`, `privacy-policy.html` — trust and policy pages
- `404.html` — not-found page
- `assets/launchpad-icon.png` — approved brand icon
- `styles.css`, `script.js`, `_headers`, `robots.txt`, `sitemap.xml` — shared site files

## Hosting and deployment
- GitHub repository: `travis102324/launchpad-ai2`
- Cloudflare Pages project: `launchpad-ai2`
- Production branch: `main`
- Production domain: `https://launchpadai.bid`
- Build command: `exit 0`; output is served from the repository root.
- Commit and push to `main` to trigger the production deployment.

All public canonicals and sitemap URLs must use `https://launchpadai.bid`, without the old `.dev` domain and without `.html` extensions.

## Affiliate relationships
- Confirmed active affiliate relationship: Systeme.io.
- Preserve the exact tracking URL supplied by the owner: `https://systeme.io/?sa=sa026471376287d0dadd54536361bbb165665bbd02`.
- Existing disclosed placements are on the Systeme.io overview, the Small Business AI Starter Kit, the small-business software stack guide, and the website-builder-versus-all-in-one guide.
- Use `rel="sponsored nofollow noopener"` on affiliate CTAs that open a new tab.
- Disclose affiliate relationships near recommendations and in the site-wide disclosure page.
- Do not describe pending, declined, or unverified programs as active partners.
- Sovrn Commerce is a planned/partially onboarded monetization channel; its account approval and merchant-link availability must be checked before placing Sovrn-generated links.

## Email and lead magnet
The free AI Starter Kit signup funnel is hosted on Systeme.io at:
`https://travis102324.systeme.io/free-ai-starter-kit`

The active funnel is named **Launchpad AI – Free AI Starter Kit**. Its active automation adds the subscriber tag and subscribes the contact to the **Launchpad AI – Welcome & Starter Kit** campaign. The active welcome email is sent from `build@launchpadai.bid` and includes the PDF download link. The sender mailbox exists in Hostinger. Keep the signup consent and unsubscribe language clear. Verify delivery and spam placement periodically; a successful send is not a guarantee of inbox placement.

## Analytics and SEO
- GA4 property: Launchpad AI; measurement ID `G-XE3QVB8MTS`.
- Google Tag Manager container: `GTM-P3B8KMSK`; GTM is the site's tag-loading method.
- OpenSEO project tracks `launchpadai.bid`; Google Search Console and GA4 are connected.
- `robots.txt` points to `https://launchpadai.bid/sitemap.xml`.
- Update the sitemap whenever an indexable public page is added or removed.
- Avoid duplicate pages and keep one canonical URL per topic.
- Track actual referral clicks and conversions where possible; do not treat page views as affiliate revenue.

## Editorial standards
Use practical, concise, evidence-based writing. Identify trade-offs and current pricing/feature uncertainty. Never claim hands-on testing, results, commissions, or testimonials unless verified. Prefer low-cost options and explain when a tool may not be necessary. Keep product recommendations aligned with reader needs rather than commission rates.

## Design system
Approved palette includes deep navy `#0B1020`, slate navy `#1A2238`, electric blue `#2563EB`, cyan `#22D3EE`, violet `#7C3AED`, magenta `#D946EF`, and white. Uses Orbitron headings and Inter body text with the approved rocket/orbit icon. Do not make further branding changes without approval.

## Current content integrity
The guide library is the index for the educational guides and now includes the free AI Starter Kit. The XML sitemap includes the public content and policy pages. Keep the content hubs distinct from their detailed guides; do not create competing duplicates.

## Newsletter status
The signup funnel and welcome automation are active. The older note that signup was “coming soon” is obsolete. Keep the website signup CTA pointed to the active Systeme.io funnel.
