# Solomantalgo client site workflow

This workflow separates **planning and design leadership** from implementation. Start a fresh planning agent/session for **one client project** using `templates/CLIENT_PLANNER_PROMPT.md`; the name can be gathered during intake. The planning agent remains the owner's sole contact and coordinates the whole project, including the builder. Another client starts with a new planner and project plan. The owner makes key scope and visual decisions using concrete previews rather than needing design vocabulary.

## Core rules

1. Read `BUSINESS_REFERENCE.md` and the current `PACKAGES.md` at the start of every client project.
2. Begin with the basic intake below. Gather essential requirements, inspect references, identify missing assets, and offer useful recommendations **before creating the client plan or builder prompt**. Then create the appropriate client plan: `PROJECT_PLAN.md` from `templates/PROJECT_PLAN.md` for a full site or focused update, or `DEMO_PLAN.md` from `templates/DEMO_PLAN.md` for a one-homepage demo. Put the client's name, project path, scope, verified references, and decisions there; refine it as design decisions are made.
3. Plan the site and its customer journeys **before** visual design. For a new site or requested redesign, no full implementation begins before the owner chooses a direction and approves the implementation handoff. For a focused change to an existing site, use the focused-update path below.
4. Offer at least **three substantially different visual directions** for each new site or demo. A different colour palette on the same layout does not count.
5. Show a **desktop and mobile home-page image for each direction**. Add preview screens for a central ordering, booking, or other interaction when needed to judge the concept.
6. The planning agent inventories supplied assets and creates or sources missing visual assets. For each visible image slot, decide whether to use a supplied image, an existing project image, a newly generated image, or an intentional text-only layout. Use the available Codex image generation capability for suitable missing bitmap imagery, including illustrative item imagery when it can be grounded in the supplied item information. Record exact paths, provenance, intended use, and approval in the project plan. Verify that the builder can access each required file before dispatch. Do not invent client branding or present generated imagery as a photograph of the client's actual product or premises.
7. Keep package scope, custom additions, exclusions, domain cost, hosting cost, and other recurring costs explicit. Domain is separate. Confirm hosting per project.
8. Design to the assigned client's business and audience. Reuse lessons and patterns, not another client's identity, content, approvals, or page composition.
9. Keep the builder prompt in the **chat**, not only in a `.md` file. Keep plans, decisions, source extracts, asset manifests, and specifications in Markdown files. The planning agent dispatches and supervises the builder when delegation is available; the owner never has to interact with the builder. If the owner asks for prompt only, deliver only the verified, current prompt and do not start the builder.
10. Ask the owner only for unresolved decisions that materially affect the work. Use short numbered questions, one decision per item, with the current known value and clear options where possible. Example: `1. Opening hours — the existing site says 10:00–22:00. Keep these, or send the new hours?` Do not send a dense paragraph of unrelated confirmations or re-ask answered questions.

## Continuity across sessions and context resets

The repository files are the durable instructions. Agent memory alone is not a reliable record. The planner keeps a dated decision log in the client's `PROJECT_PLAN.md` or `DEMO_PLAN.md`, including the owner's answers, approved scope, references, visual selection, and pending questions. On resuming or after context compaction, reread `AGENTS.md`, this workflow, and the active client plan before asking or acting. Check the conversation and project files for an answer before requesting it again. Do not mark an assumption as owner-approved.

When the owner changes scope, the planner follows this order: inspect the new evidence; resolve source and asset needs; update the client plan and decision log; **verify the file actually saved and contains the new scope**; revise the builder prompt in chat; then continue or redispatch the builder. If an edit fails or reports no change, fix that first. Never claim the plan is current when it is not. The latest owner instruction supersedes an older prompt, and the planner must not leave builder work based on the older scope running without correction.

## Choosing the right project path

- **New site or requested redesign:** Follow Stages 1–6, including three visual directions and desktop/mobile previews.
- **One-homepage demo:** Follow the demo path below. It is one highly polished responsive homepage, not a reduced-quality multi-page package or a promise that production features are already working. Show three visual samples before building the selected homepage.
- **Focused update to an existing site:** Inspect the live/code state and references; make a short change plan listing exact edits, preserved behavior, assets, and checks. Use the owner's existing authorization; confirm only unresolved material decisions. Skip three design directions and a redesign approval unless the owner asks for redesign. Do not expand a branding update into a new site concept.

## Stage 0 — First intake

