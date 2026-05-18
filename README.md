# PromptEdit Sales Page Redesign

A single-file landing page redesign for PromptEdit, built as a design-focused front-end portfolio submission for the ContentCreator.com / PromptEdit hiring task.

The goal is to move the page away from a dated VSL/info-product layout and toward a modern AI tools and creator-assets marketplace experience inspired by Motion Array, Envato Elements, Artlist, Epidemic Sound, and Higgsfield.

## Live Preview

Open `index.html` directly in a browser.

No build step is required.

## What This Redesign Focuses On

- A darker, denser marketplace-style visual system.
- Clearer positioning around PromptEdit as one account for AI tools, credits, templates, and creator assets.
- Real product proof sections instead of generic marketing claims.
- Mobile-first responsive layout.
- Reusable card systems for AI workflows, template previews, pricing, FAQ, testimonials, and trust sections.
- Better sales-page pacing: hero, product proof, AI tool suite, creator asset library, pricing, guarantee, FAQ, and final CTA.

## Tech Stack

- HTML
- Tailwind CSS via CDN
- Google Fonts via CDN
- Vanilla JavaScript
- Wistia embeds for video previews
- No React
- No build tooling

This matches the hiring brief requirement to work directly in Tailwind and HTML.

## Key Sections

### Hero

Introduces PromptEdit as one marketplace for AI tools creators already use. It highlights credit-based access, bundled creator assets, and the creator-count proof point.

### Product Proof

The page includes Wistia-powered video cards for:

- Marketplace walkthrough
- AI video tools demo
- Editing plug-in workflow

The videos use custom play buttons and poster thumbnails so the page looks polished before playback.

### AI Workflow Tiles

The "What you can create" section uses Envato-inspired workflow cards while keeping PromptEdit-specific copy:

- Image
- Video
- Sound
- Plugins

The cards are designed to feel like product category entry points rather than decorative feature cards.

### Sound Design Comparison

The before/after SFX section shows how sound effects can change the perceived quality of an edit. This keeps the useful sales argument from the original page but presents it in a cleaner format.

### Audio Preview Area

The audio rows are prepared as an audio-first interface for voice, clone, swap, SFX, and music previews.

Current limitation: the source files available from the old sales page are Wistia video embeds, not clean audio files. The UI is intentionally designed so PromptEdit can later replace those Wistia videos with direct audio files or a proper audio preview API.

### Creator Asset Library

The template/library section uses real extracted asset thumbnails from the current sales page for:

- Creator assets
- LUTs
- Sound effects
- Text animations
- Overlays
- Backgrounds

These cards preserve the credibility of the existing library while modernizing the layout.

### Pricing

Pricing is structured around two clear offers:

- Starter credits
- Creator plan

The layout keeps CTAs aligned at the bottom for cleaner comparison.

## Media Notes

Several videos and thumbnails are currently pulled from existing Wistia/Kajabi CDN assets from the old PromptEdit sales page. This keeps the redesign close to the current product and makes the submission feel grounded in real content instead of placeholder artwork.

Known media follow-up:

- Replace placeholder/reused demo videos when final assets are available.
- Replace Wistia video-based audio previews with direct audio files if the team can provide them.
- Confirm production licensing and long-term CDN paths before publishing outside a demo domain.

## Design Notes

- Dark marketplace UI with high-contrast white type.
- Blue accent treatment was introduced to better match the PromptEdit logo.
- Cards use rounded corners, subtle borders, and dense content spacing.
- CTAs are pill-shaped and consistent across the page.
- The page avoids editorial/magazine framing and keeps labels direct.
- Workflow cards were simplified to avoid overexplaining the product.

## Accessibility and Responsiveness

- Semantic section structure.
- Native `details` elements for FAQ.
- Keyboard-accessible custom video/audio preview triggers.
- Responsive grid collapse for tablet and mobile.
- Mobile headline sizing is reduced to avoid horizontal overflow.
- `overflow-x: hidden` is used to prevent marquee and media overflow.

## How To Run

Open:

```text
index.html
```

Because the page uses CDN assets, an internet connection is required for Tailwind, fonts, Wistia videos, and external thumbnails.

## Recommended Next Steps

1. Add the final official PromptEdit video links for every product proof card.
2. Replace the audio-preview Wistia embeds with real audio assets.
3. Publish the page on a temporary domain for the hiring submission.
4. Record a short Loom explaining the design decisions, content tradeoffs, and where production assets would be swapped in.
5. Test the hosted version on mobile Safari and Chrome after deployment.

## Submission Context

This page was created for the ContentCreator.com / PromptEdit front-end developer application. The intent is to demonstrate the ability to design and implement directly in Tailwind and HTML while improving the clarity, responsiveness, and perceived product quality of the existing sales page.
# content-creator-sales-page-redesign
