# Publishing `@forging/rooms`

This package is published as **`@forging/rooms`** to the Forging private npm
registry. Public registry release is deferred until Phase 2 graduates the SDK
out of alpha.

## One-time setup

You need write access to the `@forging` npm scope on the private registry and
a valid `.npmrc` token. Confirm with:

```bash
npm whoami --registry <forging-private-registry>
```

## Standard release

From `packages/rooms-sdk/`:

```bash
pnpm version patch                         # or minor / major — see versioning
pnpm run build                             # tsup → dist/
pnpm run test                              # vitest suite must pass
pnpm run typecheck                         # tsc --noEmit must be clean
pnpm run inspect-dist                      # verifies dist artifacts + symbols
pnpm publish --tag preview --access restricted
```

`prepublishOnly` already runs `build` + `test`, so `pnpm publish` will refuse
to ship a broken bundle. The `inspect-dist` step is the belt-and-braces
guarantee that the `dist/` you're about to publish actually contains the
right entries.

## Pre-publish checklist

- [ ] `pnpm run typecheck` — clean (no TS errors)
- [ ] `pnpm run test` — all green
- [ ] `pnpm run build` — `dist/` regenerated
- [ ] `pnpm run inspect-dist` — both entries + their `.d.ts` present
- [ ] Bundle size diff inspected (open `dist/index.js` + `dist/components/index.js`)
- [ ] `CHANGELOG.md` updated for the new version
- [ ] Version bumped via `pnpm version` (creates a git tag)

## Versioning policy

We follow semver, but pre-1.0 the minor bump signals a breaking change:

| Pre-1.0           | Meaning                                                    |
|-------------------|------------------------------------------------------------|
| `0.x.Y` patch     | Bug fix, internal refactor, no public surface change       |
| `0.X.0` minor     | Breaking change OR meaningful feature addition             |
| `0.x.Y-preview.N` | Pre-release tag for in-flight feature work                 |

Once Phase 2 graduates the SDK to `1.0.0` we switch to conventional semver.

## Local consumer test (recommended before every publish)

Use `pnpm pack` to produce a tarball, then install it into the trivia
reference app under `apps/reference-trivia/` (or any sibling consumer) to
catch shape/exports regressions that the test suite would miss:

```bash
# In packages/rooms-sdk/
pnpm run build
pnpm pack
# → produces forging-rooms-0.1.0.tgz

# In apps/reference-trivia/
pnpm add ../../packages/rooms-sdk/forging-rooms-0.1.0.tgz
pnpm typecheck
pnpm dev
```

If the trivia app's `tsc --noEmit` is clean and the lobby renders, the
exports map is correct.

## What ships

`package.json#files` whitelists exactly:

- `dist/` — built JS, source maps, and `.d.ts` declarations
- `README.md`
- `LICENSE`

Source, tests, build config, and tsconfig are **never** published. If you
need to verify, run `pnpm pack --dry-run` and inspect the file list.

## Troubleshooting

- **`tsup` build fails on a missing type** → run `pnpm run typecheck` first;
  tsup's dts generator surfaces the same diagnostics with less context.
- **Published package can't be imported by Next.js** → the `"use client"`
  banner should be present on `dist/components/index.js`. Run `pnpm run
  inspect-dist` to verify.
- **Hooks throw "Invalid hook call"** in the consumer → React is being
  duplicated. Verify `react`/`react-dom` stayed external in the consumer's
  bundle and that the consumer's `package.json` has matching React versions.
