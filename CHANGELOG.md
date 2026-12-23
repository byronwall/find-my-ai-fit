# Changelog

This file records user-visible changes, important development workflow changes, and unresolved follow-ups. Detailed implementation retrospectives belong under `docs/` only when explicitly requested.

## Unreleased

- A production build keeps the sign-in link out of the `/api/auth/request-magic-link` response; it is in the server log. Local dev sign-in is unchanged.
- The sign-in redirect accepts only paths on this site, and a cookie that is not URI-encoded no longer breaks requests.

- Reworked the admin generation detail page into a schema-aware run inspector with readable request context, interpreted outputs, provider usage metrics, and a complete expandable field explorer in place of raw JSON dumps.
  - Added recent generated results directly to the usage desk, with period-aware links into each readable run and session/round identifiers on future generation events.

- Added a password-protected `/admin` usage desk with 24-hour, 7-day, 30-day, and all-time views of visitors, requests, errors, paths, and captured product events. Admin access now uses `ADMIN_PASSWORD` to issue a signed 30-day HttpOnly cookie, and the existing generation inspector shares the same gate.
  - Persisted client analytics events alongside request telemetry, excluded admin traffic from product usage counts, and added empty/loading/error states for the operational dashboard.
  - Fixed production analytics collection by registering the request middleware in SolidStart, awaiting file persistence before responses complete, and using a blocker-resistant keepalive event route with a beacon fallback.

- Split personalized work into durable, refresh-safe routes for profile review, each generated idea round, and the final brief. Session state, selections, round history, pending work, and generated briefs now persist as UUID-addressed JSON without retaining uploaded PDF bodies.
  - Corrected SolidStart's resolved client base so root deployments generate `/_server` requests instead of the invalid protocol-relative `//_server` URL.
  - Kept filesystem-only session modules behind server-function boundaries and stabilized the saved-session hydration key so refreshed routes hydrate instead of returning a false 404 with inert controls.
  - Disabled client analytics beacons in development so local ad blockers do not report harmless `/api/events` failures for ordinary grid interactions.
  - Revalidated the saved-session query before generated-route navigation so idea and brief pages receive the pending state immediately and replace it with completed output without requiring a manual refresh.

- Replaced the original prototype README with current Find My AI Fit product, workflow, setup, privacy, generation-history, deployment, and repository documentation, including current landing-page and idea-refinement screenshots.

- Replaced the stale “AI Use Case Grid” OpenGraph card with a “Find My AI Fit” social preview that uses the current strategy-studio brand, demonstrates the 3×3 opportunity map, and includes a clear next-step action. Completed the corresponding OpenGraph, Twitter, site-name, canonical URL, image-dimension, and alt-text metadata.

- Replaced per-cell narrower-idea generation with one polished “Generate more ideas…” flow: each generated grid now includes two or three multiple-choice direction questions, an open feedback field guides a fresh replacement set, history arrows revisit earlier outputs, and selections from every set remain available in the final brief. Moved the generation action into the sticky top navigation as a secondary companion to “Build brief.”

- Made the complete top-nav brand mark and name a keyboard-accessible home link that returns every workspace screen to `/`.

- Removed the redundant top-nav overflow menu and its Start over action.

- Reworked the final AI use case brief into a plan-first workspace with a task detail picker, per-task recommended starting points, and a readable prompt preview that preserves raw prompt copying.
  - Polished the brief with a stronger recommended-action anchor, high-contrast active task state, and readable labeled prompt paragraphs.
  - Put the concrete recommended task first, flattened the plan into the page, and removed the nested dark callout so the opening reads as one practical sequence.
  - Added a dedicated generated prompt for every selected task, moved each prompt into its task detail, and kept the desktop task picker visible while the detail scrolls.
  - Expanded the active task prompt to its full height so the page uses one vertical scrollbar.

