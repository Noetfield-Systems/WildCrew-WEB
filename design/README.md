# WildCrew — Field Intelligence design direction

Status: visual concept, not an operational release. Open [preview.html](preview.html) in a browser. The preview uses only static local data and simulated state changes; it makes no provider calls.

## Identity
- Wordmark: WildCrew. Independent, confident, technical. No OpenClaw marks.
- Brand promise: Intelligence unleashed.
- Mark: angular wolf-head concept, designed to read at small sizes; final trademark and icon refinement outstanding.
- Dark surface #10130f / panel #171b16 / ink #f0f0e5 / accent #ddf65d.
- Light surface #eceee4 / panel #f7f8ef / ink #20271c / accent #4f6c0a for text.
- Restrained warm rust for attention; runtime states must include text/icon distinctions, not color alone.
- Typography: editorial grotesk display, system sans body, mono for telemetry. No external font dependency in preview.
- Motion: event-driven, restrained; support reduced-motion preference. No gratuitous gradients, neon glow or animation loops.

## Public product experience
Landing: typographic hero, crew topology, product demonstration, installation, documentation, releases, ecosystem and contribution. Link only verified releases. Separate conceptual statements from actual measured capabilities. Public copy English.

## Desktop application
Use the same tokens and visual hierarchy across Mission Control, Crew Studio, Models & Hardware, Tools & Skills, Receipts, Memory, Settings. Every live state must map to an observed runtime event. Provide local/cloud provenance, per-agent scope, context budget, queued versus executing distinction, retry and recovery status, independent verification, cost/usage when available, pause/resume with actual runtime semantics. Mission graph and timeline must not imply parallel inference unless measured.

## Implementation handoff
Use existing WildCrew core and upstream component framework; avoid adding another runtime or rewriting working UI purely for styling. Extract shared tokens into the actual application when its source exists. Preserve accessible keyboard navigation, focus, contrast, responsive layouts, reduced motion, and error/empty/loading states. Replace demo fixtures with typed runtime read models. Run visual and functional tests at desktop and mobile sizes before shipping. Keep this preview as a standalone design reference; it is not the deployed website. No internal Noetfield data or credentials belong in public assets.
