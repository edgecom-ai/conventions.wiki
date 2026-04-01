# Portal Preview Environments

## Overview

Preview environments are isolated portal deployments running inside the `staging` namespace. Each preview has its own URL and gets its own build — but all API calls go to the shared `staging` backend.

| Environment | Branch      | URL                                          | Namespace |
|-------------|-------------|----------------------------------------------|-----------|
| staging     | `stage`     | https://portal.edgecomenergy.net             | staging   |
| feat1       | `env/feat1` | https://portal.feat1.v2.edgecomenergy.net    | staging   |
| feat2       | `env/feat2` | https://portal.feat2.v2.edgecomenergy.net    | staging   |

## How to deploy

Check out the branch for your preview environment and push your changes:
```bash
# For feat1
git checkout env/feat1
git add .
git commit -m "your message"
git push origin env/feat1

# For feat2
git checkout env/feat2
git add .
git commit -m "your message"
git push origin env/feat2
```

The GitHub Actions workflow (`.github/workflows/env-deploy.yml`) will:
1. Build a Docker image tagged `preview-<env>-<git-sha>`
2. Push it to Artifact Registry
3. Update `portal-feat1` or `portal-feat2` deployment via `kubectl set image`
4. Restart the deployment to pick up the new image

## Image tagging

Each push produces a uniquely tagged image: `portal:preview-feat1-<sha>`. This is completely separate from the `latest` tag used by `staging`, so preview builds never affect the main staging environment.

## Keeping your branch up to date

Preview branches do not auto-sync from `stage`. Merge manually when you need the latest staging code:
```bash
git checkout env/feat1
git merge stage
git push origin env/feat1
```

Or rebase for a clean history:
```bash
git rebase stage
git push origin env/feat1 --force-with-lease
```

## URLs

- feat1 → https://portal.feat1.v2.edgecomenergy.net
- feat2 → https://portal.feat2.v2.edgecomenergy.net