- Simplified the opportunity grid into a checklist: each idea card now toggles “Interesting” directly, with save, dismiss, and detail actions removed from the grid workflow.
  - Hid the unchecked “Interesting” affordance until hover or keyboard focus while keeping selected cards visibly marked.
  - Moved each feasibility pill to the card’s top-right edge and consolidated the selection marker into the same header row to reduce card height.
### Added

- Durable product context for design and implementation work, including the product's audience, standalone value, portfolio role, lead-generation purpose, privacy boundaries, and intentionally flexible name and visual identity.
- Durable UUID-keyed records for every live LLM attempt, including inputs, outputs, provider metadata, timing, and errors, plus admin list and detail pages for reopening generations.
- Personalized AI use-case generation from a LinkedIn PDF with an editable profile review, facts/inferences separation, and strict structured output.
- Responsive 3×3 opportunity grid with the complete HR example, compact cards, detail inspection, dismissal, device-local saving, selection, focused-cell refinement, and additional idea generation.
- Live OpenAI-backed focus and next-step brief endpoints using `gpt-5.6-terra`, low reasoning effort, strict schemas, and no provider-side response storage.
- Portable execution brief with a ready-to-use prompt, copy action, Markdown export, and implementation handoff.
- Privacy copy, anonymous interaction analytics, safety warnings, test coverage, OpenGraph metadata, and generated social-preview art.
- Product documentation capturing all transcript-derived jobs, MVP scope, grid behavior, adjacent opportunities, example content, and verification evidence.

### Changed

- Improved the next-set direction dialog’s readability by reserving heavy type for its title and using calmer prompt and choice-label weights.
- Expanded the landing-page intake copy to welcome any resume PDF, not only LinkedIn profile exports.
- Documented and aligned the complete Docker Compose environment contract for OpenAI, deployment URLs, admin access, optional Resend email, and optional Stripe billing, using `gpt-5.6-terra` as the single default model.
- Adopted the Find My AI Fit identity in the app header and page metadata, with the selected ink-and-periwinkle fit mark and matching SVG favicon.
- Split personalized generation into a quick profile-and-direction pass followed by an opt-in full grid, with a dedicated progress state and a user-selected direction guiding the heavier generation.
- Added a 100-character recommended-detail meter to the optional direction field while continuing to accept longer, valid context up to the existing 800-character limit.
- Reworked the profile-review step around an immediate broad-scan path plus nine equal-height, text-truncated optional priorities that support multi-select and Select all without obstructive hover cards, with a repeated Continue action directly beneath the choices.
- Moved profile editing to the bottom of the review step and restyled facts and cautious inferences as distinct informational evidence rather than clickable cards.
- Reframed the grid from individual/team/organization scope to individual-startable work moments: prepare and synthesize, deliver and communicate, and review and improve.
- Clarified focused exploration and the AI-generated final brief, including distinct self-serve and implementation-help next actions.
- Redacted uploaded PDF content from generation traces while retaining prompt, model, timing, normalized output, and failure observability.
- Redesigned the public use-case experience as a crisp strategy workspace with a stronger sans-serif type ladder, a cool periwinkle/citrus palette, more distinctive edges and depth, a profile-first intake, a full-width 3×3 mechanism preview, and progressive disclosure for secondary workspace actions.
- Compressed the opportunity grid's sticky header and moved persistent counts, saved/selection status, reset, restore, and brief actions into it so the matrix appears sooner and key actions remain available while scrolling.
- Simplified the landing-page grid preview into a narrower, more readable visual overview with stronger labels and no repeated supporting micro-copy.
- Hid the optional 100-character guidance once a profile PDF is attached so it does not imply that extra typing is required.
- Turned the full landing page into a PDF drop target with a bold branded drag overlay, global drop handling, and clear invalid-file recovery.

### Verification

- TypeScript, 10 domain/infrastructure tests, ESLint, production build, API smoke tests, and responsive browser evaluation completed; see `docs/jobs-to-be-done-verification.md` and `tmp/evals/ai-use-case-grid.md`.

### Follow-ups

- None currently.
