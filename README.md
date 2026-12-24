# Launchpad AI — website package

Static site for Cloudflare Pages. Deploy the contents of this folder to the repository root.

## Content structure
- `index.html` — homepage and primary entry points
- `start-here.html` — beginner route through the site
- `ai-tools.html` — AI tool category hub; links to the dedicated evaluation article
- `business-tools.html` — business software category hub; links to the stack and platform articles
- `guides.html` — canonical index for all long-form guides
- `small-business-software-stack.html` — core business software selection guide
- `how-to-evaluate-ai-tools.html` — AI evaluation checklist
- `website-vs-all-in-one-platform.html` — website builder/platform decision guide
- `systeme-io.html` — disclosed platform overview using the supplied affiliate URL
- `about.html`, `disclosure.html`, `editorial-standards.html` — trust and policy pages
- `assets/launchpad-icon.png` — crop of the supplied official brand icon

## Brand implementation
Uses the supplied Launchpad AI identity without redesign: deep navy `#0B1020`, slate navy `#1A2238`, electric blue `#2563EB`, cyan `#22D3EE`, violet `#7C3AED`, magenta `#D946EF`, white; Orbitron headings and Inter body text; supplied rocket/orbit icon; official tagline “LAUNCH IDEAS. SCALE IMPACT.”

## Canonical deployment
The existing deployment origin is `https://launchpadai.bid`. Canonical URLs, sitemap, and robots.txt use this origin. Cloudflare Pages serves extensionless public URLs, so internal links, canonicals, and sitemap entries omit `.html`.

## Content integrity
The three long-form guides each own a distinct search intent. Category pages introduce a subject and link to the relevant guide rather than reproducing the full article. `guides.html` is the single index of long-form guides. Do not create alternate URLs or duplicate article pages for these topics.

## Deployment
Cloudflare Pages, Framework preset: None, build command `exit 0`, output directory `/` (repository root). Commit and push the files to the connected `main` branch to publish.

## Affiliate note
The Systeme.io overview contains the affiliate URL supplied by the site owner. Keep the disclosure visible and retain `rel="sponsored nofollow"` on the affiliate CTA. Verify product details and pricing with the provider before updates.

## Newsletter
Signup remains marked as coming soon. No form is presented as active until a mailing-list destination is configured.