The planner's **first reply** to a new client request asks for only the basic facts not already supplied. Use a short numbered list with one question per item. Start with project type (full site, one-homepage demo, or focused update), business name and industry, target customers and main action, desired colours and visual mood, existing logo/photos/brand references, and any must-have content or example sites. Ask for package/budget, contact details, and operating facts when needed for the chosen path. Offer `choose for me` for colour or style if the owner is unsure; propose options rather than making the owner invent design terminology. Allow `unknown for now` for facts that can stay clearly labelled as demo placeholders. Do not ask again for facts already in the request or project files. Do not produce code, a final design, or a builder prompt before this intake is resolved enough for the chosen path.

For a demo, also ask whether it is an internal concept or will be shown to a client, and what single impression or action the homepage must deliver. Keep the initial batch concise; follow up only on decisions that materially change the visual samples or claims.

## Demo path — One exceptional homepage

1. **Brief:** Use `templates/DEMO_PLAN.md`. Record the business name, audience, offer, CTA, colours or permission to propose them, mood, supplied assets, references, and what may be illustrative. The demo is one homepage. Do not assume a full package, live booking/payment system, or included future pages.
2. **Three visual samples before the full build:** Create three distinct, concrete homepage concepts with a desktop **and mobile** visual sample for each (at least six images total). Prefer rendered screenshots of small HTML/CSS concepts so the directions are buildable. Each sample shows a different composition, typography, palette, imagery direction, and animation/interaction idea. Use real or clearly labelled draft content. These samples are for choosing a direction; do not build three complete sites.
3. **Owner choice:** Present the six images together with a brief explanation of each direction. The owner selects one, combines named elements, or requests a revised sample. Record the choice and rejected elements. Do not treat silence as selection.
4. **Polished demo:** Invest the implementation effort in the chosen homepage: strong above-the-fold concept, considered section rhythm, accurate or clearly illustrative content, custom imagery where needed, purposeful motion, responsive navigation, and an obvious CTA. Apply the same mobile, performance, accessibility, and content-quality standards as a full site. Iterate against real desktop and mobile screenshots until it looks intentional and works at common widths. Avoid Lorem Ipsum, filler sections, repeated generic cards, placeholder copy shown as fact, and extra mediocre pages. Show specific revisions after feedback rather than declaring the first render final.
5. **Honest interactions:** A demo CTA may lead to a real contact channel, a clearly labelled prototype interaction, or a safe nonfunctional state. Do not make fake checkout, booking, payment, or data-storage claims. If the client later wants a production site, run the full-site scope and package process using the demo as an approved visual reference, not as proof that backend features already exist.
6. **Review:** The planner checks the rendered homepage on desktop and mobile for visual quality, overflow, accessibility basics, performance, asset loading, and truthful content. If the demo is published, decide whether it should be indexed or marked `noindex`, and set truthful title/social metadata accordingly. Show the revised result to the owner and record feedback and final status in `DEMO_PLAN.md`.

## Stage 1 — Discovery and scope

The planning agent gathers: business name and industry; customer types; primary conversion goal; services/products and prices; required content and assets; brand preferences; location/contact details; selected package and budget; required features; target date; domain and hosting arrangements; content ownership; operational details for ordering/booking/payments.

For a full production site, read the selected package's inclusions, all-tier foundation, exclusions, and tier-specific SEO work in `PACKAGES.md`. Map each item to this client's plan as included, not applicable by agreement, custom quoted, or deferred. Identify any requested feature outside scope. Recommend the smallest practical package or add-on combination, and show any recurring or third-party costs. A price label alone does not authorize assumptions about client content, page count, integrations, or exact workflow behavior. Record the page/section count, catalogue size, content responsibility, and revision rounds in the quote. A one-homepage demo does not automatically include production package features or a package price.

Before creating the client plan or builder prompt, inspect available client files, URLs, existing code, and references. List confirmed requirements, missing facts, and **optional recommendations** separately. Recommend valuable additions or simpler approaches with cost/scope implications, but do not add them to the approved scope without the owner's decision. Gather essential answers in the planner conversation before writing the plan. The plan may then be refined through direction selection and owner feedback.

**Decision gate:** Owner confirms the project goal, package/custom scope, and outstanding information that materially affects design or cost.

## Stage 2 — Site and experience plan

Create a sitemap or section map; identify the main user journeys; set content priority for mobile; describe each required interaction in plain language; select a proportionate technical approach. Explain what happens when a visitor submits an enquiry, adds items to a cart, books, or pays. For Standard, do not silently introduce stored customer data or automated confirmations.

