# Eleven

A HUD for Tower Defense X. Run this in your executor while in TDX:

```lua
loadstring(game:HttpGet("https://eleven-keys.eleventdx.workers.dev/"))()
```

Eleven asks for a key the first time, then remembers it. This repo holds the files it downloads:

- `Eleven.lua` — starts the loader, so the old link keeps working.
- `towers/` — one 128 x 128 PNG per tower, fetched once while Eleven runs.
- `ui1/` — the pictures of Eleven's own look: the moon, the night sky, buttons and the marks on the map.
- `report1/` — the pictures in the match report that Eleven can post in your Discord channel.
- `status1/` — the banners of the messages in Discord: the status, what's new, the rules, the key log and getting a key.
