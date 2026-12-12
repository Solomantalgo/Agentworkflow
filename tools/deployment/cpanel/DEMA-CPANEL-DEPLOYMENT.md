# Dema cPanel deployment: static site and enquiry troubleshooting

Historical case study from December 12, 2026. This records reusable deployment lessons, not Dema's current release instructions. Before deploying Dema, read its [client production guide](https://github.com/Solomantalgo/dema-2/blob/main/docs/production.md) and [current deployment workflow](https://github.com/Solomantalgo/dema-2/blob/main/.github/workflows/deploy-cpanel.yml). The client repository is authoritative for current paths, credentials, release state, and rollback.

## Deployment method

Dema's React/TypeScript site builds with Vite into static `dist/` files, including prerendered route HTML. The cPanel host serves those files through Apache and runs a same-origin PHP handler for `/api/enquiry`; it is not a cPanel Node.js app. GitHub Actions builds and tests the source, generates the runtime PHP configuration from secrets, lints PHP, and uploads `dist/` over FTPS. At the time of this incident the workflow was manual (`workflow_dispatch`) because the FTP account pointed to the wrong directory. Static/PHP updates need no Passenger restart.

The workflow uses secret **names** `CPANEL_FTPS_HOST`, `CPANEL_FTPS_USER`, `CPANEL_FTPS_PASSWORD`, and `MAKE_WEBHOOK_URL`. Never put their values, a webhook URL, or live enquiry data in this shared guide, client source, screenshots, or logs.

## What failed and what proved the fix

| Observation | Established cause | Fix and verification |
| --- | --- | --- |
| GitHub Actions reported a successful FTPS upload, but the public domain still showed WordPress. | FTP `/` mapped to a nested directory, not the domain's document root. The uploaded React build and live WordPress files occupied different folders. | Inspect both paths in cPanel File Manager. The team archived WordPress intact and promoted the React build to the actual document root. An uncached homepage request showed the React site, and the tested direct routes returned HTTP 200. DNS did not need changing. The FTP root remained wrong, so a green upload still did not mean the live root was updated. |
| `/api/enquiry` returned 404. | Apache rewrites excluded the API path, but the PHP file was at `api/enquiry.php`. | Add a specific rewrite from `/api/enquiry` to `api/enquiry.php`; a subsequent GET returned the handler's expected HTTP 405 JSON response. |
| The first synthetic enquiry POST returned HTTP 500 with an empty body. | The GitHub Actions generator wrote literal `\\n` tokens into the PHP config, making it invalid. | Repair the live config without exposing its secret, change generation to valid PHP, and lint both PHP files before upload. A second synthetic POST returned HTTP 200 and `{ "delivered": true }`. This confirmed the explicit Make response after its Gmail step; receipt in both destination inboxes was still pending owner confirmation. |
| A fresh headless screenshot command failed with `browserType.launch: spawn EPERM`. | The environment blocked launching that browser process; this did not establish a page layout defect. | Use permitted browser access for live visual QA and keep screenshot verification marked pending until it actually runs. For Solomantalgo client sites, follow `BROWSER_AUTOMATION.md` and use the dedicated Customer Chrome session. |

The useful tools were cPanel File Manager for paths and live files, GitHub Actions logs for the upload and build steps, direct HTTP checks for routes and the synthetic enquiry, and the browser for visual checks. Tool success at one layer did not verify the next layer: build, FTPS transfer, Apache routing, PHP execution, Make delivery, and mailbox receipt were separate checks.

## Release gate and recovery lesson

At the recorded point, the live frontend was an earlier promoted build; a later pushed team-name correction had **not** reached the public domain. The FTPS account's directory still needed correction. Automated push deployment was paused until an account rooted at the real document root could be configured and the workflow's live-site verification passed. Never report a Git push or successful FTPS job as a live release without checking the public page and key flows.

The prior WordPress files were kept in a dated backup for rollback. Restoration required moving the React files out, returning the archived WordPress files to the document root, and rechecking the domain and PHP behavior. Keep `.well-known` in the live root when moving files so certificate renewal remains available. Read Dema's current production guide before using any recovery procedure, because its state may have changed.
