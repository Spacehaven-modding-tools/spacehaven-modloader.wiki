Users can create a `extra_mods_path.txt` file next to the binary. This file should contain paths separated by new lines. These paths will be searched by the mod loader for mods.

This may be useful for organizing mods and for mod development. Mods are not de-duplicated if encountered in more than one directory.

As of version [v0.12.4](https://github.com/Spacehaven-modding-tools/spacehaven-modloader/releases/tag/v0.12.4), the file will be relocated to the `SpaceHaven/mods/modloader` directory to avoid storing configuration in the workshop directory.