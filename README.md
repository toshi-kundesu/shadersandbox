# shadersandbox

Unity shader experiments and small rendering studies.

This repository is for collecting ShaderLab, HLSL, Shader Graph, VFX Graph, and material experiments that are useful to revisit or reuse later.

## Goals

- Keep experiments small and easy to inspect.
- Prefer clear sample scenes over polished demos.
- Preserve shader source and required materials together.
- Note Unity version, render pipeline, and package requirements when an experiment depends on them.

## Suggested Layout

```text
Assets/
  Shaders/
  Materials/
  Scenes/
  Textures/
  Notes/
```

## Notes

Unity-generated folders such as `Library/`, `Temp/`, `Logs/`, and `UserSettings/` are ignored. Commit `.meta` files together with their matching assets so sample scenes and references stay intact.
