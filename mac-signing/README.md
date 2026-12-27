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

> **Snag: reusing a request.** Use a fresh request for each certificate. It costs nothing, and each certificate
> then has its own private key.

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
**+**: a name like "notarise"; **Developer** access is enough.

> **Snag: no "+" or no Team Keys.** The very first time, only the **Account Holder** can turn the API on
> (Integrations → **Request Access**, then accept the terms). After that, only an Admin or the Account Holder can
> make Team Keys.

**Download** the `.p8` (only once), and note the **Key ID** and the **Issuer ID** (top of the page).

```bash
mv ~/Downloads/AuthKey_<key-id>.p8 ~/.private/ && chmod 600 ~/.private/AuthKey_<key-id>.p8
xcrun notarytool store-credentials <profile-name> \
  --key ~/.private/AuthKey_<key-id>.p8 --key-id <key-id> --issuer <issuer-id>
```

It says **Credentials saved to Keychain**. From now on, scripts name only `<profile-name>`; the key stays out of
them.

Then tidy up: move the `.p8` into your password manager and delete it from the Mac (you only need it again on a new
Mac or for CI), and delete the `.certSigningRequest` and `.cer` files from step 1 and 2.

> **If the key leaks**, revoke it on the same page at once: a Developer key can also upload builds and manage
> TestFlight, not just notarise.

## 5. Sign, build, notarise, staple (Mac)

```bash
set -e
APP="$(security find-identity -v -p codesigning | awk '/Developer ID Application/ {print $2; exit}')"
INST="$(security find-identity -v -p basic | awk '/Developer ID Installer/ {print $2; exit}')"
[ -n "$APP" ] && [ -n "$INST" ] || { echo "Developer ID certificate not found in the keychain"; exit 1; }

# Every program inside: hardened runtime, timestamp. Innermost first (native .node / .dylib files and helper
# programs), the main binary last. One file at a time; don't use --deep.
codesign --force --timestamp --options runtime --sign "$APP" <payload>/lib/<native>.node
codesign --force --timestamp --options runtime --sign "$APP" <payload>/bin/<program>

pkgbuild --root <payload> --identifier <com.you.tool> --version <version> --install-location <path> component.pkg
productbuild --package component.pkg --sign "$INST" --timestamp <Tool>-<version>.pkg

# --wait can end with status "Invalid" and still exit 0: check the status yourself.
xcrun notarytool submit <Tool>-<version>.pkg --keychain-profile <profile-name> --wait \
  --output-format json > notary.json || true
status="$(plutil -extract status raw notary.json 2>/dev/null || echo unknown)"
if [ "$status" != Accepted ]; then
  echo "notarisation: $status"
  id="$(plutil -extract id raw notary.json 2>/dev/null || true)"
  [ -z "$id" ] || xcrun notarytool log "$id" --keychain-profile <profile-name>
  exit 1
fi
xcrun stapler staple <Tool>-<version>.pkg
```

That's the short route: `productbuild --package` makes a plain installer and signs it in one go.
`productsign --sign "$INST" unsigned.pkg signed.pkg` is the other way to do the signing step, on a package built
unsigned.

**Your own installer screens** (a title, a minimum macOS, a per-user install) need a `Distribution.xml`. Have
productbuild write one, edit it, then build with it:

```bash
productbuild --synthesize --package component.pkg Distribution.xml
# edit: <title>, <allowed-os-versions><os-version min="<12.0>"/></allowed-os-versions>,
# hostArchitectures="arm64,x86_64" on <options>, and for a per-user install (into the user's home, no admin
# password): <domains enable_currentUserHome="true" enable_localSystem="false" enable_anywhere="false"/>
# (then pkgbuild's --install-location is inside the user's home: /.tool installs to ~/.tool)
productbuild --distribution Distribution.xml --package-path . --sign "$INST" --timestamp <Tool>-<version>.pkg
```

Sign by the certificate's **SHA-1** (what `find-identity` prints first), not its name: after a renewal the old and
the new certificate have the same name, and codesign refuses to choose.

The first time it signs, macOS asks whether codesign may use your key. Click **Allow** (it asks again for each
file and each build). **Always Allow** stops the questions, but then any program running as you can use codesign to
sign with your Developer ID without asking, so malware could sign itself as you.

The safer setup for frequent builds: a separate signing keychain with its own password, unlocked only while you
build.

```bash
security create-keychain signing.keychain     # once; it asks for a password (not in your shell history)
security import ~/.private/developer-id.p12 -k signing.keychain -T /usr/bin/codesign -T /usr/bin/productbuild
security list-keychains -d user -s signing.keychain login.keychain   # once, so codesign finds it

# in the build script:
security unlock-keychain signing.keychain        # asks for its password
trap 'security lock-keychain signing.keychain' EXIT
```

While it's unlocked, any program running as you can still sign silently (the `-T` lines), the same as Always
Allow, but only for the length of the build.

Then delete the two certificates from the login keychain, so only the signing keychain holds the keys.

> **Snag: notarisation refuses a program you didn't build.** Node.js, for example, comes signed by its own team
> with a debugging entitlement (`get-task-allow`) that notarisation rejects. Re-sign it yourself with only the
> entitlements it needs (for Node: `com.apple.security.cs.allow-jit` and
> `com.apple.security.cs.allow-unsigned-executable-memory`), using `--entitlements <file>.plist`.

> **Snag: a helper program you forgot.** Under the hardened runtime, an unsigned helper (a small executable some
> native modules start) fails at run time, not at build time. Sign every Mach-O file: `file -b <f>` says `Mach-O`.

> **Snag: "Invalid" from Apple.** The script above prints `notarytool log`, which says which file and why. Run it
> yourself with `xcrun notarytool log <submission-id> --keychain-profile <profile-name>`.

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

> **Snag: codesign hangs in CI.** It's waiting for the "may codesign use your key?" dialog, which nobody can click.
> The whole keychain setup, in order:
>
> ```bash
> security create-keychain -p "<keychain-password>" <ci>.keychain
> security unlock-keychain -p "<keychain-password>" <ci>.keychain
> security set-keychain-settings -t 3600 <ci>.keychain     # doesn't lock again in the middle of the run
> security import developer-id.p12 -k <ci>.keychain -P "<p12-password>" -T /usr/bin/codesign -T /usr/bin/productbuild
> security set-key-partition-list -S apple-tool:,apple:,codesign: -s -k "<keychain-password>" <ci>.keychain
> security list-keychains -d user -s <ci>.keychain login.keychain
> ```
>
> The last two lines are the ones that stop the hang.

In CI: make the keychain password random for each run (`openssl rand -base64 24`), delete the decoded `.p12` and
`.p8` files right after import, and let signing run only on release tags or in a protected environment, never on
pull requests from forks.

In CI, notarytool takes the key directly instead of a saved profile:
`xcrun notarytool submit <Tool>-<version>.pkg --key <AuthKey>.p8 --key-id <key-id> --issuer <issuer-id> --wait`.
The status check from step 5 applies there too ("Invalid" can exit 0). And delete the keychain in a step that always
runs, even after a failure (`if: always()`): `security delete-keychain <ci>.keychain`.
