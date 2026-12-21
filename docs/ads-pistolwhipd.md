# 📱 Ads Pistolwhip'd — persona test mission

The Android app has no launcher screen. Its only control is the **Mute Ads** Quick Settings tile. The Phase 1 test flow is defined in [ads-pistolwhipd-phase1.md](../briefs/ads-pistolwhipd-phase1.md).

## Current setup status

The tester repository's workflow is present, but the current `results_public.pem` is still the upstream template key. The repo's Actions history has no test runs. Do not start a run until the one-time setup below has been completed; otherwise the workflow intentionally fails closed or cannot produce decryptable evidence.

## One-time setup

Follow the upstream [setup instructions](https://github.com/pierridotite/mobile-agent-testers#quick-start) by running `./setup.sh` in an authenticated shell. It creates the private key locally, commits only the public key, and configures:
- `ARTIFACT_PASSPHRASE`
- either `CLAUDE_CODE_OAUTH_TOKEN` or `ANTHROPIC_API_KEY`

Keep the private key locally and do not commit or share it. The default upstream public key cannot be used because its private key belongs to the upstream maintainer.

## Run this app

From this tester repository:

```bash
gh workflow run agent-testers.yml \
  -f source_repo=pistolwhip-justin/Ads-Pistolwhip-d \
  -f ref=main \
  -f app_dir=. \
  -f app_id=com.pistolwhip.ads \
  -f framework=native \
  -f android_personas=anna,malik \
  -f ios_personas=none \
  -f brief=briefs/ads-pistolwhipd-phase1.md
```

Then collect with `bash scripts/collect.sh RUN_ID`. Review every report and screenshot. The persona workflow checks the special-access handoff and Quick Settings interaction; it cannot prove real ad audio mute/restore without a suitable media-session fixture and observed audio output.

Confirmed findings should become issues in [Ads Pistolwhip'd](https://github.com/pistolwhip-justin/Ads-Pistolwhip-d/issues), with links to the run and screenshots. Agent reports are leads, not automatically confirmed defects.
