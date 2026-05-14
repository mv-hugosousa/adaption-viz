# Adaption-viz — product context

**Adaption-viz** is a small internal lab for authoring and previewing **WebGL2 fragment shaders** that drive a full-screen (or framed) procedural canvas. It ships with Multiverse **Stardust** UI primitives.

## What to use this repo for

- Iterate on **GLSL** for brand-adjacent motion backgrounds.
- Export **PNG** snapshots of the current canvas state.
- Copy **fragment shader source** for reuse elsewhere.

## Preset model (maps to Adaptation language)

| Control | Meaning |
|--------|---------|
| **Colorway** | A named palette + default motion parameters (like program/topic **colorways** in the brand system). |
| **Expression** | **Muted**, **Balanced**, or **Bold** — how strong and contrast-heavy the shader feels (aligned with “muted daily use” vs “dialed up for CTAs”). |

## Naming glossary (do not reintroduce legacy terms)

| Legacy (removed) | Current |
|------------------|---------|
| Butterfly / metamorphosis metaphor | **Adaptation** (see `brand-adaptation.md`) |
| Wing | **Colorway** |
| Stage (subtle / activated / expressive) | **Expression** (muted / balanced / bold) |
| Monarch (preset id) | **Signal** |

## Related files

- Brand principles: [`brand-adaptation.md`](./brand-adaptation.md)
- Shader presets and GLSL: `client/src/components/shader-lab/shaders.ts`
- UI shell: `client/src/pages/studio.tsx`
