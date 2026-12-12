# oci-vm-sniper

A throwaway GitHub Actions workflow that keeps re-running an **OCI Resource Manager**
stack's *apply* job on a schedule. Oracle's Always-Free **A1 (Ampere)** capacity in
popular regions is almost always "Out of host capacity" — this snipes a slot the moment
one frees up, then creates your VM and stops itself.

## How it works

Every ~20 minutes (`.github/workflows/sniper.yml`):

1. Installs the OCI CLI and authenticates from secrets (no config file on disk).
2. Runs `oci resource-manager job create-apply-job` against your stack (auto-approved).
3. Waits for the job to finish:
   - **FAILED** (no capacity) → the run stays **green** and silent. This is normal — it just tries again next time.
   - **SUCCEEDED** (got a slot!) → opens a GitHub **Issue** titled "🎉 VM PROVISIONED" (which emails you) and **auto-disables this workflow** so it stops hammering Oracle.

So: **green runs = still trying. A new Issue = you won.** You never have to watch it.

> If the OCI credentials are wrong, the very first run turns **red** and GitHub emails you —
> so you'll catch a misconfiguration immediately.

## Setup — add these 6 secrets

Repo → **Settings → Secrets and variables → Actions → New repository secret**:

| Secret name           | Value |
|-----------------------|-------|
| `OCI_CLI_USER`        | your user OCID (`ocid1.user.oc1..…`) |
| `OCI_CLI_TENANCY`     | your tenancy OCID (`ocid1.tenancy.oc1..…`) |
| `OCI_CLI_FINGERPRINT` | the API key fingerprint (`bb:fd:…`) |
| `OCI_CLI_REGION`      | e.g. `ap-mumbai-1` |
| `OCI_CLI_KEY_CONTENT` | the **entire** contents of your API private key `.pem` (incl. the `-----BEGIN/END-----` lines) |
| `OCI_STACK_ID`        | your Resource Manager stack OCID (`ocid1.ormstack.oc1..…`) |

The private key never lives in this repo — only as the encrypted `OCI_CLI_KEY_CONTENT` secret.

## Running & watching

- **First test:** Actions tab → "OCI VM Sniper" → **Run workflow** (runs immediately, confirms auth works).
- **Logs:** Actions tab → click any run → `apply` job → full step output (job id, final state).
- **Schedule:** GitHub cron is approximate and can lag/skip under load — "~20 min", not exact.

## Stopping

It auto-disables on success. To stop early: Actions tab → "OCI VM Sniper" → **⋯ → Disable workflow**,
or just delete this repo once you have your VM.
