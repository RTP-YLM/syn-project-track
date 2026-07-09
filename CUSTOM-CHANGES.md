# Custom Changes vs. upstream (makeplane/plane)

Branch: `custom/th-deepseek`
Base: upstream `preview` @ `4fc79a2` ("fix(security): block bot user logins (#9368)")
Tag: `v1-th-deepseek-20260709` — matches deployed images `myplane/plane-backend:th-v2` / `myplane/plane-frontend:th-v2` on 192.168.10.216

## Update workflow (when mainstream releases a new version)

```
git fetch origin --tags
git checkout custom/th-deepseek
git rebase origin/preview          # or a specific upstream release tag
# resolve conflicts if any (most likely in external/base.py or asset/v2.py)
```

Then rebuild images (`th-v3`, `th-v4`, ...) and redeploy via
`docker compose --env-file plane.env up -d` as before. Re-tag the branch
with the new date after a successful rebase + rebuild.

## Commits

### 1. `7aa48da` — feat(i18n): add Thai (th) language support
**Date:** 2026-07-09 (originally applied ~2026-07-08 during initial deployment)
**Files:**
- `packages/i18n/src/constants/language.ts` — added `th` to `SUPPORTED_LANGUAGES`
- `packages/i18n/src/types/language.ts` — added `"th"` to `TLanguage` type
- `packages/i18n/src/locales/th/*.json` (28 new files) — full Thai translation set

### 2. `22cfb6f` — feat(web): add Noto Sans Thai font for correct Thai rendering
**Date:** 2026-07-09
**Files:**
- `pnpm-workspace.yaml` — added `@fontsource-variable/noto-sans-thai` to catalog
- `apps/web/package.json` — added the font dependency
- `apps/web/app/root.tsx` — imports the font
- `packages/tailwind-config/variables.css` — font-family fallback includes Thai font

### 3. `088bfef` — feat(api): add DeepSeek LLM provider
**Date:** 2026-07-09
**Files:**
- `apps/api/plane/app/views/external/base.py` — added `DeepSeekProvider` (OpenAI-compatible
  API, `base_url=https://api.deepseek.com`), registered under `SUPPORTED_PROVIDERS["deepseek"]`,
  and threaded `base_url` through `get_llm_response`.

Note: users must enter their own DeepSeek API key via the god-mode UI; the key is never
requested or stored by the assistant.

### 4. `ea7d517` — fix(api): allow bulk-link of not-yet-linked PROJECT_COVER assets
**Date:** 2026-07-09
**Files:**
- `apps/api/plane/app/views/asset/v2.py`

**Bug (pre-existing in upstream, not caused by the changes above):** creating a new project
with a locally-uploaded cover image produced a 404 ("The requested asset could not be found.")
even though the project was created successfully.

**Root cause:** the cover image is uploaded via `WorkspaceFileAssetEndpoint.post` *before* the
project exists (`entity_identifier=""`), so the resulting `FileAsset` row is saved with
`project_id=NULL`. The follow-up link call (`ProjectBulkAssetEndpoint.post`, the `.../bulk/`
endpoint) filtered strictly on `project_id=project_id`, excluding the still-unlinked asset.

**Fix:** relaxed the query to `Q(project_id=project_id) | Q(project_id__isnull=True)`,
preserving the original IDOR protection for assets already linked to a project while allowing
the initial link to succeed.

Verified via: HTTP 200 on redeploy, clean api logs, and a direct Django-shell simulation of the
exact bug scenario against the fixed query.

## Deploying this version elsewhere

The built images (`myplane/plane-backend:th-v2`, `myplane/plane-frontend:th-v2`) are
self-contained — the fixes above are baked in, no dependency on the 192.168.10.216 host itself.

```
docker save myplane/plane-backend:th-v2 myplane/plane-frontend:th-v2 -o plane-th-v2.tar
# copy tar + docker-compose.yaml + plane.env to the target host
docker load -i plane-th-v2.tar
```

Before starting, update host-specific values in `plane.env` (e.g. `APP_DOMAIN`, `WEB_URL`,
DB/MinIO credentials) to match the target machine, then:

```
docker compose --env-file plane.env up -d
```
