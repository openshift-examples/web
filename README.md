# Content of [examples.openshift.pub](https://examples.openshift.pub/)

![](content/images/logo-black.png)

## Development

### Git Submodules

Create a new submodule

```shell
cd content/kubevirt/
git submodule add https://github.com/openshift-examples/kubevirt-ansible ansible
```

### Run local

```shell
./run-local.sh
```

Run local pre-commit via: `./run-local-pre-commit.sh`

### Custom icons (SVG)

Custom icons live in `overrides/.icons/<set>/<name>.svg` (registered via
`custom_icons` in `mkdocs.yml`). Example: `overrides/.icons/ibm/bob_head.svg`.

Use an icon in the page front matter (nav icon):

```yaml
---
title: My Page
icon: ibm/bob_head
---
```

Or inline in Markdown: `:ibm-bob_head:`

Rules for the SVG file:

- Single line, starting with `<svg ...>` and a `viewBox` — no `<?xml ...?>`
  header, no `width`/`height`, no `id` on the root element.
- No `<style>` blocks or CSS classes — use attributes like `fill="#..."`
  (styles inside the SVG leak into the whole page).
- **No `<defs>` inside the icon.** Gradients, masks, clip paths, etc. must be
  defined in `overrides/partials/icon-defs.html` with a unique, prefixed id
  (`icon-<set>-<name>-...`) and referenced via `fill="url(#icon-...)"`.

Why the `<defs>` rule: Material renders the nav entry of the active page
twice (a hidden `display:none` label plus the visible link). Inline icons with
their own `<defs>` produce duplicate ids, `url(#id)` resolves to the hidden
copy, and the gradient/mask is not painted — the icon disappears (partially)
as soon as you open its page. Icons with plain solid fills are not affected.

Example — gradient defined in `overrides/partials/icon-defs.html`:

```html
<linearGradient id="icon-acme-logo-gradient" x1="0" y1="0" x2="32" y2="32" gradientUnits="userSpaceOnUse">
  <stop offset="0" stop-color="#ff7825"/><stop offset="1" stop-color="#e63c0c"/>
</linearGradient>
```

and used in `overrides/.icons/acme/logo.svg`:

```html
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32"><path fill="url(#icon-acme-logo-gradient)" d="M0 0h32v32H0z"/></svg>
```

To verify, open the page that uses the icon (so it is the active nav entry)
and check that the icon is still fully visible.

### Build & push new builder image

```shell
export VERSION=$(date +%Y%m%d%H%M)
export IMAGE=quay.io/openshift-examples/builder:${VERSION}

podman manifest rm ${IMAGE}

podman build \
  --platform linux/amd64,linux/arm64 \
  --manifest ${IMAGE} \
  --no-cache \
  -f builder.Containerfile .

podman manifest push ${IMAGE}
```

## Stargazers over time

[![Stargazers over time](https://starchart.cc/openshift-examples/web.svg)](https://starchart.cc/openshift-examples/web)
