# Agentworkflow

Planning and design workflow for Solomantalgo Web Design client websites.

Start a new client planning agent with [CLIENT_PLANNER_PROMPT.md](templates/CLIENT_PLANNER_PROMPT.md). Give it any facts already known; its first reply asks for the missing basics, including whether the work is a full site or a one-homepage demo. [AGENTS.md](AGENTS.md) directs the agent to the shared business reference, packages, workflow, and matching [full-site](templates/PROJECT_PLAN.md) or [demo](templates/DEMO_PLAN.md) plan template.

The planning agent is the owner's sole contact. It posts a client-specific builder prompt in chat, manages the builder, and keeps plans, decisions, and asset locations in the client project's Markdown plan. Shared workflow changes can be committed and pushed to `https://github.com/Solomantalgo/Agentworkflow.git`.

Client site browser testing uses the dedicated [Customer Chrome session](BROWSER_AUTOMATION.md) through Playwright/CDP so agents do not take over the owner's Windows desktop.

Follow the [documentation rule](DOCUMENTATION_RULE.md) for client project decisions, significant tool use, deployment procedures, and verified troubleshooting. Shared lessons live under `tools/`; the [Home Finds cPanel case study](tools/deployment/cpanel/HOMEFINDS-CPANEL-DEPLOYMENT.md) records one historical deployment, while its client repository holds the current runbook.
The [Dema cPanel case study](tools/deployment/cpanel/DEMA-CPANEL-DEPLOYMENT.md) records a separate static-site and PHP/FTPS incident; Dema's client repository remains the source for its current deployment state.
