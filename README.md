# AAPSClient for iPhone – build without a Mac

[🇵🇱 Wersja polska](README.pl.md)

This guide shows how to build **AAPSClient** (the AAPS 4 app for following and remotely
controlling a loop) for your own iPhone. The build runs in GitHub Actions and the app lands in
your own TestFlight. No Mac is needed.

> **Unofficial.** The AAPS developers did not make this and do not support it. Do not report
> problems with this build method to them. You build the official AAPS code with no changes to
> how the app works, but installing and using it is your own responsibility. Official AAPSClient
> page: [AAPS documentation](https://androidaps.readthedocs.io/en/latest/RemoteFeatures/AapsClient.html).

## What you need

- A **paid Apple Developer account** (Apple Developer Program). A free Apple account is not enough.
- A **GitHub account** (free).
- **AAPS 4** on the looping phone. AAPSClient must be the same version as AAPS.
- **Nightscout** with websockets enabled, as for AAPSClient on Android.
- About an hour for the first setup. Every later build is one click and 40–60 minutes of waiting.

Building in GitHub Actions is free, because your fork is public.

> **Already building Trio, Loop or iAPS in the browser?** You already have a `Match-Secrets`
> repository and all six secrets under the same names. Skip steps 3–5 and use the same values
> in step 6.

## Step 1. Fork the official AAPS

1. Open https://github.com/nightscout/AndroidAPS and click **Fork**.
2. Leave "Copy the master branch only" ticked and click **Create fork**.

If this account already has a fork of AndroidAPS (for example for building AAPS for Android),
use it. GitHub allows one fork of a repository per account.

## Step 2. Add the workflow file

1. In your fork, click **Add file → Create new file**.
2. As the name, type exactly: `.github/workflows/aapsclient-ios-fork.yml`
3. Open [`aapsclient-ios-fork.yml`](aapsclient-ios-fork.yml) in this repository, click
   **Copy raw file** and paste all of it into the editor.
4. Click **Commit changes… → Commit changes** (to `master`).

That is the only change in the fork. You do not edit anything else in the AAPS code.

## Step 3. Certificate repository: `Match-Secrets`

The workflow keeps the encrypted signing certificate and profile here.

1. On GitHub, click **+ → New repository**.
2. Name: `Match-Secrets`. Select **Private**. Add nothing else.
3. Click **Create repository**.

## Step 4. GitHub token (`GH_PAT`)

It lets the workflow store certificates in `Match-Secrets`.

1. GitHub → your picture → **Settings → Developer settings → Personal access tokens →
   Tokens (classic) → Generate new token (classic)**.
2. Note: e.g. `AAPSClient build`. Expiration: **No expiration**, or the build stops working when
   it expires.
3. Tick the **repo** and **workflow** scopes.
4. Click **Generate token** and copy the token (`ghp_…`) now. GitHub shows it only once.

## Step 5. Values from your Apple account

**Team ID (`TEAMID`):** https://developer.apple.com/account → **Membership details** → Team ID
(10 characters, e.g. `A1B2C3D4E5`).

**App Store Connect API key** (`FASTLANE_KEY_ID`, `FASTLANE_ISSUER_ID`, `FASTLANE_KEY`):

1. https://appstoreconnect.apple.com → **Users and Access → Integrations → App Store Connect API**.
   The first time, the account holder has to click **Request Access**.
2. Under **Team Keys**, click **+**. Name: e.g. `FastLane API Key`, access: **App Manager**
   (or Admin). Click **Generate**.
3. Copy the **Issuer ID** (above the table) → `FASTLANE_ISSUER_ID`.
4. Copy the new key's **Key ID** → `FASTLANE_KEY_ID`.
5. Click **Download** to get `AuthKey_XXXXXXXXXX.p8`. Apple lets you download it only once, so
   keep it safe. Open it in a text editor and copy **all** of it, including the
   `-----BEGIN PRIVATE KEY-----` and `-----END PRIVATE KEY-----` lines → `FASTLANE_KEY`.

**Match password (`MATCH_PASSWORD`):** make up any password and write it down. It encrypts the
certificates in `Match-Secrets`. Always use the same one afterwards.

## Step 6. Secrets in the fork

In your fork: **Settings → Secrets and variables → Actions → Secrets tab →
New repository secret**. Add six secrets with exactly these names:

| Name | Value |
|---|---|
| `TEAMID` | Team ID from step 5 |
| `FASTLANE_ISSUER_ID` | Issuer ID from step 5 |
| `FASTLANE_KEY_ID` | Key ID from step 5 |
| `FASTLANE_KEY` | the whole `.p8` file from step 5 |
| `GH_PAT` | token from step 4 |
| `MATCH_PASSWORD` | password from step 5 |

**No variables are needed.** The only optional one is `MATCH_REPO`: set it only if your
certificate repository is not `<your account>/Match-Secrets` (value as `account/name`).

## Step 7. First run and the app in App Store Connect

1. In your fork, open the **Actions** tab. If GitHub asks, click **I understand my workflows,
   go ahead and enable them**.
2. On the left, choose **AAPSClient iOS - build to TestFlight (fork)** → **Run workflow** →
   branch `master` → **Run workflow**.
3. The first run **stops with an error** after a few minutes. That is expected: it registered the
   app identifier `org.nightscout.<TEAMID>.aapsclient`, but you have to create the app in App
   Store Connect yourself, because Apple does not allow that to be automated.
4. https://appstoreconnect.apple.com → **Apps → + → New App**:
   - Platforms: **iOS**
   - Name: anything, but unique in the whole App Store, e.g. `AAPSClient Smith`
   - Primary Language: any
   - Bundle ID: choose **`org.nightscout.<TEAMID>.aapsclient`**
   - SKU: any text, e.g. `aapsclient`
   - User Access: **Full Access**
   - Click **Create**.
5. Run the workflow again (point 2). Now it builds the app and uploads it to TestFlight
   (about 40–60 minutes).

## Step 8. TestFlight and installing

1. In App Store Connect, open your app → **TestFlight → Internal Testing → +**. Create a group
   (e.g. `Family`) and add yourself. Add other people in **Users and Access** first.
2. Turn on automatic distribution of new builds to that group.
3. On the iPhone, install **TestFlight** from the App Store and accept the email invitation.
4. The build appears in TestFlight 5–15 minutes after the workflow finishes. Install AAPSClient.
5. Pair AAPSClient with AAPS on the looping phone as the
   [AAPS documentation](https://androidaps.readthedocs.io/en/latest/RemoteFeatures/AapsClient.html)
   describes. The iPhone can scan the QR code with its camera.

## Updating to a new AAPS version

1. In your fork, click **Sync fork → Update branch**. The workflow file stays, because it does
   not change any AAPS code.
2. **Actions → Run workflow.**
3. Update AAPS on the looping phone to the same version.

**A TestFlight build is valid for 90 days.** Run the workflow again before then, even with no
new AAPS version.

## Important

- **iOS puts apps to sleep in the background.** AAPSClient alarms on an iPhone are not as
  reliable as on Android. Make sure important alarms also reach someone or something else
  (e.g. Nightscout, xDrip, Home Assistant).
- Crash reports go to the AAPS developers (Firebase Crashlytics), as in the official builds.
- AAPSClient only follows and controls. The loop still runs in AAPS on the Android phone.

## When something goes wrong

| Symptom | What to do |
|---|---|
| `Missing secrets: …` | A secret is missing or its name has a typo (step 6). The secrets must be in **this** fork. |
| `There is no app for org.nightscout.… in App Store Connect` | Create the app (step 7.4) and run again. |
| The job stays "Queued" and is cancelled after about 15 minutes | GitHub ran out of macOS machines. Start a **new** run with Run workflow, not "Re-run". |
| Error about the maximum number of certificates | Your Apple team already has too many distribution certificates. Revoke an unused one at developer.apple.com → Certificates, or point `MATCH_REPO` at the certificate repository you already use (e.g. for Trio). |
| Authentication error for `Match-Secrets` | `GH_PAT` expired or lacks the `repo` and `workflow` scopes (step 4). |
| `Unauthorized` / `401` from Apple | Check `FASTLANE_KEY_ID`, `FASTLANE_ISSUER_ID`, and that `FASTLANE_KEY` is the whole `.p8` file. |

## Licence

The workflow file is under AGPL-3.0, like AAPS, which it is based on. The guide and workflow were
prepared with the help of an AI assistant (Claude).
