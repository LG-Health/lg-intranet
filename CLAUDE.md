# CLAUDE.md

This repo is PUBLIC (LYNK Medical). Anyone can read every file in it. No PHI, no source files, no provider tools, no KORB files. Always write LYNK in capitals; file names keep their current spelling.

Where things go (Don, 10 December 2026). Three tiers, by who should see the page:
- Public, anyone with the link: only the public repos LG-Health/lynk-patient-site and LG-Health/lg-intranet, served by GitHub Pages. Patient education, Patient Hub, Dose Guide, protein calculator, the website provider list, intranet styling and anything a partner needs to embed. Finished pages only, never source files. Every public page carries `<meta name="robots" content="noindex, nofollow">` so search engines leave it out (anyone with the link can still open it).
- Gated, staff, providers and partners: provider tools, clinical protocols and references, policies, the provider library. Google Site and Drive (lynkgroup.com accounts) or published artifacts, later a sign-in web host. Never in a public repo.
- Private, the source: LYNK's private repos. Data and message sources, build scripts, licences and the register, agreements, pharmacy paperwork, pricing.
Never public, though none of it is PHI: dose ladders outside the Dose Guide, prescribing logic, pricing, contracts and pharmacy terms, licence details beyond what a board publishes.
Others building LYNK work through pull requests. `.github/CODEOWNERS` names Don as the reviewer; clinical source files never change without his approval.
