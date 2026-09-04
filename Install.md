1. Grab your build from [releases](https://github.com/TheeCobra1/gmsv_voice/releases).
2. Drop it in `garrysmod/lua/bin/`.
3. Put `sv_use_steam_voice 0` in server.cfg. Steam voice can't be decoded.
4. Load it:

```lua
require("voice")
voice.Enable()
```

| Server | File |
|---|---|
| Linux 32 bit | gmsv_voice_linux.dll |
| Linux 64 bit | gmsv_voice_linux64.dll |
| Windows 32 bit | gmsv_voice_win32.dll |
| Windows 64 bit | gmsv_voice_win64.dll |

Linux needs glibc 2.34 or newer. Windows needs a signature first, see [Windows signature](Windows-Signature).
