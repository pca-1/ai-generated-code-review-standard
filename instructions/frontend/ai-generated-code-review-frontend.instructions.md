---
description: 'Frontend review rules for AI-generated code: web DOM and event handling, plus mini program privacy, cache and lifecycle. Pair with the core instructions.'
applyTo: '**/*.tsx,**/*.jsx,**/*.vue,**/*.svelte,**/*.wxml,**/*.wxss,**/*.css,**/*.scss'
---

# AI-Generated Code Review - Frontend

Applies together with the core instructions. Only the sections matching the file type in scope matter.

## Web

- Element and event binding only after DOM readiness; no null element listeners.
- Stacking context and pointer-events verified; overlays must not swallow clicks meant for controls.
- Buttons inside forms declare an explicit type; no unintended submit or page reload.
- State and DOM read only after the framework has flushed updates; no stale reads.
- Event propagation not abused; debounce and throttle used for scroll, resize, input and search.
- No inline event handlers that bypass the project's binding convention.
- Accessibility basics intact: labels, focus order, keyboard reachability, aria where a custom control replaces native semantics.
- No hard-coded viewport or pixel values where the design system provides tokens.
- Images and below-the-fold components lazily loaded where the bundle size would grow.
- No secrets, internal endpoints or debug flags shipped into client bundles.

## Mini program

- Privacy interfaces used only with a configured privacy declaration; no undeclared collection.
- Domain allowlists come from configuration, not hard-coded strings scattered in pages.
- Local cache schema versioned; upgrade path handles legacy shapes instead of assuming a clean install.
- Page stack and lifecycle respected: no navigation beyond the stack limit, no work in the wrong lifecycle hook.
- Async callbacks, timers and subscriptions unbound on page unload.
- Authorization and subscription-message flows match platform review rules; no silent failure when the user declines.
- No oversized setData payloads; frequent updates batched.
- Package size within limits; sub-packages used where the main package would exceed the cap.

## Cross-platform UI frameworks

- Bridge or JS-thread boundaries validated for null and parameter types; callbacks unbound.
- No platform API called without availability detection.
- Style values not duplicated across platforms; shared tokens used instead.

## Checks specific to AI output

- Generated component APIs match the project's existing component library instead of inventing props.
- Generated state management matches the existing store pattern; no parallel ad-hoc state introduced.
- Generated styles use existing tokens; no new color or spacing scale invented.
- Generated routes and menu entries registered in the places the framework requires.
