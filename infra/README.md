# Manual infrastructure steps

Settings that live outside the repo and can't be expressed as code. Recreate them in this order on a new setup.

## Vercel deployment protection bypass (smoke tests)

The `Smoke` workflow (`.github/workflows/smoke.yml`) runs Playwright against every Vercel deployment. Preview deployments are behind Vercel Deployment Protection, so without a bypass secret the tests get `401` and fail.

The code side is already wired: `e2e/fixtures.ts` sends `x-vercel-protection-bypass` to the deployment origin only, and `playwright.config.ts` turns traces off whenever the secret is present so it never ends up in an artifact.

1. **Vercel:** open the `proto-2` project, go to **Settings → Deployment Protection → Protection Bypass for Automation**, and generate a secret. If one already exists, reuse it.
2. **GitHub:** store it as a repository secret. The command prompts for the value, so it never lands in shell history:

   ```bash
   gh secret set VERCEL_AUTOMATION_BYPASS_SECRET -R jgreazel/proto-2
   ```

3. **Verify:** re-run a failed `Smoke` run (`gh run rerun <run-id> -R jgreazel/proto-2`) or push to any PR branch. The landing-page test should pass on the preview URL.

Rotating: regenerate in Vercel, then repeat step 2.

## Smoke test account (optional)

The signed-in smoke test only runs on preview deployments, against dev Clerk and the dev database. It is skipped unless both secrets exist:

```bash
gh secret set E2E_USERNAME -R jgreazel/proto-2
gh secret set E2E_PASSWORD -R jgreazel/proto-2
```

Use a dedicated test user in the **development** Clerk instance. Never use a real staff account.
