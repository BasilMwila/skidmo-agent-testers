# Skidmo agent testers

AI testers (Claude Code agents) that use the Skidmo app on Android emulators and
iOS Simulators and write bug reports with screenshots. Built on
[mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers).

This repo is public so GitHub's runners are free (macOS included). The app code
stays private: it is cloned with a read-only token, and every report is encrypted
before it leaves the runner.

## One-time setup

1. **Read-only token for the app repo.** GitHub → Settings → Developer settings →
   Fine-grained tokens → Generate. Repository access: only
   `BasilMwila/frontend_flutter_skidmo`. Permissions: Contents → Read-only.
   Then: `gh secret set SOURCE_REPO_TOKEN -R BasilMwila/skidmo-agent-testers`
2. **Keys and Claude token.** In this folder: `.\setup.ps1`. It makes the key pair
   that encrypts reports, sets the secrets, and asks for a Claude token
   (`claude setup-token`, uses your Claude subscription) or an API key.

## Run

```
gh workflow run agent-testers.yml -R BasilMwila/skidmo-agent-testers `
  -f source_repo=BasilMwila/frontend_flutter_skidmo -f app_dir=. -f framework=flutter `
  -f app_id=net.skidmo.skidmo -f brief=briefs/skidmo.md `
  -f android_personas=chanda,mwape -f ios_personas=natasha
```

About 20–40 minutes, roughly $0.30–0.60 per phone. Then:

```
bash scripts/collect.sh <run id>     # decrypts into runs/<id>/, writes SUMMARY.md
python scripts/dashboard.py runs/<id> # map of every screen, opens locally
```

Other runs:
- A branch before merging: add `-f ref=<branch>`.
- A bug report: `-f bug_report="Open a lodge with rooms, tap Reserve: it loops back"`.
- Every Skidmo tester: `-f android_personas=chanda,mwape -f ios_personas=natasha,james`.
- Cheaper: `-f model=haiku` (weaker at reading screenshots).

## Skidmo testers (personas.json)

| Id | Phone | Who |
|---|---|---|
| chanda | Nexus 5, Android 11, flaky data | Student in Lusaka, K600 a night |
| mwape | Pixel 7, 200% font | Civil servant, work trip to Livingstone |
| natasha | iPhone SE, dark mode | Plans weekends with friends (Skids) |
| james | iPad Air | First-time visitor from the UK |

## Safety

The app only talks to the live backend (`mobile-api.skidmo.net`), so the brief keeps
every tester a signed-out guest: no accounts, no bookings, no payments, no messages.
To test signed-in flows (Reserve, payouts, Skids pools), first add a staging backend
or a pre-verified test account with no payout method, then write a brief for it.
