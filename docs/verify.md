# Verify Oathrion before you install it

Oathrion sits between your agents and their tools. Before you let it there, you should be able to
check what you are installing without trusting us. This page says what the npm package contains,
why some of its strings look like secrets, what we scanned, and how to check the package yourself.

Everything below was checked on **`oathrion@0.1.0-preview.8`**, on 1 December 2026. Each new
version adds its own line to the table of hashes.

## The hashes, published here and on npm

This page lives in the GitHub repository, not on npm. Compare the two: if they differ, do not
install, and write to contact@oathrion.com.

| Version | npm shasum (SHA-1) | SHA-256 of the `.tgz` | npm integrity (SHA-512) |
|---|---|---|---|
| `0.1.0-preview.10` | `2fe4c1bfdf89fd8b26eb75960f4539b93565f4b9` | `0c231189bacb8440784e4d9970f2fc337f838d2ca2f6c7d136f8db3b2053f921` | `sha512-TLzQ8IV7pUPuAnUbSNN7cFce2gCnu7HoWGFezbva9cKnha0vCy+HfC0k10Xyy61PZ5dAUcgt4OOVxpDfRuAM6w==` |
| `0.1.0-preview.9` | `e4427d03c6db55f6bd4192518b5e1a50ab539724` | `1af831b1b19eed8ab45caf914c9fefddd6408a7f5d81ea8acf175e448647ad4d` | `sha512-BWhQhpDhdEw6tiqyx8fjRKSEAjj6lxFN5Hsb+46s2yIUJwP5x6W3ixuEHBcEftGBC7MHMfksyIFFEn4DxZK98w==` |
| `0.1.0-preview.8` | `352afb21eca67908db75f3928915ad844762b3fd` | `8df791854b4cf3ae3598dd4b65510b27ae679bbc9b086252abb6fc341eedd39d` | `sha512-WhPPcnHpWwvXdikQYdV3KQHBOcORV84RunP4wVFSQmfYzmoRqVeA3xlOkBtXTEgZdxGwCs9wN8WVW6MK1y0XBA==` |

## Check the package before installing it

Download the archive without installing anything, and compute its hash:

```bash
npm pack oathrion@0.1.0-preview.8
sha256sum oathrion-0.1.0-preview.8.tgz
```

The result must be the SHA-256 in the table above. `npm view oathrion@0.1.0-preview.8 dist.shasum dist.integrity`
gives the two other hashes as the registry records them.

Then read it: `tar tzf oathrion-0.1.0-preview.8.tgz` lists every file, and
`tar xzf oathrion-0.1.0-preview.8.tgz` unpacks it into `package/`, where nothing runs.

## What the package contains

41 files, 2.4 MB packed:

| Files | What they are |
|---|---|
| `oathrion.mjs` | the command line (`npx oathrion`, `oathrion console`, `oathrion jail`…) |
| `oathrion-hook.mjs` | the hook Claude Code calls before and after its own tools |
| `oathrion-local.cjs` | the local service: rules, approvals, receipts, the console's API, on `127.0.0.1` only |
| `public/` | the console (one HTML page, its scripts and fonts), the eight mascots, two sounds |
| `.claude-plugin/`, `hooks/hooks.json`, `scripts/oathrion-hook-launcher.mjs` | the Claude Code plugin |
| `README.md`, `LICENSE`, `NOTICE`, `package.json` | the documents and the manifest |

**What it does not contain:** no install script (`package.json` has no `scripts` at all), no test,
no stress or chaos script, no example configuration, no key, no token. The tests and the stress
scripts live in the GitHub repository (`server/test/`, `script/`); they are never shipped.

The three `.mjs`/`.cjs` files are bundled and minified by the build. Their source is the public
repository; the last section shows how to rebuild them and compare.

## Strings that look like secrets, and why they are there

A secret scanner run on the package will flag a few strings. None is a credential. Here is each
kind, and the source file it comes from:

