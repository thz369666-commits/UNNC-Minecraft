# UNNC Campus v0.9 for Minecraft Java Edition

**Author** HaozeT  
**Recommended version** Minecraft Java Edition 1.20.1  
**Release file** `UNNC-Java-1.20.1-v0.9.zip`

Explore an unofficial recreation of the University of Nottingham Ningbo China (UNNC), from the library reading rooms to the residence halls.

Start outside the library and take a seven-stop tour of the campus. For a self-guided challenge, find Room 102 in Residence Hall 14. Press T and enter `/trigger unnc` to teleport to an entrance or floor. To walk instead, open `UNNC-Walk-v09.html` offline, follow the route for Hall 14, and use F3 to compare your coordinates with the floor-by-floor route.

## Development progress in v0.9

- **Buildings and interiors.** The map includes 29,587 display entities across the campus. It covers 32 entrance groups, 183 floors and 256 stair flights. Explore reading rooms, classrooms, labs, offices, dining areas and several residence layouts. Halls 13–15 use four-person rooms. Hall 23 features four sets of bunk beds and a shared passage.
- **Campus guide.** The guide includes entrance and floor teleports, a seven-stop tour and visit tracking. Stay within six blocks of an entrance for about a second to register a visit. The data pack handles floor selection. Stairs and bubble columns offer an alternative. Enter and exit the columns manually and keep the default Creative mode.
- **New scenery.** This release adds 32 shelters, 128 bicycles, 32 planters, 16 vending machines, 16 locker sets and 9 sports nets. These are decorative models. Riding, purchases and storage are unavailable.
- **Testing.** The bundled validation report records successful block-based connectivity checks for 4,390 indoor checkpoints and 22 library reference points, plus static checks of 216 teleport destinations. A simulated interface covered 1,089 outdoor routes and 4,564 floor segments. In-game commands, water physics, frame rates and mobile browser layouts still need live testing.
- **Contributions.** Corrections to floor plans, interior details, performance improvements and compatibility reports are welcome. Please include the map version, game version, building and coordinates when reporting an issue.

This unofficial campus model uses approximately one block per metre. Some building heights, room layouts and shared spaces are estimates based on public references. The version number describes the development stage and does not measure accuracy. Do not use the map for real-world navigation or evacuation.

## Compatibility and installation

| Edition | Status |
| --- | --- |
| Java 1.20.1 | Sole recommended version. World and chunk DataVersion 3465, data and resource pack format 15. Files checked. Full in-game testing is pending. |
| Java 1.20 and 1.20.2–1.20.6 | Full functionality unverified. Back up the world and test only on a copy. |
| Java 1.21 and later, including 26.x | The guide uses function directories renamed in 1.21. Navigation and teleportation may fail without a port. |
| Java 1.19.x and earlier, Bedrock Edition | No direct support for this package. |

1. Download the release asset `UNNC-Java-1.20.1-v0.9.zip`. Extract it and copy the entire `UNNC-v09` folder into your Java 1.20.1 instance’s `saves` directory. Check for `saves/UNNC-v09/level.dat`.
2. Keep `datapacks/campus` and `resources.zip` in the world folder. Leave the inner ZIP intact. In Singleplayer, select **UNNC | Ningbo 0.9**. Start with vanilla textures and an eight-chunk render distance. If furniture looks like paper, check for a missing or conflicting resource pack.
3. You spawn outside the library at `(543, 64, 338)`. For Room 102, start at Entrance A of Hall 14 at `(899, 64, 339)`. Walk north into the lobby and turn east down the corridor. The first door on your right is Room 102.

## Derivative works and credit

You are welcome to modify, extend and share derivatives. When publishing a derivative, you must credit the original author, project and base map version in the project documentation and release notes. Include your name, derivative version number and a summary of changes. 

> Based on UNNC Campus v0.9 by HaozeT. Modified by [name], derivative version [version].

## Building from source

The archive contains the world, offline guide, floor inspection table (`walk.csv`) and generator source (`source/`). No build is required to play. To rebuild, use a separate working directory with Python 3.12, numpy, scipy, Pillow, scikit-image and nbtlib. Run `bash generate.sh` from the source directory. The game, shaders, third-party mods and finished Blender project are excluded.

## References

- [Campus map](https://www.nottingham.edu.cn/en/about/documents/campus-map/unnc-campus-map-20250605.pdf)
- [Accommodation](https://www.nottingham.edu.cn/cn/accommodation/home.aspx)
- [Library](https://www.nottingham.edu.cn/en/library/using-your-library/space-and-facilities/map-collection-location.aspx)
- [Campus panorama](https://www.720yun.com/vr/8f8jOgswrw7)
- [Data pack directory changes](https://www.minecraft.net/en-us/article/minecraft-java-edition-1-21)
