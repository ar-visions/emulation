# Emulation

These six console emulators share Silver's compiler and install
directory. Run the following commands here with Silver on PATH.

```sh
silver --build knes
silver --build asnes
silver --build rgen
silver --build n64
silver --build psx
silver --build tg16
```

| Console | App | Files |
| --- | --- | --- |
| Nintendo Entertainment System | knes | .nes |
| Super Nintendo | asnes | .smc, .sfc, .spc |
| Sega Genesis | rgen | .gen, .smd |
| Nintendo 64 | n64 | .z64, .n64, .v64 |
| PlayStation | psx | .cue and the disc tracks it names |
| PC Engine and TurboGrafx-16 | tg16 | .pce |

Silver builds the shared `cpu65` module for knes and tg16. Each
app registers its file types in Silver's install for Orbiter.
PSX builds OpenBIOS from the pinned upstream source. Keep game
images and saves outside this folder.

See the [third-party credits](THIRD_PARTY.md).
