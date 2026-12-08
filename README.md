# humind-workflows

Shared reusable GitHub Actions workflows for the Humind platform.

## Available Workflows

### `slot-deploy-region.yml`
**Used by:** humind-backend, humind-website

Zero-downtime slot-based deployment for a single Azure App Service region.

**Flow:** Deploy to staging slot → Health check → Swap to production → Verify → Auto-rollback on failure

```yaml
uses: Castieldan/humind-workflows/.github/workflows/slot-deploy-region.yml@main
with:
  region_label: 'Europe'
  app_name: 'my-api-app'
  resource_group: 'my-resource-group'
  staging_url: 'https://...staging.azurewebsites.net'
  production_url: 'https://...azurewebsites.net'
  artifact_name: 'node-app'
  artifact_filename: 'deploy.zip'
  health_check_path: '/health'
  env_staging: 'Production-Europe-Staging'
  env_production: 'Production-Europe'
  version: '20260223-a1b2c3d'
  # Optional: stop the staging slot once the deploy is over (it is started
  # again by the next deploy). The caller must then serialize its runs.
  # The slot is stopped `staging_drain_seconds` (default 60) after a healthy
  # production, or at once after a successful roll back; in every other case,
  # and with `skip_swap`, it is left as it is.
  stop_staging_after: true
secrets: inherit
```

**Outputs:** `deployment_status` — `staging-only`, `healthy`, `rolled-back`, or `unhealthy`

---

### `container-slot-deploy.yml`
**Used by:** humind-chat-service (production)

Zero-downtime deployment of a Docker image to an Azure App Service through its `staging` slot, kept stopped between deploys.

**Flow:** Set image and version on the stopped slot → Start → Wait for its instances → Swap (warm-up on `/health`) → Verify production → Swap back on failure → Stop the slot

**Requires:** a slot named `staging`, `WEBSITE_SWAP_WARMUP_PING_PATH` / `_STATUSES` on the app and its slot (the run refuses a slot without them), per-slot settings marked sticky, and the identities the slot needs.

**Started for real:** Azure can report the instances of a slot `READY` minutes before their containers run (a slot stopped a few minutes earlier), and a swap issued in that window never completes. The run waits for the platform log of each instance to say `State: Started` (read through the management plane; only the lines of the platform are read). If that log cannot be read, `READY` instances are accepted 8 minutes into the wait, with a warning; if it says that an instance has not started, the run fails after 15 minutes and production is untouched.

```yaml
uses: Castieldan/humind-workflows/.github/workflows/container-slot-deploy.yml@main
with:
  app_name: ${{ vars.PROD_EU_APP_NAME }}
  resource_group: ${{ vars.PROD_EU_RESOURCE_GROUP }}
  image_uri: 'registry.azurecr.io/my-service:20260223-a1b2c3d'
  version: '20260223-a1b2c3d'
  app_url: ${{ vars.PROD_EU_URL }}
  environment_name: 'Production-Europe'
```

**Sharing a plan:** `wait_for_stopped_slots: 'resource-group/app-name ...'` makes a deploy wait until the staging slot of each listed app is stopped, so that it does not start its own slot while another deploy of the same App Service plan is running. After 30 min it deploys anyway, with a warning. The wait is one-way (the listed apps do not wait for this one), so list the apps whose deploys stop their slot when they are done. The deploy identity needs the `Reader` role on the staging slot of each listed app, nothing more.

**Roll back:** same call with `rollback: true` and no `image_uri`. `version` is then the version the slot must hold (the one that was in production before the last deploy); the run refuses anything else.

---

### `container-app-deploy.yml`
**Used by:** humind-scheduler-service, humind-helpcenter, humind-chat-service (pre-production)

Deploy a Docker image to an Azure App Service in place: new image on the live app, then restart. Every instance of the region stops at once during the restart; use `container-slot-deploy.yml` when the app has a staging slot.

---

### `blob-deploy.yml`
**Used by:** humind-B2B, humind-merchant-embed, humind-widgets

Deploy static files to Azure Blob Storage with CDN cache purge.

```yaml
uses: Castieldan/humind-workflows/.github/workflows/blob-deploy.yml@main
with:
  storage_account_name: 'mystorageaccount'
  artifact_name: 'build-output-prod'
  front_door_resource_group: 'my-resource-group'
  front_door_profile: 'afd-humind-prod'
  front_door_endpoint: 'fde-humind-b2b-prod'
  environment_name: 'production'
  # Optional features (all default to false):
  enable_cache_control: true    # Add Cache-Control headers per file type
  enable_validation: true       # Check for 0-byte files after upload
  enable_cleanup: true          # Remove stale files from previous deploys
  has_i18n: true                # Override i18n file cache headers
secrets: inherit
```

---

### `create-release.yml`
**Used by:** all Humind repositories

Create a versioned GitHub Release with deployment artifact attached.

```yaml
uses: Castieldan/humind-workflows/.github/workflows/create-release.yml@main
with:
  version: '20260223-a1b2c3d'
  artifact_name: 'node-app'        # Empty string for Docker-based deploys
  environment: 'production'         # or 'preprod' (marks as prerelease)
  docker_image: ''                  # Optional: Docker image URI for release notes
secrets: inherit
```

## Version Format

All deployments use the format `YYYYMMDD-<short-sha>` (e.g., `20260223-a1b2c3d`).

- **Date prefix:** Chronologically sortable
- **Short SHA:** Unique, traceable to exact commit
- **Tag format:** `v20260223-a1b2c3d`
