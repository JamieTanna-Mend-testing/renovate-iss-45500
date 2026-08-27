# Repro: PR body with ~130 embedded release notes exhausts the heap

Minimal reproduction for
https://github.com/renovatebot/renovate/discussions/45482.

`traefik` is pinned more than one major behind (`v2.10.0` -> `v3.7.11`).
`separateMajorMinor` is on by default under `config:recommended`, so Renovate
proposes a single major update whose changelog spans the whole `v2.10` ->
`v3.7` range (~130 releases). Rendering all of those release notes into one
PR body exhausts the Node heap during template compilation, regardless of
`--max-old-space-size`.

## Run it

Using Renovate's `local` platform, no GitHub repo/token needed:

```sh
LOG_LEVEL=debug RENOVATE_PLATFORM=local npx renovate@44
```

To reproduce with a constrained heap (matches what's described in the
discussion):

```sh
LOG_LEVEL=debug RENOVATE_PLATFORM=local \
  node --max-old-space-size=4096 $(command -v renovate) 2>&1 | tee renovate.log
```

Expect:

```
FATAL ERROR: Ineffective mark-compacts near heap limit Allocation failed - JavaScript heap out of memory
```

## Workaround

Scoping `fetchChangeLogs: "off"` to the `traefik` package avoids the crash,
at the cost of the update having no changelog body at all:

```json
{
  "packageRules": [
    {
      "matchPackageNames": ["traefik"],
      "fetchChangeLogs": "off"
    }
  ]
}
```
