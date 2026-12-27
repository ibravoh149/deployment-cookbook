# npm: publishing a command-line tool from GitHub Actions, without a token

Putting a command-line tool on npm (`npm install -g <package>`) and publishing each release from a GitHub Actions
workflow with npm's **trusted publishing**: npm trusts that one workflow's GitHub identity, so there's no npm token
to keep, leak or renew.

**Why not a token:** a token that can publish without two-factor authentication is exactly what attackers steal
from CI, and npm keeps restricting such tokens. Trusted publishing needs no secret at all.

## 1. An account (browser)

1. npmjs.com → **Sign up**. Signing in with GitHub works.
2. Turn on two-factor authentication (Account → Two-Factor Authentication). An authenticator app is fine.

## 2. Claim the name early (Mac)

A free name today may be gone at launch. Publish a tiny placeholder that only prints how to install the real thing:

```bash
mkdir /tmp/<package> && cd /tmp/<package>
cat > package.json <<'JSON'
{ "name": "<package>", "version": "0.0.1", "bin": { "<package>": "cli.js" }, "license": "MIT" }
JSON
printf '#!/usr/bin/env node\nconsole.log("Not released yet: see <your-site>")\n' > cli.js
npm login
npm publish --access public
```

The package has to exist before step 3: trusted publishing is set per package.

> **Snag: npm asks for a one-time code at publish.** That's 2FA doing its job. Have the authenticator ready.

## 3. Trust the workflow (browser)

npmjs.com → your package → **Settings** → **Trusted Publisher** → **GitHub Actions**:

- **Organization or user:** `<owner>`. **Repository:** `<repo>`.
- **Workflow filename:** the file's name only, e.g. `release.yml` (not the path).
- **Environment:** leave empty, unless the publish job uses a GitHub environment.

> **Snag: renaming the repo.** The trusted publisher names the repo. After a rename on GitHub (the old name
> redirects for git, but not here), publishing fails until you change it on npmjs.com too.

## 4. The workflow

Two jobs. The one allowed to publish (`id-token: write`) runs no checkout, install or build: only npm, with a file
it checks first. Any step in that job could get a publish token, so keep it to the minimum.

`.github/workflows/release.yml`, the whole file:

```yaml
name: release

on:
  push:
    tags: ["v*"]               # a release tag, pushed after anything else the release needs is public

permissions:
  contents: read               # every job starts with read only; without this, jobs get the repo's default (maybe write)

jobs:
  pack:
    runs-on: ubuntu-24.04
    outputs:
      sha256: ${{ steps.pack.outputs.sha256 }}
    steps:
      # Pinned to commits here too: this job builds the file that gets published. The SHA-256 check later only
      # proves the publish job got what this job made, not that a moved tag didn't change what this job made.
      - uses: actions/checkout@<full-commit-sha> # v4.x
      - uses: actions/setup-node@<full-commit-sha> # v4.x
        with: { node-version: <24.x.y> }
      - run: npm ci && npm run build
      - id: pack
        run: |
          npm pack
          echo "sha256=$(sha256sum <package>-*.tgz | cut -d' ' -f1)" >> "$GITHUB_OUTPUT"
      - uses: actions/upload-artifact@<full-commit-sha> # v4.x
        with: { name: pkg, path: "<package>-*.tgz" }

  publish:
    needs: pack
    runs-on: ubuntu-24.04
    permissions:
      id-token: write          # this is what npm trusts; nothing else in the workflow gets it
    steps:
      # Pinned to a commit in this job: a moved tag can't change what runs where publishing is allowed.
      - uses: actions/setup-node@<full-commit-sha> # v4.x
        with: { node-version: <24.x.y> }   # an exact version whose npm is new enough (see the snag below)
      - uses: actions/download-artifact@<full-commit-sha> # v4.x
        with: { name: pkg }
      - run: |
          npm -v   # trusted publishing needs 11.5.1 or newer
          echo "${{ needs.pack.outputs.sha256 }}  $(ls <package>-*.tgz)" | sha256sum -c -
          v="${GITHUB_REF_NAME#v}"
          # A rerun: the version is already on npm, so stop here (in this same block, before publish).
          if [ "$(npm view "<package>@$v" version 2>/dev/null)" = "$v" ]; then echo "already published"; exit 0; fi
          npm publish ./<package>-*.tgz --access public
```

> **Snag: a scoped package.** `npm pack` names `@scope/name` as `scope-name-<version>.tgz`, so write that
> pattern instead of `<package>-*.tgz`.

> **Snag: "Artifact storage quota has been hit".** Actions artifacts count against your account's storage, and a
> busy repo fills it: the upload fails and nothing gets published. Either keep artifacts short-lived
> (`retention-days: 1` on the upload) or pass the file another way, e.g. attach it to a public GitHub release in the
> first job and download it in the second (the SHA-256 check above still guards it).

> **Snag: npm too old.** Trusted publishing needs npm 11.5.1 or newer. A current Node 24 has it, but early 24.x
> releases came with an older npm. Pin an exact Node version whose npm is new enough (nodejs.org lists the npm each
> one ships with), and the publish fails clearly if it isn't. Don't fix it with `npm install -g npm@latest` in the
> publish job: that installs whatever the registry serves today, in the one job that can publish. If you must
> upgrade there, name an exact version (`npm@<11.x.y>`).

> **Snag: a rerun publishes twice.** npm refuses a version that's already there, so a rerun fails. That's what the
> check before `npm publish` is for. It has to be in the same `run` block: an `exit 0` in a separate step only ends
> that step, and the next one still runs.

> **Optional: a person approves each publish.** Put the publish job in a GitHub environment
> (`environment: release`) with required reviewers, and name that environment in the trusted publisher (step 3).

## 5. Lock it down (browser)

After the first release that went out through the workflow:

1. Package → **Settings** → **Publishing access** → **Require two-factor authentication and disallow tokens**.
   The workflow still publishes; no token can.
2. Account → **Access Tokens**: delete the token(s) you made in step 2, if any.

## 6. Check a release

```bash
curl -s https://registry.npmjs.org/<package>/<version> | head -c 300   # there yet?
npm view <package> dist-tags                                           # what "latest" points to
```

> **Snag: "404" or the old version, right after publishing.** npm takes a few minutes to show a new version
> everywhere. The per-version address above shows it first; `npm view` and the `latest` tag catch up after.

The version's page shows **Published by GitHub Actions** with a trusted-publisher mark: that's how you know it came
from the workflow and not from someone's laptop.

## Prereleases and older versions

`npm install -g <package>` installs whatever the `latest` tag points to. Publish a prerelease with
`--tag next`, so nobody gets it by accident, and an older version put out later (a fix to an old line) with another
tag, so it doesn't become `latest`.
