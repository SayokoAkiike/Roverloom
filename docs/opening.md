# Arrival · Roverloom opening film

[Watch or download the film](../unreal/Content/Movies/Arrival.mp4) (28 seconds, 1280 × 720, 24 fps, H.264 with stereo AAC). The film travels from orbit to the setting of Roverloom’s Gale terrain demo. Cuts between sites compress thousands of kilometres. The final shot is a still photograph.

## Shot log and credits

| Time | View | How it was made |
| --- | --- | --- |
| 00–07 s | Mars, approaching Tharsis | A sphere lit from the upper left, using the [8K Mars texture](https://www.solarsystemscope.com/textures/download/8k_mars.jpg) by [Solar System Scope](https://www.solarsystemscope.com/textures/), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Reprojected, relit and color graded. |
| 07–12 s | Olympus Mons | A bank across the summit depression. The [Viking 1 mosaic](https://science.nasa.gov/resource/viking-1-orbiter-image-olympus-mons/) guided the framing. MOLA tile **MEGT44N180HB**, centered near 18.4° N, 226.85° E, vertical scale ×2.25. |
| 12–18 s | Valles Marineris | Descending past a ridge toward the opposite wall. See the [Viking mosaic](https://science.nasa.gov/resource/valles-marineris-the-grand-canyon-of-mars/) for the wider canyon system. **MEGT00N270HB**, 10° S, 289° E, ×2.45. |
| 18–23 s | Gale crater | Flying toward Mount Sharp from the north. **MEGT00N090HB**, 5.2° S, 137.4° E, ×2. See NASA’s [sedimentation and erosion reconstruction](https://science.nasa.gov/resource/sedimentation-and-erosion-in-gale-crater-mars/) for the exposed beds on the lower slopes. |
| 23–28 s | Murray Buttes | [Curiosity Mastcam, PIA21041](https://science.nasa.gov/photojournal/farewell-to-murray-buttes-image-1/), NASA/JPL-Caltech/MSSS. Cropped and graded for the title. The distant rim fades into airborne dust. |

The three flyovers use NASA Mars Global Surveyor laser altimetry. See [Smith et al., JGR (2001)](https://doi.org/10.1029/2000JE001364) and the [PDS MEGDR archive](https://pds-geosciences.wustl.edu/missions/mgs/megdr.html). The [128 pixels/degree files](https://pds-geosciences.wustl.edu/mgs/mgs-m-mola-5-megdr-l3-v1/mgsl_300x/meg128/) contain signed big-endian heights. Sampling is roughly 460 m north–south. Coordinates above identify crop centers.

The renderer interpolated each grid, added synthetic fine relief and shaded it with low sunlight, cast shadows and distance haze. Shadow lengths, dust, camera paths, color and surface detail are artistic choices. The score and wind textures are original synthesis. The film has no role in simulation or scoring. Keep the texture attribution and photo credit with redistributed copies.

## Startup check

The Unreal project registers Arrival in DefaultGame.ini. For a packaged build on a platform with MP4 startup movie support, launch once and let the title fade out, then relaunch and click during playback to check skipping. The level must finish loading before control passes to the player. Check audio and the transition on the target Mac. Editor viewport play and the Python browser preview are outside this playback path.

The compressed film is below the repository’s 5 MiB limit and has a single path exception in .gitattributes so plain clones receive playable bytes. Keep larger future masters outside the repository or use LFS.
