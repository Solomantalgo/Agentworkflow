# Client project documentation rule

Every agent working on a Solomantalgo client project records significant decisions and findings **in that client's repository as the work progresses**. The planning agent remains the owner's sole contact, coordinates builder documentation, and checks the saved record before handoff and final review. A builder reports documentation changes and gaps to the planner, not directly to the owner.

## What to record

- For a significant failure or decision, record what was attempted, the observed result or exact non-secret error, the cause established by investigation, the fix applied, why it worked, how it was verified, and any remaining risk. Distinguish observed facts from hypotheses and pending checks. Update an earlier diagnosis when later evidence changes it.
- For tools that materially affected the project, record the tool and purpose, relevant version or connection method, the useful command or procedure, its result, and a limitation or workaround future agents need to know. Summarize routine tool use; do not paste transcripts or every command.
- For deployment, record the source branch and build process, target environment and runtime, deployment trigger, required **secret names** and runtime variable names, server paths where operationally useful, restart method, post-deployment checks, and rollback or recovery route if known. State which checks were actually run. A successful build or transfer is not proof that the live application works.
- Keep client facts, configuration, decisions, and operational instructions in the client repository. Read and update its existing docs first; use a dedicated deployment or operations document when the information would overload the project plan. Avoid duplicate sources of truth and keep cross references current.

## Project areas to cover when relevant

| Area | Durable record for the next agent |
| --- | --- |
| Design | Owner-selected direction, rejected ideas and reasons, visual system, responsive rules, interaction and motion behavior, reduced-motion treatment, and approved previews. |
| Content and assets | Approved copy and its source, pending facts, image and logo paths, ownership or licence, generated-image provenance and intended use, and any asset still missing. |
| Features and customer journeys | What forms, carts, bookings, payments, WhatsApp handoffs, and admin flows actually do; data sent or stored, validation, failure states, and features that are only prototypes. |
| Integrations and tools | Connected services, purpose, setup or connection method, secret **names**, relevant cost or limits, observed failures, and the commands or procedures needed to maintain them. |
| Data and files | Database schema and versioned migrations, access boundaries, backup/restore approach, persistent upload location, and data retention decisions that have been confirmed. |
| Quality checks | Test commands and results, desktop/mobile and accessibility checks, broken assets or routes, known defects, checks not run, and exact reproduction steps for unresolved issues. |
| SEO and analytics | Titles, metadata, structured data, canonical URLs, redirects, sitemap/indexing decisions, Search Console or analytics setup, and what was actually verified after launch. |
| Deployment and recovery | Hosting target, build and release procedure, runtime configuration names, live-route and customer-flow checks, rollback route, and current release status. |
| Maintenance | How to update content or products, recurring services and renewals, monitoring or support responsibilities, and common failure recovery steps. |

Cover only the areas the project actually uses. Mark important unimplemented or unverified work clearly; do not invent a payment system, database, integration, or production readiness for a demo. Put design decisions in the client plan and operational procedures in existing client docs where they fit. Add a new document only when it improves navigation; do not create nine files or repeat the same facts in several places.

Never record passwords, private keys, passphrases, access tokens, live secret values, or session contents in Markdown, chat, screenshots, logs, or commits. Use secret **names** and safe placeholders. Do not copy sensitive tool output into documentation.

## Shared lessons and handoff

When a significant finding has a lesson another client project could reuse, make **both** records during the same task: the full operational record in the client repository and a concise, secret-free guide under `AgentWorkflow/tools/<topic>/`. The planner coordinates this shared update and verifies that it was saved. Read existing guides first and update the applicable guide instead of creating a duplicate. Add a new guide only when no existing one fits, and link it from the appropriate shared workflow file. A shared case study may name a specific client when the owner requests it; label it historical and point to the client's authoritative current runbook. If the shared workspace is not writable, give the planner the exact path and ready-to-save content, and report that the shared guide was not saved. Do not describe client-only documentation as completion of the shared lesson.

Before a builder handoff or final report, reread the saved client documentation, verify links and paths, and confirm that the plan, builder prompt, deployment instructions, and actual implementation agree. Record unfinished checks and handover risks explicitly. If the target workspace is not writable, provide the exact intended path and ready-to-save content, and state that the file was **not saved**; do not claim the documentation is complete.
