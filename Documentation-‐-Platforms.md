# Supported Platforms

The PAKET engine supports compiling games for different platforms, each of them with their own characteristics, here we list them all:  

*   **cpc**: Amstrad CPC 464. The engine will generate both tape (.cdt) and disk (.dsk) images for your game (single load), but will assume a 64kb RAM limitation. The platform only supports saving games to tape (if your game allows saving/restoring game). In this platform graphic tiles are 8x8 pixels in size in Mode 0.
*   **cpc6128**: Amstrad CPC 6128. The engine will generate just a disk (.dsk) image (single load), and will assume a 128kb RAM limitation. The platform only supports saving games to disk (if your game allows saving/restoring game). In this platform graphic tiles are 8x8 pixels in size in Mode 0.
*   **msx**: first generation MSX. The engine will generate a 32kb ROM cartridge, and will assume a limitation of 16kb of RAM. The platform only supports saving games via a password system. In this platform graphic tiles are 8x8 pixels in size.
*   **msxmegarom**: same as "msx", but the engine will generate a MegaROM (256kb limitation for now), allowing much more game content.
*   **msx-wt**: same as "msx", but graphic tiles are 16x8 pixels in size ("wt" stands for "wide tiles"). This platform is only useful when developing cross-platform games for both CPC and MSX, since the "wide tiles" account for the 2x1 pixel ratio used in the CPC Mode 0 graphic mode.
*   **msxmegarom-wt**: same as msx-wt, but the engine will generate a MegaROM (256kb limitation for now), allowing much more game content.

Back [home](https://github.com/santiontanon/paket/wiki)