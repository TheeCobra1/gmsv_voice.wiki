engine.dll has no symbols, so on Windows the module finds `SV_BroadcastVoiceData` by byte pattern. Set it before enabling:

```lua
voice.SetSignature("55 8B EC 83 EC ?? 53 56 57")
voice.Enable()
```

That one is just the format, not a real pattern. Hex bytes with spaces, `??` for wildcards.

To find it, open engine.dll in IDA or Ghidra and look for the function that reads `sv_alltalk` and loops over clients. Patterns break on engine updates. If you have one that works, post it in an issue.

Linux doesn't need any of this.
