# Home Finds cPanel deployment: troubleshooting record

This is a historical case study of the Home Finds deployment, not the live runbook. Before any new deployment, read the client repository's [current cPanel deployment guide](https://github.com/Solomantalgo/Mighty-s-Home-Find/blob/main/docs/CPANEL-DEPLOYMENT.md) and [deployment workflow](https://github.com/Solomantalgo/Mighty-s-Home-Find/blob/main/.github/workflows/deploy-cpanel.yml). Current settings and application behavior can change. Keep new Home Finds decisions and operational details in that client repository; use this shared record for the reusable diagnostic sequence.

## Deployment path observed

Home Finds is a Next.js application hosted through cPanel Passenger. GitHub Actions builds it, publishes the generated runtime to `cpanel-deploy`, then connects by SSH to `/home2/mightyhomefinds/homefinds`. The server clone fetches and checks out that runtime and writes `tmp/restart.txt` to request a Passenger restart. Untracked server files, including runtime environment files and `node_modules`, are preserved by this deployment method.

The workflow requires GitHub secret names `CPANEL_SSH_PRIVATE_KEY`, `CPANEL_SSH_KEY_PASSPHRASE`, `CPANEL_SSH_KNOWN_HOSTS`, `CPANEL_SSH_HOST`, `CPANEL_SSH_PORT`, and `CPANEL_SSH_USER`. Host-key checking is strict. Never print or commit key material, the passphrase, or secret values.

## Diagnosis and resolution

| Stage | Observation and evidence | Established cause and fix | Verification |
| --- | --- | --- | --- |
| Finding SSH access | The cPanel browser Terminal worked, but `SSH_CONNECTION` was absent, so parsing it yielded no SSH port. `:2083` in the Terminal URL was the cPanel web interface port. External port 22 timed out; port 37980 accepted TCP connections on `cloud207.cloudwebhosting.com`. `ssh-keyscan` returned RSA, ECDSA, and ED25519 host keys for `[cloud207.cloudwebhosting.com]:37980`. | Use the Home Finds account's SSH target and verify the host-key fingerprint with the provider before storing the known-hosts entry. The SSH user is `mightyhomefinds`; do not substitute the separate MHD account username. | TCP reached port 37980 and host keys were retrieved. A TCP connection alone did not prove authentication. |
| Public-key authorization | GitHub received the private key, but SSH returned `Permission denied`. | The matching cPanel public key had not been authorized. Authorizing it resolved this authentication gate. | The deployment advanced past SSH authentication. |
| Private-key passphrase | A later run failed during SSH configuration because the private key was encrypted and the workflow could not decrypt it. | Set the correct `CPANEL_SSH_KEY_PASSPHRASE` GitHub secret. | The workflow advanced through SSH setup and deployment. |
| Passenger startup | After SSH deployment succeeded, the live site returned 503. `node` was unavailable in the default cPanel shell. The Node 22 environment was at `/home2/mightyhomefinds/nodevenv/homefinds/22/bin/activate`; `activate` and `node` were symlinks, explaining why `find ... -type f` found nothing. After sourcing `activate`, `node -v` returned `v22.23.5`. Installed `next` and `.next/BUILD_ID` confirmed runtime files were present. `PORT=3001 timeout 20s node passenger.cjs` printed its listening message. SWC warned that native code needed unavailable `GLIBC_2.29` and fell back to WASM; those warnings were not the 503 cause. | Configure a Passenger log, restart, and inspect the actual crash instead of treating a build warning as the cause. The log showed `passenger.cjs` threw because this cPanel Passenger environment supplied no valid `PORT`. The startup code was corrected to use the LiteSpeed application socket when `PORT` is absent and a TCP port when one is provided. | The live storefront loaded after the startup correction. |

The Passenger log was configured with:

```sh
cloudlinux-selector set --json --interpreter=nodejs --user=mightyhomefinds --app-root=homefinds --passenger-log-file=/home2/mightyhomefinds/homefinds/logs/passenger.log
```

Restart the app after changing its log or runtime settings. Do not interpret a successful manual `PORT=3001` start as proof that Passenger will supply `PORT`; the manual test used an explicit port.

## Current deployment checks and later requirements

For each deployment, inspect the GitHub Actions run through **Pull deployment and restart Passenger**, then request the live route and check relevant images, forms, and customer flows. A green build or successful file transfer alone does not establish that Passenger started. If the live site returns 503, inspect the Passenger log and runtime environment before changing unrelated build code.

Later requirements include cPanel runtime variables for Supabase and `HOMEFINDS_MEDIA_DIR`. Read the current client guide for their exact names, setup, and status. The production upload directory must persist outside the deployed checkout. Apply schema changes through new versioned Supabase migrations, following the client repository's current procedure. Do not infer that a historical successful storefront check validates later uploads, database changes, images, or forms.
