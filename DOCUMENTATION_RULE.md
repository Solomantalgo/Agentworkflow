# Client project documentation rule

Every agent working on a Solomantalgo client project records significant implementation, tool, and deployment findings **in that client's repository as the work progresses**. The planning agent remains the owner's sole contact, coordinates builder documentation, and checks the saved record before handoff and final review. A builder reports documentation changes and gaps to the planner, not directly to the owner.

## What to record

- For a significant failure or decision, record what was attempted, the observed result or exact non-secret error, the cause established by investigation, the fix applied, why it worked, how it was verified, and any remaining risk. Distinguish observed facts from hypotheses and pending checks. Update an earlier diagnosis when later evidence changes it.
- For tools that materially affected the project, record the tool and purpose, relevant version or connection method, the useful command or procedure, its result, and a limitation or workaround future agents need to know. Summarize routine tool use; do not paste transcripts or every command.
- For deployment, record the source branch and build process, target environment and runtime, deployment trigger, required **secret names** and runtime variable names, server paths where operationally useful, restart method, post-deployment checks, and rollback or recovery route if known. State which checks were actually run. A successful build or transfer is not proof that the live application works.
- Keep client facts, configuration, decisions, and operational instructions in the client repository. Read and update its existing docs first; use a dedicated deployment or operations document when the information would overload the project plan. Avoid duplicate sources of truth and keep cross references current.

Never record passwords, private keys, passphrases, access tokens, live secret values, or session contents in Markdown, chat, screenshots, logs, or commits. Use secret **names** and safe placeholders. Do not copy sensitive tool output into documentation.

## Shared lessons and handoff

When a significant finding has a lesson another client project could reuse, make **both** records during the same task: the full operational record in the client repository and a concise, secret-free guide under `AgentWorkflow/tools/<topic>/`. The planner coordinates this shared update and verifies that it was saved. Read existing guides first and update the applicable guide instead of creating a duplicate. Add a new guide only when no existing one fits, and link it from the appropriate shared workflow file. A shared case study may name a specific client when the owner requests it; label it historical and point to the client's authoritative current runbook. If the shared workspace is not writable, give the planner the exact path and ready-to-save content, and report that the shared guide was not saved. Do not describe client-only documentation as completion of the shared lesson.

Before a builder handoff or final report, reread the saved client documentation, verify links and paths, and confirm that the plan, builder prompt, deployment instructions, and actual implementation agree. Record unfinished checks and handover risks explicitly. If the target workspace is not writable, provide the exact intended path and ready-to-save content, and state that the file was **not saved**; do not claim the documentation is complete.