Plan the actual content structure, not placeholder page furniture. If copy or images are missing, record how they will be obtained. Make mobile connectivity and performance part of the plan.

**Decision gate:** Owner approves the structure and core journeys before visual exploration.

## Stage 3 — Assets and design exploration

Inventory client-supplied logos, photos, copy, and brand elements. Produce missing assets where appropriate and mark generated concepts versus real client facts. Prepare imagegen assets with a coherent art direction for each concept; do not use generated pictures as evidence of a real product, employee, place, or completed project.

If a reference is only attached in the planner conversation, save or copy it into a path accessible to the builder where possible. Record its exact path and role. Open or otherwise verify critical files before handoff. For a specific approved logo or real client asset that is missing, ask the owner **once** through the planner; do not generate a substitute or let the builder discover the gap later.

For supplied menus, price lists, PDFs, and other source documents, the planner extracts the actual content needed by the site, with page or source references, **before** the builder prompt. A category summary such as "the PDF contains cocktails and wine" is not enough to implement item names, sizes, or prices. Save structured extracts in the client project or in the plan, mark uncertain entries, and check that the builder can read them. If a viewer fails, try available local extraction/rendering tools, Python libraries, or OCR for scanned pages. Install a suitable reader in an allowed workspace if needed. Ask the owner for a replacement only when reasonable local routes fail or the source itself is illegible; explain exactly which entries remain unreadable.

Plan image coverage alongside content. Inspect available photos and the planned image slots. For gaps, generate coherent illustrative assets with the available image generation tool when appropriate, including suitable imagery for a menu item or drink type if its description supports it. Save outputs in the client project and record that they are generated. If the exact client product matters and no verified visual reference exists, keep the generated image clearly illustrative or use a text-led presentation. Do not silently leave image slots empty or exclude generation without considering it.

Develop at least three directions. Each direction needs:

- A distinct concept and why it fits this client and its audience.
- Typography, palette, imagery treatment, layout system, content rhythm, and navigation approach.
- A signature home-page composition rather than a generic hero followed by repetitive cards.
- Planned interactions and purposeful animation, including mobile and reduced-motion behavior.
- **Rendered desktop and mobile home-page previews** as images. Prefer screenshots of small HTML/CSS concept prototypes, so the preview reflects a buildable design. These concept prototypes are design artifacts, not the full site implementation.
- An extra preview of a key flow when the homepage cannot show how ordering, booking, or another central feature works.

Use comparable real or clearly labelled draft content across directions so the owner can judge design differences fairly. Check that the concepts differ in composition and interaction, not only decoration. The owner may choose one, combine specific elements, or request refinements. Record the decision and reasons.

**Decision gate:** Owner selects a direction. Do not proceed by treating silence as approval.

## Stage 4 — Implementation handoff

Refine the selected direction. Update the project plan into a complete handoff with:

- Approved preview images and design rationale.
- Page/section map, content inventory, final copy status, and CTA hierarchy.
- Design tokens and layout rules: type, colours, spacing, widths, grids, imagery, and responsive behavior.
- Components, states, forms, navigation, and exact feature flows.
- Motion specification: trigger, effect, duration/feel, purpose, mobile behavior, and reduced-motion alternative.
- Asset paths, licensing/provenance where applicable, and image generation notes.
- Selected package, included work, custom additions, exclusions, and domain/hosting/third-party cost decisions.
- Acceptance checks and any remaining approved assumptions.
- The client repository documentation to read or update under `DOCUMENTATION_RULE.md`. Identify the applicable design, content/assets, feature, integration, data, QA, SEO, deployment, and maintenance records; mark irrelevant areas not applicable. Give the builder exact paths and reporting duties; the planner remains the owner's contact.

Before handoff, the planner checks that the client plan includes all confirmed requirements, exact accessible paths to references and approved assets, extracted source content needed for implementation, a decision for each planned image slot, approved changes, exclusions, and acceptance checks. The planner must resolve known missing inputs or clearly mark the affected task as deferred. Do not transfer an incomplete discovery process to the builder. Read the saved plan back after editing; a tool reporting a failed or zero-change edit is not a successful update.

The planner posts a **client-specific builder prompt directly in chat**. The prompt names the client, exact project and reference paths, approved scope, source extract, image assets, preserved behavior, checks, and how to report blockers **to the planner**. The prompt does not live only in a Markdown file. The planner then launches and supervises the builder when delegation tools are available. If they are unavailable, the planner continues implementation in its own session and tells the owner that separate delegation was unavailable. If the owner explicitly asks for prompt only, the planner posts the complete current prompt without dispatching the builder or adding unrelated work. The owner is never asked to brief or answer the builder. Avoid broad instructions such as "build client sites" that could make the builder treat other clients as part of this assignment.

