# Mac signing: a Developer ID installer that opens without a warning

Making a Mac installer (`.pkg`) for a program you hand out outside the App Store, signed with your Developer ID and
notarised by Apple, so it opens with a double-click and no "can't be checked for malicious software" warning, even
offline.

You need a paid Apple Developer account. The certificates are good for five years and for any of your Mac programs.

## What you end up with

| What | Where | Used for |
|---|---|---|
| **Developer ID Application** certificate | your login keychain | signing every program inside the package |
| **Developer ID Installer** certificate | your login keychain | signing the package itself |
| An App Store Connect API key, saved as a notarytool profile | your login keychain | sending the package to Apple to notarise |
| A password-protected `.p12` backup of both certificates | `~/.private/`, and somewhere safe off the Mac | a new Mac, or CI |

## 1. A certificate request, one per certificate (Mac)

Keychain Access → menu **Keychain Access** → **Certificate Assistant** → **Request a Certificate From a Certificate
Authority…**

- **User Email Address:** yours. **Common Name:** your name (it shows in the certificate).
- **CA Email Address:** empty. Choose **Saved to disk**. Save it as `developer-id-app.certSigningRequest`.

Do it **again** for the second certificate (`developer-id-installer.certSigningRequest`).

> **Snag: Apple refuses the file.** A request can be used for one certificate only. Make a new one for the second.

## 2. Make the certificates (browser)

developer.apple.com → **Certificates, Identifiers & Profiles** → **Certificates** → **+**:

1. **Developer ID Application** → Continue → upload the first request → **Download** → double-click the `.cer`.
2. Again for **Developer ID Installer**, with the second request.

Double-clicking puts each one in your **login** keychain, next to the private key the request made.

> **Snag: Xcode says only the Account Holder can.** Xcode → Settings → Accounts → Manage Certificates can refuse
> Developer ID certificates even when you *are* the account holder. The website works.

> **Snag: you can't find them.** Keychain Access → **login** keychain (left) → **My Certificates** (tab at the top).
> Each one should have a ▸ with its private key under it. Without the key, it was imported on another Mac or into
> another keychain.

Check from a terminal:

```bash
security find-identity -v -p codesigning   # Developer ID Application: <Your Name> (<TEAM-ID>)
security find-identity -v -p basic         # … and Developer ID Installer
```

## 3. Back them up, now (Mac)

The private keys exist only in this Mac's keychain. Lose the Mac, and you make new certificates.

Keychain Access → My Certificates → select **both** (each with its key) → right-click → **Export 2 items…** →
format **Personal Information Exchange (.p12)** → a strong password (keep it in your password manager).

```bash
mkdir -p ~/.private && chmod 700 ~/.private
mv ~/Desktop/<file>.p12 ~/.private/developer-id.p12 && chmod 600 ~/.private/developer-id.p12
```

Keep a copy off the Mac too (your password manager can hold a file).

> **Snag: the keychain doesn't follow you.** iCloud Keychain syncs passwords, not these. On a new Mac, double-click
> the `.p12`, then redo step 4.

> **Snag: `~/.private` doesn't show in Finder.** Folders starting with a dot are hidden: press **⌘ ⇧ .** in a Finder
> window to show them.

## 4. A key for notarising (browser, then Mac)

appstoreconnect.apple.com → **Users and Access** → **Integrations** → **App Store Connect API** → **Team Keys** →
**+**. A name like "notarise"; **Developer** access is enough. **Download** the `.p8` (only once), and note the **Key
ID** and the **Issuer ID** (top of the page).

```bash
mv ~/Downloads/AuthKey_<key-id>.p8 ~/.private/ && chmod 600 ~/.private/AuthKey_<key-id>.p8
xcrun notarytool store-credentials <profile-name> \
  --key ~/.private/AuthKey_<key-id>.p8 --key-id <key-id> --issuer <issuer-id>
```

It says **Credentials saved to Keychain**. From now on, scripts name only `<profile-name>`; the key stays out of
them.

## 5. Sign, build, notarise, staple (Mac)

```bash
APP="$(security find-identity -v -p codesigning | awk '/Developer ID Application/ {print $2; exit}')"
INST="$(security find-identity -v -p basic | awk '/Developer ID Installer/ {print $2; exit}')"

# Every program inside (the main binary, helper programs, native .node / .dylib files): hardened runtime, timestamp.
codesign --force --timestamp --options runtime --sign "$APP" <payload>/bin/<program>

pkgbuild --root <payload> --identifier <com.you.tool> --version <version> --install-location <path> component.pkg
productbuild --distribution Distribution.xml --package-path . unsigned.pkg
productsign --sign "$INST" unsigned.pkg <Tool>-<version>.pkg

xcrun notarytool submit <Tool>-<version>.pkg --keychain-profile <profile-name> --wait
xcrun stapler staple <Tool>-<version>.pkg
```

Sign by the certificate's **SHA-1** (what `find-identity` prints first), not its name: after a renewal the old and
the new certificate have the same name, and codesign refuses to choose.

The first time it signs, macOS asks whether codesign may use your key: enter your Mac password and click
**Always Allow** (otherwise it asks for every file).

> **Snag: notarisation refuses a program you didn't build.** Node.js, for example, comes signed by its own team
> with a debugging entitlement (`get-task-allow`) that notarisation rejects. Re-sign it yourself with only the
> entitlements it needs (for Node: `com.apple.security.cs.allow-jit` and
> `com.apple.security.cs.allow-unsigned-executable-memory`), using `--entitlements <file>.plist`.

> **Snag: a helper program you forgot.** Under the hardened runtime, an unsigned helper (a small executable some
> native modules start) fails at run time, not at build time. Sign every Mach-O file: `file -b <f>` says `Mach-O`.

> **Snag: "Invalid" from Apple.** `xcrun notarytool log <submission-id> --keychain-profile <profile-name>` says which
> file and why.

> **Snag: the first notarisation takes ages.** A new Developer ID's first submission can take an hour or more
> (ours: about 1.5 h). Later ones take minutes.

## 6. Check it the way a stranger's Mac will

```bash
xcrun stapler validate <Tool>-<version>.pkg        # the ticket is attached (works offline)
pkgutil --check-signature <Tool>-<version>.pkg      # "Notarization: trusted", Developer ID Installer: <Your Name>
spctl --assess --type install -v <Tool>-<version>.pkg   # "accepted, source=Notarized Developer ID"
```

Make your build script **fail** when the first two don't pass, so an unstapled package can't be published by
accident.

The real test: copy the package to a Mac (or a fresh user account) that has never seen it, download it through a
browser, and double-click. It should open the installer with no warning.

## In CI later

A Mac runner (`macos-latest`) can do the same. Put the `.p12` (base64) and its password, and the `.p8` with its Key ID
and Issuer ID, in GitHub secrets. The job imports the `.p12` into a temporary keychain, signs and notarises, and
deletes the keychain at the end.
