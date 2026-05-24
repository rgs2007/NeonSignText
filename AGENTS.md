# Codex Project Instructions

## Project Context

This repository is a static GitHub Pages project for an experimental neon sign
text renderer.

The primary page is `index.html`. The app is intentionally no-build: keep it
plain browser-native HTML, CSS, and JavaScript unless the user explicitly asks
for a larger architecture change.

Public site:
https://rgs2007.github.io/NeonSignText/

Local preview:

```powershell
python -m http.server 8000
```

Then open:
http://localhost:8000/

## Current Design Decisions

- The app uses Chrome's experimental HTML-in-Canvas capability when available.
- The text is real DOM inside a `layoutsubtree` canvas and is uploaded to WebGL
  as a texture with `texElementImage2D()`.
- Non-Chrome browsers, and Chrome builds without the required experimental API,
  should show a clear fallback message instead of a broken renderer.
- The neon look is produced by a WebGL post-processing pipeline: DOM text mask,
  emissive tube pass, ping-pong bloom blur, and final composite.
- Keep the sign readable first. Brightness, movement, and propagation controls
  should let the user tune the effect without overexposing the text.
- Light movement should mimic plausible neon/glow-discharge behavior: subtle
  electrical ripple, plasma breathing, and moving striations. Avoid large,
  decorative motion that makes the sign feel like a generic animation.
- Light propagation should be treated as bloom/scattering from an emissive tube.
  Prefer Gaussian-style blur and tone mapping over raw white additive glow.

## Engineering Standards

- Keep changes focused and preserve the current visual balance unless the user
  asks for a redesign.
- Prefer readable names, small functions, clear control flow, and minimal hidden
  state.
- Keep tuning values named and grouped when they affect multiple places.
- Avoid duplicated constants when practical.
- Preserve accessibility for interactive controls with labels, semantic
  elements, keyboard-friendly behavior, and sufficient contrast.
- Prefer browser-native APIs and avoid package managers, bundlers, or frameworks
  for this project.
- Keep behavior testable by separating pure calculations from DOM updates when
  practical.
- If the single HTML file keeps growing, prefer browser-native ES modules split
  by responsibility: controls, shaders, WebGL setup, render targets, and main
  orchestration.

## Logging

- Add logging only when it helps debug user-visible behavior or integration
  problems.
- Prefer concise `console.warn` or `console.error` messages over noisy logs.
- Do not leave temporary debugging logs in final code.

## Testing

- For visible changes, run a local static server and verify the page in a browser.
- Verify the fallback path in browsers without HTML-in-Canvas support.
- When possible, verify the Chrome Canary path with the CanvasDrawElement /
  HTML-in-Canvas feature enabled.
- No automated test runner exists yet. If shader/control behavior grows more
  complex, add lightweight browser-based tests before adding a build pipeline.

## Comments

- Add comments sparingly, where they explain structure, browser quirks, shader
  pipeline decisions, or non-obvious physics-inspired tuning.
- Do not add comments that merely repeat the code.
- When changing code near an existing comment, update the comment so it stays
  true.

## Maintenance Rules

- Update this `AGENTS.md` file when important rendering, browser-support,
  deployment, or architecture decisions change.
- If a future change adds generated files, a build step, package manager, or test
  runner, document the commands and ownership here.