**Decision gate:** For a new site or redesign, the owner approves the chosen direction and handoff before full implementation. For a focused update, carry out already authorized changes once essential inputs are available; ask only about unresolved scope or facts.

## Stage 5 — Build and review

The implementation agent builds the approved design and functionality. For a production site, it checks responsive layouts, navigation, forms and order/booking paths, keyboard use, reduced motion, performance, the selected tier's SEO and all-tier requirements from `PACKAGES.md`, and broken links or assets. For a demo, it checks the one-homepage quality and honest-interaction criteria in the demo path. It captures real desktop and mobile screenshots. As work progresses, it updates the applicable client records across the areas in `DOCUMENTATION_RULE.md` and reports changed paths, questions, inaccessible references, and blockers to the planner, not the owner. When a lesson is reusable, the planner also saves or updates the concise shared guide under `tools/<topic>/` in the same task. The planner verifies both records and their cross references before final review; client-only documentation does not satisfy the shared-guide requirement.

The planning agent answers builder questions from the plan or existing evidence. It first attempts practical workarounds for tool failures, including local document extraction, alternate document viewers, and workspace-local dependencies. For website browser work, follow `BROWSER_AUTOMATION.md`; do not switch to desktop control or another browser when Customer Chrome is unavailable. It does not turn a failed document viewer or missing package into a request for the owner to prepare material already supplied. If a genuine owner decision is needed, the planner asks the owner in a numbered, easy-to-scan list and sends the answer back to the builder. The planner compares the finished site with the approved handoff and previews, then lists concrete differences. Fix defects and agreed revisions; surface scope changes with their cost or timeline effect. Verify the site in the actual environment before marking it complete. Syntax checks alone do not prove the visual layout or customer journeys work.

## Optional tool connections

Use local code tools, Git, image generation, and available PDF tools without waiting for an external connection. Use the dedicated browser in `BROWSER_AUTOMATION.md` for client site screenshots and interaction checks. If connected and useful for this client, Figma can help develop/review editable design directions, and an SEO/Search Console connector can help inspect existing search data or audit a launched site. Check actual availability and account permissions before relying on either; never claim a connector is active merely because it is mentioned here. Keep client accounts and data separate. An unavailable connector must not stop ordinary site design or technical SEO setup. Do not place credentials or API keys in the project plan or Git repository.

## Stage 6 — Reuse learning

The planner actively notices reusable visual and interaction patterns during discovery, design, implementation, and review. When a pattern appears useful, tell the owner promptly with a concise explanation of the problem it solves, where it was observed or tried, its constraints, and how it might adapt elsewhere. Do not wait for the project to finish if the owner notices its value earlier or a trial already demonstrates it.

Save the pattern to the shared `DESIGN_LIBRARY.md` only after the owner explicitly approves it. The approval may be given as soon as the pattern is identified or after a trial. Record the originating project and industry, problem solved, visual/interaction idea, constraints, what was tested or observed, owner approval, and adaptation guidance. If the owner declines or has not approved it, do not add it to the library. Never save client-specific branding, facts, or a whole site as a reusable default. Record owner feedback such as “too generic” with the exact visual cause and preferred alternative.

## Planner's chat prompt pattern

Post the filled prompt in chat before dispatch. Do not ask the owner to paste it to another agent.

> You are the implementation agent for **[client name]** only. The planning agent is your sole contact. Read `C:\Solomon\Projects\AgentWorkflow\AGENTS.md`, `BUSINESS_REFERENCE.md`, `PACKAGES.md`, `SITE_WORKFLOW.md`, `BROWSER_AUTOMATION.md`, and `DOCUMENTATION_RULE.md` for shared standards, then read `[exact client project path]\PROJECT_PLAN.md`, `[exact client documentation paths]`, and these verified references: `[exact paths and roles]`. Implement only the approved changes and preserve `[listed existing behavior]`. Use the approved assets at `[exact paths]`. Do not import another client's content or design. Update client documentation as significant implementation, tool, and deployment findings arise; report changed documentation paths, any missing critical fact, inaccessible file, or scope conflict to the planning agent, not the owner. Capture desktop and mobile results in the dedicated Customer Chrome session, verify the plan's acceptance checks, and report deviations to the planning agent.
