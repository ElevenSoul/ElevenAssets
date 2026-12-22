# Eleven

A HUD for Tower Defense X. Run this in your executor while in TDX:

```lua
loadstring(game:HttpGet("https://eleven-keys.eleventdx.workers.dev/"))()
```

Eleven asks for a key the first time, then remembers it. This repo holds the files it downloads:

- `Eleven.lua` — starts the loader, so the old link keeps working.
- `towers/` — one 128 x 128 PNG per tower, fetched once while Eleven runs.
