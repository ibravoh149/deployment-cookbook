# Apple: Sign in with Apple, and what the App Store asks for

Adding Sign in with Apple to an iPhone app whose server you run yourself, and the App Store requirements met along
the way. The app build itself is in [expo-eas/](../expo-eas/).

**Why Sign in with Apple at all:** an app that offers a third-party login (GitHub, Google, …) must also offer a
private one (App Store guideline 4.8), and Sign in with Apple is the usual choice. An app with accounts must also
let people delete their account in the app (5.1.1(v)), and for Sign in with Apple the server then tells Apple
(revokes the token).

## 1. Turn it on for the App ID (browser)

developer.apple.com → Certificates, Identifiers & Profiles → **Identifiers** → your app's App ID.

1. Tick **Sign In with Apple** → **Edit**: **Enable as a primary App ID**.
2. **Server-to-Server Notification Endpoint:** optional; leave it empty unless your server has an endpoint for
   Apple's messages (someone stops using Sign in with Apple for your app, deletes their Apple Account, or changes
   their relay email).
3. **Save** in the popup, then **Save** at the top right of the App ID page, and confirm.

Then the app needs a new build with a new provisioning profile: [expo-eas/ step 4](../expo-eas/#4-adding-a-capability-later-sign-in-with-apple-push-).

> **Snag: the wrong App ID.** With several apps on the account it's easy to edit another one. Check the
> identifier on the page ends in your bundle id.

## 2. A key for the server (browser)

The server needs a key to talk to Apple (to revoke a sign-in). Checking a sign-in needs no key.

1. **Keys → +**. Name it "<app> Sign in with Apple", tick **Sign in with Apple** → **Configure** → your App ID as
   the primary App ID → **Save** → **Continue** → **Register** → **Download**. It downloads only once.
2. Note the **Key ID** (10 characters, in the file name) and your **Team ID** (top right).
3. Keep the `.p8` with your other secrets, never in a repo or a chat:

```bash
mv ~/Downloads/AuthKey_<key-id>.p8 ~/.private/
```

> **Snag: your App ID isn't in the Configure list.** The list shows only App IDs with Sign in with Apple turned on
> and saved as a primary. Finish step 1 (both Saves), then reload.

## 3. Put the key on the server

A key file goes into `.env` as one line of base64, so no file has to be copied or mounted.

**Mac:** copy it to the clipboard:

```bash
base64 -i ~/.private/AuthKey_<key-id>.p8 | tr -d '\n' | pbcopy
```

**Server:**

```bash
ssh -i ~/.ssh/<name>_oracle ubuntu@api.<your-domain>
cd ~/<name>/deploy && nano .env
```

Add (names as your app reads them):

```
APPLE_TEAM_ID=<team-id>
APPLE_KEY_ID=<key-id>
APPLE_PRIVATE_KEY=<paste>
```

Save (**Ctrl+O**, Return, **Ctrl+X**) and restart the app so it reads the file again:

```bash
docker compose up -d backend
```

The app turns the base64 back into the key: `Buffer.from(value, "base64").toString("utf8")` in Node, then
`crypto.createPrivateKey(…)`.

**Check it without printing it** (server):

```bash
docker compose exec -T backend node -e '
const k = Buffer.from(process.env.APPLE_PRIVATE_KEY || "", "base64").toString();
let ok = false; try { require("crypto").createPrivateKey(k); ok = true } catch {}
console.log("team:", !!process.env.APPLE_TEAM_ID, "key id:", process.env.APPLE_KEY_ID, "key loads:", ok)'
```

> **Snag: `docker compose restart` doesn't reread `.env`.** `up -d <service>` recreates the container with the
> new values.

## 4. Test on the phone

1. Link Sign in with Apple to an existing account, then remove it. Removing it is what uses the key.
2. Sign out, sign in with Apple as a new account, then delete that account from the app.

> **Snag: signing in with Apple after removing the link creates a new, empty account,** because Apple's id is no
> longer tied to the old one. Link it again first if you want it on the real account.

## 5. What the App Store asks for

| Requirement | Where |
|---|---|
| Privacy policy URL, and a support URL | App Store Connect → App Information. The pages must be live first. |
| Account deletion inside the app | The app itself (5.1.1(v)) |
| Encryption (export compliance) | `ITSAppUsesNonExemptEncryption` in `app.json` → `ios.infoPlist`. `false` if the app uses only https; `true` if it adds its own standard encryption. Then answer the questions in App Store Connect. |
| France, with your own encryption | A declaration to ANSSI first, or leave France out under Pricing and Availability |
| App Privacy ("nutrition labels") | App Store Connect → App Privacy: what data leaves the phone and why |
| A way for the reviewer to try the app | Review notes: a demo account, or a video if the app needs other hardware |

The App Store submission itself gets its own steps here once it has been done for real.
