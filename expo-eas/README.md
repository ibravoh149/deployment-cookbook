# Expo EAS: phone builds and over-the-air updates

Building an Expo (React Native) app in Expo's cloud for iPhone and Android, installing it on your own phones, and
then shipping JavaScript changes to them without a new build.

**Cost:** EAS's free plan includes a monthly number of builds (iOS builds use more of it) and update traffic. An
Apple Developer account is $99 a year; Google Play is $25 once.

**You need:** an Expo account, the app in a git repo, Node on your Mac, and for iPhone an Apple Developer account.

## 1. The build profiles

`eas.json` in the app's folder. Two profiles cover most needs:

```json
{
  "cli": { "appVersionSource": "remote" },
  "build": {
    "preview": { "distribution": "internal", "android": { "buildType": "apk" }, "channel": "preview" },
    "production": { "autoIncrement": true, "channel": "production" }
  }
}
```

- **preview:** installs straight onto your own phones from a link (iPhone: "ad hoc", only registered devices).
- **production:** for the App Store and Google Play.
- **channel:** which over-the-air updates the build listens to (step 5).

In `app.json`, let EAS work out when a build can take an update:

```json
"runtimeVersion": { "policy": "fingerprint" }
```

## 2. Let EAS talk to Apple with an API key (Mac)

EAS needs Apple to make certificates and provisioning profiles. Signing in with your Apple ID and password is the
default, but an **App Store Connect API key** is more reliable.

1. App Store Connect → **Users and Access → Integrations → App Store Connect API** → **Team Keys → +**. Name it
   "EAS", role **Admin** (lower roles can't make certificates or profiles). Download the `.p8` (only once).
2. Note the **Key ID** (in the file name) and the **Issuer ID** (above the list of keys).
3. Keep the file out of the repo, e.g. in a hidden folder:

```bash
mkdir -p ~/.private && mv ~/Downloads/AuthKey_<key-id>.p8 ~/.private/
```

4. Before each iOS build or credentials command, in the same terminal:

```bash
export EXPO_ASC_API_KEY_PATH=~/.private/AuthKey_<key-id>.p8 EXPO_ASC_KEY_ID=<key-id> \
  EXPO_ASC_ISSUER_ID=<issuer-id> EXPO_APPLE_TEAM_ID=<team-id> EXPO_APPLE_TEAM_TYPE=INDIVIDUAL
```

(`COMPANY_OR_ORGANIZATION` instead of `INDIVIDUAL` for a company account. The Team ID is top right on
developer.apple.com.)

> **Snag: the Apple ID login fails** with an SRP or "authentication" error in eas-cli (seen December 2026), so
> the build never starts. The API key avoids it.

> **Snag: a hidden folder isn't in Finder.** `~/.private` starts with a dot. In Finder, **Cmd+Shift+G** and type
> the path, or **Cmd+Shift+.** to show hidden folders.

## 3. Build and install (Mac)

Register each iPhone once (it opens a page to install a profile on the phone):

```bash
npx eas-cli@latest device:create
```

Then build:

```bash
cd <app-folder>
npx eas-cli@latest build -p ios --profile preview      # or -p android, or -p all
```

When it's done, open the build's page on the phone and tap **Install**. `npx eas-cli@latest build:list` shows
recent builds and their errors.

> **Snag: `--non-interactive` never contacts Apple.** It reuses the certificate and profiles stored on EAS. Fine
> for a repeat build, but a profile that's out of date (step 4) isn't fixed and the build fails at signing.

## 4. Adding a capability later (Sign in with Apple, push, …)

A capability (in `app.json`, e.g. `"usesAppleSignIn": true`) must be in the App ID **and** in the provisioning
profile. A profile made before it was added doesn't have it.

1. developer.apple.com → **Identifiers** → your App ID → tick the capability → **Save** at the top of the page,
   and confirm. (Its own popup has a Save too; the page's Save is the one that keeps it.)
2. Delete the old profile from EAS:

```bash
npx eas-cli@latest credentials -p ios
```

   → the profile (e.g. preview) → **Build Credentials** → **Provisioning Profile: Delete one from your project**
   → the app's main target (not an extension).

3. Build again, **interactively**. At "Would you like to reuse the profile?" answer **No, let me choose devices
   again**, and tick your devices. A new profile is made with the capability.

> **Snag: "Provisioning profile … doesn't include the Sign In with Apple capability"** at the end of the build.
> The profile is older than the capability: steps 1 to 3.

> **Snag: "Skipping capability identifier syncing because the current Apple authentication session is not using
> Cookies".** With an API key, EAS can't tick capabilities for you. Harmless once step 1 is done by hand.

> **Snag: reusing the profile.** Answering **Yes** at the reuse question can pick up the old profile again.

> **Snag: Apple's emails name the app after the App ID's Description,** which EAS sets to the project's name
> (e.g. an old working name). Change it: Identifiers → the App ID → **Description** → Save.

## 5. Over-the-air updates

JavaScript and images can reach installed builds without a new build:

```bash
npx eas-cli@latest update --channel preview --environment preview --non-interactive --message "<what changed>"
```

The app picks it up the next time it's opened (`"checkAutomatically": "ON_LOAD"` under `updates` in `app.json`).

**What needs a new build instead:** a new native module, a change to `app.json` plugins, permissions or
capabilities. With `runtimeVersion: fingerprint`, such a change gives the code a new **runtime**, and updates
only go to builds with the same runtime. EAS prints each update's runtime; `build:view <id> --json` shows a
build's (`runtime.version`).

> **Snag: an update that never arrives.** The update's runtime differs from the build on the phone, usually
> because a native change was committed since that build. Either make a new build, or publish from the commit the
> build was made from, with the new JavaScript on top:

```bash
git worktree add ../ota <commit-of-the-installed-build>
cd ../ota && git cherry-pick -n <app-commit> <app-commit>      # only JavaScript changes
pnpm install && npx eas-cli@latest update --channel preview --environment preview --non-interactive --message "…"
cd - && git worktree remove --force ../ota
```

Keep doing it for each update until every phone has a newer build. If the app shows a "what's new" list, rebuild
it from the old commit's list plus the new entries, so nothing from the newer native build is announced.

> **Snag: a `.env` with a development server address** (`EXPO_PUBLIC_…`) is baked into the update and sends every
> phone to your computer. Check before publishing.
