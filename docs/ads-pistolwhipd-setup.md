# Ads Pistolwhip'd — Android persona test setup

The app has no launcher activity: its interface is the **Mute Ads** Quick Settings Tile. Use the dedicated [Phase 1 test brief](../briefs/ads-pistolwhipd-phase1.md).

## One-time tester setup

This repository was copied from `pierridotite/mobile-agent-testers`. Before the first run, complete the upstream setup procedure in this repository:

1. Run `./setup.sh` in a shell with GitHub CLI (`gh`) authenticated to the `pistolwhip-justin/mobile-agent-testers-Pistolwhip-d` repository.
2. The script creates a private RSA key locally, writes its public half to `results_public.pem`, configures the `ARTIFACT_PASSPHRASE` Actions secret, and prompts for either `CLAUDE_CODE_OAUTH_TOKEN` or `ANTHROPIC_API_KEY`.
3. Keep the private key at the path printed by the script. Never commit it or send it to GitHub.
4. Confirm the script committed the newly generated `results_public.pem` and that its SHA-256 no longer matches the upstream template key.
5. Run the demo workflow once and verify that encrypted results can be collected and decrypted locally before testing a real project.

The setup script is intentionally not run by a GitHub Action: the private key must remain under the owner's control. Do not use the upstream template public key for this repository; the matching private key belongs to the upstream maintainer.

## Run the Ads Pistolwhip'd Phase 1 personas

After setup, run from this repository:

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

The workflow builds the app from the selected committed source, installs it on separate Android emulators, and runs one persona per emulator. The brief directs testers through Quick Settings, the special-access permission handoff, and tile enable/disable state.

## Collect and review evidence

```bash
bash scripts/collect.sh RUN_ID
```

Review `runs/RUN_ID/SUMMARY.md`, every persona report, and the referenced screenshots. A model finding is not automatically a confirmed bug. Reproduce or otherwise confirm it before creating a project issue. For confirmed findings, create a GitHub issue in `pistolwhip-justin/Ads-Pistolwhip-d` and link the test run and evidence.

## Limits for this app

The emulator persona workflow can validate system UI navigation, permission access state, tile visibility/state, and common user flows. It cannot prove that real advertisement audio is muted unless the run provides a media-session fixture or real ad source with the required metadata and observes audio output. Keep mute/restore as a separate device/integration acceptance item; never infer it passed from a lit tile.
