---
name: sla-mega-navigation
version: 1.0
status: proposed
date: 2026-11-27
---
# SuccessLabs Intelligent Mega Navigation
Discover · Explore · Connect · Experience

## Product roadmap
Reusable cross-platform design standard for SCHOOL, HUB, LIME 12, Learning Township and SuperLabs. Architecting Experiences for a Better World.
Reference: Sirion.ai navigation patterns observed in four user-provided screenshots; not a source-code inspection.

## Universal vibe coding master prompt
Act as a senior enterprise UI/UX architect, information architect, design system specialist and frontend engineer. Implement a premium responsive contextual mega menu inspired by Sirion.ai's structural patterns, retaining existing branding. Transform navigation into a discovery experience rather than conventional dropdowns.

### 1. Protect existing applications
Inspect existing architecture, routes, navigation and design tokens. Reuse content and functionality. Do not remove destinations, duplicate pages, rebuild the app, introduce unnecessary dependencies or modify unrelated features. Present proposed structure and affected files; wait for explicit approval before implementation.

### 2. Global navigation
Compact horizontal header with existing logo, primary categories, contextual triggers, search where applicable, existing CTA and login/profile where applicable. Consistent across pages; configurable layouts per category.

### 3. Four layout variants
- A — Capability: wide panel, left overview and optional secondary card, 2–5 categorized capability columns, clickable tiles, icons, short descriptions and overview arrows. For platforms, products, services and labs.
- B — Multidimensional solutions: introductory card, independent industry, domain, persona and technology columns where applicable; Explore All CTA. Each group independently configurable.
- C — Editorial/resources: left overview cards, middle resource categories, right featured content panel with cover, title, description, label, CTA and destination. For reports, case studies, webinars, product tours and knowledge hubs.
- D — Compact dropdown: stacked navigation cards, outline icons, labels, optional descriptions and subtle hover states. For company, account, community and partners.

### 4. Visual language
Rounded outer panel, soft contrast with individual cards, compact tiles, consistent alignment, subtle shadows/borders, clear typography, outline icons, readable text, purposeful gradients, limited whitespace, smooth micro-interactions and pointer connecting active trigger to panel. Avoid long text-only dropdowns. Retain official SLA logo, lime-to-green gradient, compact headers and mission. Do not copy Sirion branding, proprietary assets or marketing content.

### 5. Interaction
Desktop: hover or click, safe pointer transit, hover-intent delay, active category, outside click and Escape dismissal, seamless switching, overlay without layout shift, only one open menu. Mobile/tablet: tap-based drawer or accordion, preserve hierarchy, expandable groups, touch-friendly targets, no horizontal scrolling.

### 6. Component architecture
GlobalNavigation, NavigationTrigger, MegaMenuContainer, NavigationGroup, NavigationTile, NavigationOverviewCard, FeaturedResourceCard, CompactDropdown, MobileNavigationDrawer, NavigationSearch, NavigationCTA. Use shared components and a single configuration source, not repeated hardcoding.

### 7. Configuration
Central JSON/JS/TS or equivalent. Category fields: unique ID, label, icon, layout variant, overview title/description/URL, groups and headings, items and descriptions, destination URLs, featured resources, display order, visibility, external-link indicator and optional access requirements. Add items through configuration, not component redesign. Visibility is not authorization; enforce protected routes through existing access controls.

### 8. Accessibility
WCAG 2.2 AA target; semantic nav, keyboard operation, visible focus, ARIA expanded states and labels, logical focus order, Escape dismissal, accessible contrast, reduced motion. Never hover-only. Return focus to trigger on keyboard dismissal.

### 9. Performance and portability
Lightweight, minimal JS, no unnecessary requests, layout shifts or horizontal overflow. Correct viewport positioning; scrollable panel when height limited. GitHub Pages: static hosting and repository-relative URLs. React: existing components and routing. No new backend unless required. Adapt to existing stack.

### 10. Acceptance criteria
Test mobile, tablet, laptop and large desktop. Verify correct panels, all links, preserved functionality, alignment, consistent cards, hover/click, keyboard, mobile, no clipping or horizontal scrolling, no new console errors or broken routes. Report changed files, evidence and unresolved issues.

### 11. Credit and change governance
GitHub-first. No external AI generation, paid services, additional agents or unrelated changes without approval. Inspect → propose → obtain approval → implement → validate → report. Stop at approved scope. A prompt cannot guarantee zero vendor credits; do not submit to paid generation tools without accepting their charging model.

## Suggested design tokens
| Element | Default |
|---|---|
| Announcement bar | 28–32 px |
| Header | 56–64 px |
| Panel width | max 1280 px |
| Panel radius | 16–20 px |
| Tile radius | 8–10 px |
| Tile height | 44–52 px minimum |
| Gap | 6–8 px |
| Padding | 12–16 px |
| Font | Inter or existing brand font |
| Navigation text | 13–15 px |
| Group headings | 11–12 px |
| Icons | 18–20 px |
| Animation | 150–220 ms |
| Hover intent | 100–150 ms |