| Looks like | Why it is there | Source |
|---|---|---|
| `AKIA…`, `ghp_…`, `github_pat…`, `glpat…`, `xox[abpr]…` | **patterns that detect** leaked keys, so that Oathrion can hide them from notifications and logs, and refuse an agent that tries to send one out | `shared/secrets.ts`, `server/local-telegram.ts`, `cli/wrap/guarded-tokens.ts` |
| `AKIA` + random letters, `ghp_` + random, `sk-proj-` + random | **decoys**: fake keys generated at random **on your machine**, only when you run `oathrion decoys plant`. The package holds the generator, not a key | `cli/wrap/decoys.ts` |
| `xoxb-…`, `sk_test_…`, `rk_test_…` | **help text and format checks** for the Slack and Stripe connectors (« paste the token that starts with xoxb- ») | `server/connectors/slack.ts`, `server/connectors/stripe.ts`, `client/src/components/onboarding/shared.tsx` |
| `changeme`, `change-me`, `password`, `secret`… | a **list of weak values Oathrion refuses** as a session secret or an API key | `server/auth.ts`, `server/static.ts`, `server/routes-oidc.ts` |
| `AKIA` with a length check | the **format check** of an AWS access key, for the AWS request signer | `server/connectors/sigv4.ts` |

There is no private key in the package (`BEGIN … PRIVATE KEY` appears nowhere in the shipped
source). The key that signs your receipts is created on your machine at first start, in
`~/.oathrion/_local/`, readable by you only.

## What we checked, and the results

On `0.1.0-preview.8`, installed from npm in an empty folder:

| Check | Command | Result |
|---|---|---|
| Registry signatures of Oathrion and of every dependency | `npm audit signatures` | **53 packages have verified registry signatures**, 4 of them with verified attestations |
| Known vulnerabilities in the dependencies | `npm audit --omit=dev` | **0 vulnerabilities** |
| Install scripts in the whole dependency tree | reading every `package.json` in `node_modules` | **one**: `better-sqlite3` (the local database) runs `prebuild-install \|\| node-gyp rebuild --release`, which downloads its prebuilt native binary from its own GitHub releases, or compiles it. Oathrion itself has none |
| Strings that look like secrets | a pattern scan of the three bundles | only the five kinds in the table above |
| Rebuilding from the public repository | the recipe below | **the three programs byte for byte**; not yet the whole archive (see below) |

**Not done yet, said plainly:** Oathrion is not published with an npm provenance attestation
(it is built and published from the maintainer's machine, not from a CI run), and no independent
person has yet published a test of it. If you test it, whatever you find, failures included, is
welcome at contact@oathrion.com, and we will link your write-up here if you agree.

## Rebuild it and compare

What runs on your machine is three programs. Their SHA-256 in `0.1.0-preview.8`:

| File | SHA-256 |
|---|---|
| `oathrion.mjs` | `f9bcc9dce5b76ef12ca7085011b816506b4a0fe69efcb6a264c0127c6e1585c9` |
| `oathrion-hook.mjs` | `c32934954579c4a91a22ba3a942f4a787405270675153a5b2e808782a8223f9e` |
| `oathrion-local.cjs` | `f8ce401e2e8f1b791f73d608ecba866ac01eaaa4bee6de2baf3a9efd5a1e8944` |

Rebuild them from the public repository, at the commit of the release (`08874aa` for
`0.1.0-preview.8`), with Node 22 (the version in `.nvmrc`):

```bash
git clone https://github.com/oathrion/oathrion && cd oathrion && git checkout 08874aa
npm ci
npm run build
npm run pack:oathrion -- --contact contact@oathrion.com --security contact@oathrion.com --repo https://github.com/oathrion/oathrion
cd dist-npm/oathrion && sha256sum oathrion.mjs oathrion-hook.mjs oathrion-local.cjs
```

On our machine (Linux, Node 22.23.2, `npm ci` from the committed `package-lock.json`), **the three
hashes match**. A different operating system or Node version may change them; if they differ for
you, tell us which, and we will look.

**The whole archive does not match yet, and here is why.** Rebuilt from the public repository,
`0.1.0-preview.8` gives `402ba0f6…` instead of `352afb21…`, for two reasons found while writing
this page:

- the console's script embeds the contact address. The public repository has it written in;
  our release build gets it at packing time. Same code, different bytes: a different file name,
  `public/assets/console-*.js`;
- the public repository's sounds (`client/public/sounds/`) and demo video had been damaged by the
  script that prepares it, which read them as text. The package on npm has the right ones. The
  script is fixed, and the next public commit carries the right files.

The goal is a whole archive that matches byte for byte; until then, the three programs above do.

## What Oathrion sends over the network

Nothing by default: no telemetry, no account, the local service listens on `127.0.0.1` only. It
reaches out only for what you turn on: your phone (`relay.oathrion.com`; your answers are signed by
a key that stays on the phone, see [docs/wrap.md](wrap.md)), Telegram if you pair it, Slack or a
webhook if you configure one. The
plugin fetches the `oathrion` package from npm once, at the exact version its launcher pins.
