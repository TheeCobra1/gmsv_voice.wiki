Everything is in the `voice` table after `require("voice")`.

| Function | What it does |
|---|---|
| `Enable([bool])` | Hook or unhook the engine. Returns `ok, err` |
| `IsEnabled()` | Hook active or not |
| `SetBufferSeconds(n)` | Seconds kept per player, 1 to 600. Default 60 |
| `SetDecode(bool)` | Decode to PCM. Default true |
| `SetFillSilence(bool)` | Store pauses as silence so clips match real time. Default true |
| `Track(ply, bool)` | Opt a player in or out |
| `IsTalking(ply)` | Packet in the last 300 ms |
| `GetLevel(ply)` | Peak of the last 100 ms, 0 to 1 |
| `GetBuffered(ply)` | Seconds available |
| `GetStats(ply)` | Table with packets, bytes, seconds, idle |
| `GetPCM(ply, seconds)` | 16 bit mono samples at 24000 Hz |
| `GetWav(ply, seconds)` | Same thing as a WAV string |
| `SaveWav(ply, seconds, path)` | Writes data/path.wav |
| `Clear(ply)` | Drop the buffer. Done automatically on disconnect |
| `SetSignature(pattern)` | Windows only, call before Enable |

Every getter has a matching Get, like `GetBufferSeconds()`.

Raw packets:

```lua
hook.Add("VoiceData", "x", function(ply, bytes, packet) end)
```

Save a clip:

```lua
voice.SaveWav(ply, 30, "clips/" .. ply:SteamID64())
```

Each talking player uses about 2.8 MB at the default 60 seconds.
