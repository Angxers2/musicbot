# RobloxMusicBot

Run the client from any supported Roblox executor:

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/Angxers2/musicbot/main/Musicbot.lua"))()
```

Keep the Roblox Music Bot desktop service running locally. The Lua client connects
to `http://127.0.0.1:5555`, downloads verified release assets from this repository,
and manages its own small cache automatically. No autoexec installation or manual
workspace configuration is required.

The readable development source is not distributed in this repository. See
`ATTRIBUTION.md` and `PROMETHEUS-LICENSE` for third-party build-tool attribution.