## Example information architecture
| Category | Layout | Groups |
|---|---|---|
| Platform | A | 12 Architecture Streams; 7 Enterprise Domains; 11 GICS sectors; LIME 12; Learning Township; Bootcamps; Basecamps; AI Agent Studios |
| Solutions | B | Workforce, Revenue, Finance, Procurement, Supply Chain, BTM, LIT; 11 GICS sectors; SAP, Enterprise AI, Cloud, Data & Analytics |
| SuperLabs | A | Discover, Flow, Design, Run, Build; Move, Connect, Validate, Support, Secure, Govern, Measure, Adopt, Sustain; Scale, Automate, Assure, Transform, Monetize, Lead |
| Resources | C | Articles, Research, Case Studies, Architecture Blueprints, Product Tours, Webinars, Simulations, Playbooks; featured learning experience |
| Academy | D | Mission, Membership, Community, Success Stories, Partners, Contact |

## Platform adapters
GitHub Pages: HTML/CSS/JS/JSON. Lovable: existing React/TypeScript/Tailwind stack. Google AI Studio, Bolt, Replit, Cursor, Claude Code and Next.js/Vercel: existing framework and shared layout. Do not force migration.

## Roadmap
1. Proposed: publish standard and reusable prompt.
2. Pending approval: select pilot and inventory routes.
3. Pending approval: build shared component and configuration schema.
4. Pending: accessibility, responsive and link QA.
5. Pending approval: versioned rollout across platforms via ProductOps 108.
Central design-system repository is a proposal, not an existing dependency.

## Invocation
Apply @sla-mega-navigation to the current application. Inspect existing routes and branding, propose appropriate contextual mega menu variants, and wait for approval before implementing. Preserve all existing functionality and follow GitHub-first AI credit governance.

This is a portable specification, not an installed tool skill or deployed component.


## 12. Global membership and certification CTA — adopted 27 November 2026
Apply across **current and future SuccessLabs public GitHub Pages**, as a reusable cross-site capability (not duplicated hardcoded copy). Preserve all existing menus, routes, site branding and functional CTAs. This is an explicit user-approved rollout within Learning Township, and a reusable standard for other repositories.

### Approved conversion destinations (exact)
- Diamond Certification: https://hub.successlabsacademy.com/web/checkout/6acddf11e7fb7ec634b9b08a
- Gold Certification: https://hub.successlabsacademy.com/web/checkout/6acdde57b1df6a998599d4c1
- Silver Membership: https://hub.successlabsacademy.com/web/checkout/6acddceafab478f3ec7968de

### Visual and journey pattern
- Sirion.ai **inspired structural treatment** only (not copied assets/copyrighted code): compact lime-to-green conversion panel; a short mission-led headline, 3 independently clickable tier cards, subtle elevation/hover and an unambiguous arrow/icon.
- Primary emphasis: Diamond. Secondary options: Gold, Silver. Do not hide tiers behind a modal or silently redirect.
- Preferred default at end of learning experience before closing body; header/mega-navigation can also link to the same component where a shared layout exists. No obstruction, no autoplay, no floating screen takeover.
- 3-column desktop and single-column mobile, keyboard focus, accessible semantics, contrast and reduced-motion support. Keep tight spacing and do not introduce horizontal scroll.
- Set each link's exact approved URL and open safely in a separate tab. No pricing or outcome claims beyond what is verified and approved.

### Architecture and rollout
- Learning Township deployment source: [tools/cta/inject.py](https://github.com/nbnayak88/learning-township/blob/main/tools/cta/inject.py) invoked in [.github/workflows/jekyll-gh-pages.yml](https://github.com/nbnayak88/learning-township/blob/main/.github/workflows/jekyll-gh-pages.yml), AFTER gh-pages and main sources are merged and BEFORE uploading the Pages artifact.
- Injector is idempotent and independently validates HTML markers and approved destinations; it changes the deployed artifact, not individual source files. Updating a future HTML page automatically includes the CTA on subsequent deployments.
- Other GitHub repositories require a corresponding rollout to their own Pages build workflows; the learning-township workflow does not have access to deployments in other repositories. Cross-repository rollout should follow ProductOps 108 change governance.
- Keep checkout URLs centralized in a configuration, env data or build component; use GitHub PR/change records before mass editing existing source files. Avoid external AI-generation services or consuming Lovable credits.
- QA: all eligible HTML pages have one CTA; links are exact, focus is visible, mobile single-column, no navigation regression, site builds; verify GitHub Actions deployment completion and live public page before marking as deployed.
- Invocation: **Apply @sla-global-certification-cta** and reuse the three-tier panel using the current stack. Do not alter unrelated navigation or content.
