# npm: publishing a command-line tool from GitHub Actions, without a token

Putting a command-line tool on npm (`npm install -g <package>`) and publishing each release from a GitHub Actions
workflow with npm's **trusted publishing**: npm trusts that one workflow's GitHub identity, so there's no npm token
to keep, leak or renew.

**Why not a token:** a token that can publish without two-factor authentication is exactly what attackers steal
from CI, and npm is restricting and revoking such tokens (from January 2027). Trusted publishing needs no secret
at all.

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

```yaml
  pack:
    runs-on: ubuntu-24.04
    outputs:
      sha256: ${{ steps.pack.outputs.sha256 }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 24 }
      - run: npm ci && npm run build
      - id: pack
        run: |
          npm pack
          echo "sha256=$(sha256sum <package>-*.tgz | cut -d' ' -f1)" >> "$GITHUB_OUTPUT"
      - uses: actions/upload-artifact@v4
        with: { name: pkg, path: "<package>-*.tgz" }

  publish:
    needs: pack
    runs-on: ubuntu-24.04
    permissions:
      id-token: write          # this is what npm trusts; nothing else in the workflow gets it
    steps:
      # Pinned to a commit in this job: a moved tag can't change what runs where publishing is allowed.
      - uses: actions/setup-node@<full-commit-sha> # v4.x
        with: { node-version: 24 }
      - uses: actions/download-artifact@<full-commit-sha> # v4.x
        with: { name: pkg }
      - run: |
          echo "${{ needs.pack.outputs.sha256 }}  $(ls <package>-*.tgz)" | sha256sum -c -
          npm publish ./<package>-*.tgz --access public
```

Trigger it on a release tag (`on: push: tags: ["v*"]`), after anything else the release needs is public.

> **Snag: "Artifact storage quota has been hit".** Actions artifacts count against your account's storage, and a
> busy repo fills it: the upload fails and nothing gets published. Either keep artifacts short-lived
> (`retention-days: 1` on the upload) or pass the file another way, e.g. attach it to a public GitHub release in the
> first job and download it in the second (the SHA-256 check above still guards it).

> **Snag: npm too old.** Trusted publishing needs npm 11.5.1 or newer. Node 24's own npm is; on Node 20 or 22, add
> `npm install -g npm@latest` first (or check `npm -v` and stop).

> **Snag: a rerun publishes twice.** npm refuses a version that's already there, so the job fails. Check first:
> `[ "$(npm view <package>@<version> version)" = "<version>" ] && exit 0`.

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
