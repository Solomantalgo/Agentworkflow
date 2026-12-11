# Client website browser automation

This policy applies to browser interaction for Solomantalgo client websites: visual inspection, form and flow testing, screenshots, console/network checks, and browser-based debugging. It also applies to demo previews. It does not replace CLI work, file inspection, image generation, read-only web research, or necessary interaction with non-browser apps.

## Dedicated browser

- **Browser:** Google Chrome, dedicated `Chrome-Customer-Debug` profile.
- **CDP endpoint:** `http://127.0.0.1:9222`.
- **Profile directory:** `%LOCALAPPDATA%\Chrome-Customer-Debug`.
- **Default method:** Playwright connected to the already-running Chrome over CDP. Prefer a Playwright MCP tool only when it is configured to use **this exact endpoint and profile**. Otherwise use `chromium.connectOverCDP('http://127.0.0.1:9222')` from the project or a small local script.

Before connecting, check that the endpoint responds and, where possible, that the Chrome process on port 9222 uses the dedicated profile. Do not assume any reachable CDP endpoint is the right browser. If the endpoint is absent, check for a running Chrome process already using the dedicated profile. If none exists, start the installed Chrome executable with `--remote-debugging-port=9222` and `--user-data-dir="%LOCALAPPDATA%\Chrome-Customer-Debug"`, using a hidden background window. Then wait briefly and verify both the endpoint and profile before connecting. Never restart or replace an existing owner session, and do not start a second process against a profile already in use. Connect to its existing default context; if the installed Playwright version supports `noDefaults: true`, use it to avoid changing settings in that context. Do not use `chromium.launch()`, `launchPersistentContext()`, or `browser.newPage()` as a substitute for the dedicated session. Inspect existing tabs with `browser.contexts()[0].pages()` and create task tabs with `browser.contexts()[0].newPage()` when needed.

## Protect the owner's session

- Inspect existing tabs by title and URL to find tabs already created for this task. Reuse them when practical; create additional tabs in the dedicated context as needed for comparisons, reference sites, separate views, or multi-tab flows. Track which tabs the agent created. Do not navigate, click, or change unrelated tabs or an active owner workflow.
- Keep client website browser actions within the task tabs using CDP. Do not use Windows desktop Computer Use, mouse/keyboard automation, or foreground window control for website testing and form filling when the dedicated Chrome session can perform the task. The dedicated browser may remain visible, but automation should not take over the owner's desktop.
- Desktop Computer Use is allowed when the task genuinely requires interaction with a non-browser app or system dialog that available CLI, file tools, connectors, or CDP cannot handle. Use it only for the necessary steps, avoid disrupting the owner's active work, and return control promptly. Do not use a desktop browser window as a routine substitute for Customer Chrome.
- Never close the Chrome process or its default context. Never close a tab that existed before the task. Close only a tab created by this task if cleanup is appropriate; leave the browser and other tabs open.
- Preserve cookies, cache, local storage, session storage, and sign-ins. Do not read or print credentials, cookies, tokens, or session data. Do not write them to screenshots, logs, reports, or the repository.
- Use test data for forms. Do not submit a live form, order, payment, or message that creates an external effect unless that action is part of the owner's authorized test. Do not overwrite customer data.
- Change viewport or device emulation only on the relevant task tab, and restore its original size when reusing a pre-existing task tab. Do not change settings for the entire browser context.

## Testing sequence

1. Connect to Customer Chrome and identify existing task tabs or create the tabs needed in the existing context.
2. Navigate only those task tabs to the local or deployed client site and relevant references.
3. Check the requested customer journey, console errors, failed requests, and visible layout as relevant.
4. Test desktop and mobile viewport sizes on task tabs and save useful screenshots in the client project.
5. Report reproducible findings, files or routes affected, and checks completed. Leave Chrome and unrelated tabs untouched.

If the endpoint remains unavailable after the safe startup check, or the profile cannot be verified, continue non-browser checks and report that browser verification remains incomplete. Do not silently launch a different profile, headless browser, or desktop automation for client website testing. When the owner explicitly directs inspection of a separate external tool already open in another browser, desktop Computer Use may inspect that tool; keep client website testing in the dedicated session. Puppeteer is an exception only when an existing project requires it or Playwright cannot reasonably perform the task, and it must connect to the **same** CDP session.

Playwright's `connectOverCDP()` uses the default context of the existing Chromium browser. Its connection has some limitations compared with a Playwright-launched browser. If a particular test cannot be done through CDP, report that specific limitation and use non-browser checks while the owner decides whether an alternate browser is acceptable.

References: [Playwright `connectOverCDP`](https://playwright.dev/docs/api/class-browsertype#browser-type-connect-over-cdp) and [Chrome's remote-debugging profile guidance](https://developer.chrome.com/blog/remote-debugging-port).
