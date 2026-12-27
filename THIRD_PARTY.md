# Emulation third-party credits

## Libraries and firmware

| dependency | pinned | used by | source | license | authors |
|---|---|---|---|---|---|
| Zstandard | v1.5.7 | n64 | https://github.com/facebook/zstd | BSD-3-Clause or GPLv2 | Meta Platforms and contributors |
| PCSX-Redux (OpenBIOS) | 20b63161065d9198bbb6a2543cd4163548e8da6d | psx (the BIOS, built from source) | https://github.com/pcsx-redux/nugget | MIT | Nicolas "Pixel" Noble and the PCSX-Redux authors |

## Code ported by hand

| source | used by | what | license | authors |
|---|---|---|---|---|
| ares (ps1/spu) | psx (Spu.ag) | the SPU: ADPCM, ADSR, Gaussian table, noise, reverb, transfers | ISC | Near and the ares team |

## Shared audio

The emulators import Spectra from Silver. Its AAC decoder is
[FAAD2 2.11.2](https://github.com/knik0/faad2/tree/2.11.2).
See [FAAD2's terms](https://github.com/knik0/faad2/blob/2.11.2/README)
when packaging the decoder.
