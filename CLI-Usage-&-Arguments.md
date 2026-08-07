# BAMT-CLI Usage & Arugments

Due to the technical limitation of the `Tap` library, the compiled binary file cannot display parameter variable annotations.

When running the source code, the parameter variable annotations will be displayed in the help information.

## Main Tap
```
usage: bamt-cli [-h] {update,batch-update,pack,extract,crc,report,backup,env} ...

BA Modding Toolkit - Command Line Interface.

positional arguments:
  {update,batch-update,pack,extract,crc,report,backup,env}
                        Available commands
    update              Update or port a Mod, migrating assets from an old Mod to a specific Bundle.
    batch-update        Batch update multiple Mod files from an input directory.
    pack                Pack contents from an asset folder into a target bundle file.
    extract             Extract assets from Unity Bundle files.
    crc                 Tool to fix file CRC32 checksum or calculate/compare CRC32 values.
    report              Generate a report of all modded bundle files.
    backup              Backup all modded bundle files.
    env                 Display system information and library versions.

options:
  -h, --help            show this help message and exit
```

## Update
```
usage: bamt-cli update [--output-dir OUTPUT_DIR] [--target [TARGET ...]] [--resource-dir RESOURCE_DIR] [--no-crc]
                       [--extra-bytes EXTRA_BYTES] [--asset-types [{Texture2D,TextAsset,Mesh,ALL} ...]]
                       [--compression {lzma,lz4,original,none}] [--save-all] [--enable-spine-conversion]
                       [--spine-converter-path SPINE_CONVERTER_PATH] [--target-spine-version TARGET_SPINE_VERSION]
                       [--strategy {path_id,cont_name_type,name_type}] [-h]
                       [old ...]

Update or port a Mod, migrating assets from old Mod(s) to new Bundle(s).

Examples:
  # Automatically search for new file and update single Mod
  bamt-cli update "C:\path\to\old_mod.bundle"

  # Update multiple Mods at once
  bamt-cli update "mod1.bundle" "mod2.bundle" "mod3.bundle"

  # Manually specify target file(s)
  bamt-cli update "old.bundle" --target "new.bundle"
  bamt-cli update "old1.bundle" "old2.bundle" --target "new1.bundle" "new2.bundle"

  # Disable CRC fixing
  bamt-cli update "old_mod.bundle" --no-crc

  # Enable Spine skeleton conversion
  bamt-cli update "old.bundle" --enable-spine-conversion --spine-converter-path "C:\path\to\SpineSkeletonDataConverter.exe" --target-spine-version "4.2.0808"

positional arguments:
  old                   (list[pathlib.Path], required) Path(s) to the old Mod bundle file(s).

options:
  --output-dir OUTPUT_DIR
                        (Path, default=output) Directory to save the generated Mod file (Default: ./output/).
  --target [TARGET ...]
                        (list[pathlib.Path] | None, default=None) Path(s) to the new game resource bundle file(s) (Overrides --resource-dir if provided).
  --resource-dir RESOURCE_DIR
                        (pathlib.Path | None, default=None) Path to the game resource directory. Will try to find the directory automatically if not provided.
  --no-crc              (bool, default=False) Disable CRC fix function.
  --extra-bytes EXTRA_BYTES
                        (str | None, default=None) Extra bytes in hex format (e.g., "0x08080808" or "QWERTYUI") to append before CRC correction.
  --asset-types [{Texture2D,TextAsset,Mesh,ALL} ...]
                        (list[Literal['Texture2D', 'TextAsset', 'Mesh', 'ALL']], default=['Texture2D', 'TextAsset', 'Mesh']) List of asset types to replace.
  --compression {lzma,lz4,original,none}
                        (Literal['lzma', 'lz4', 'original', 'none'], default=lzma) Compression method for Bundle files.
  --save-all            (bool, default=False) Save all files including unchanged ones (default: skip unchanged files).
  --enable-spine-conversion
                        (bool, default=False) Enable Spine skeleton conversion.
  --spine-converter-path SPINE_CONVERTER_PATH
                        (pathlib.Path | None, default=None) Full path to SpineSkeletonDataConverter.exe.
  --target-spine-version TARGET_SPINE_VERSION
                        (str, default=4.2.33) Target Spine version (e.g., "4.2.33").
  --strategy {path_id,cont_name_type,name_type}
                        (Literal['path_id', 'cont_name_type', 'name_type'], default=path_id) Match strategy for cross-version migration.
  -h, --help            show this help message and exit
```

## CRC
```
usage: bamt-cli crc [--original ORIGINAL] [--resource-dir RESOURCE_DIR] [--check-only] [--no-backup]
                    [--extra-bytes EXTRA_BYTES] [-h]
                    modified

Tool to fix file CRC32 checksum or calculate/compare CRC32 values.
It OVERWRITES the input file and will NOT output at "output/" directory.

Examples:
  # Fix CRC of my_mod.bundle to match original bundle
  bamt-cli crc "my_mod.bundle"

  # Automatically search original file in game directory and fix CRC
  bamt-cli crc "my_mod.bundle" --resource-dir "C:\path\to\game_data"

  # Check if CRC matches only, do not modify file
  bamt-cli crc "my_mod.bundle" --original "original.bundle" --check-only

  # Calculate CRC for a single file
  bamt-cli crc "my_mod.bundle" --check-only

positional arguments:
  modified              (Path, required) Path to the modified file (to be fixed or calculated).

options:
  --original ORIGINAL   (pathlib.Path | None, default=None) Path to the original file (provides target CRC value).
  --resource-dir RESOURCE_DIR
                        (pathlib.Path | None, default=None) Path to the game resource directory. Will try to find the directory automatically if not provided.
  --check-only          (bool, default=False) Only calculate and compare CRC, do not modify any files.
  --no-backup           (bool, default=False) Do not create a backup (.backup) before fixing the file.
  --extra-bytes EXTRA_BYTES
                        (str | None, default=None) Extra bytes in hex format (e.g., "0x08080808" or "QWERTYUI") to append before CRC correction.
  -h, --help            show this help message and exit
```


## Pack
```
usage: bamt-cli pack --bundle [BUNDLE ...] --folder FOLDER [--output-dir OUTPUT_DIR] [--no-crc]
                     [--extra-bytes EXTRA_BYTES] [--compression {lzma,lz4,original,none}] [--save-all]
                     [--enable-spine-conversion] [--spine-converter-path SPINE_CONVERTER_PATH]
                     [--target-spine-version TARGET_SPINE_VERSION] [-h]

Pack contents from an asset folder into target bundle files.

Examples:
  # Pack single folder into single bundle
  bamt-cli pack --bundle "target.bundle" --folder "assets_folder" --output-dir "output"

  # Pack single folder into multiple bundles
  bamt-cli pack --bundle "b1.bundle" "b2.bundle" --folder "assets_folder"

  # Pack with Spine conversion
  bamt-cli pack --bundle "target.bundle" --folder "spine_assets" --enable-spine-conversion --spine-converter-path "C:\path\to\SpineSkeletonDataConverter.exe"

options:
  --bundle [BUNDLE ...]
                        (list[pathlib.Path], required) Path(s) to the target bundle file(s) to modify.
  --folder FOLDER       (Path, required) Path to the folder containing asset files.
  --output-dir OUTPUT_DIR
                        (Path, default=output) Directory to save the modified bundle file(s).
  --no-crc              (bool, default=False) Disable CRC fix function.
  --extra-bytes EXTRA_BYTES
                        (str | None, default=None) Extra bytes in hex format (e.g., "0x08080808" or "QWERTYUI") to append before CRC correction.
  --compression {lzma,lz4,original,none}
                        (Literal['lzma', 'lz4', 'original', 'none'], default=lzma) Compression method for Bundle files.
  --save-all            (bool, default=False) Save all bundles including unchanged ones (default: skip unchanged bundles).
  --enable-spine-conversion
                        (bool, default=False) Enable Spine skeleton conversion.
  --spine-converter-path SPINE_CONVERTER_PATH
                        (pathlib.Path | None, default=None) Full path to SpineSkeletonDataConverter.exe.
  --target-spine-version TARGET_SPINE_VERSION
                        (str, default=4.2.33) Target Spine version.
  -h, --help            show this help message and exit
```

## Extract
```
usage: bamt-cli extract [--output-dir OUTPUT_DIR] [--subdir SUBDIR]
                        [--asset-types [{Texture2D,TextAsset,Mesh,ALL} ...]] [--enable-spine-downgrade]
                        [--spine-converter-path SPINE_CONVERTER_PATH] [--target-spine-version TARGET_SPINE_VERSION]
                        [--unpack-atlas] [-h]
                        [bundles ...]

Extract assets from Unity Bundle files.

Examples:
  # Extract all supported assets from a single bundle
  bamt-cli extract "C:\path\to\bundle.bundle"

  # Extract with Spine downgrade
  bamt-cli extract "bundle.bundle" --enable-spine-downgrade --spine-converter-path "C:\path\to\SpineSkeletonDataConverter.exe" --target-spine-version 3.8.75

  # Extract multiple bundles
  bamt-cli extract "bundle1.bundle" "bundle2.bundle" --output-dir "C:\output"

  # Extract files at "output/CH0808/"
  bamt-cli extract "CH0808_assets.bundle" --subdir "CH0808"

  # Extract with unpack mode for atlas files
  bamt-cli extract "bundle.bundle" --unpack-atlas

positional arguments:
  bundles               (list[pathlib.Path], required) Path(s) to the bundle file(s) to extract assets from.

options:
  --output-dir OUTPUT_DIR
                        (Path, default=output) Base directory to save the extracted assets.
  --subdir SUBDIR       (str | None, default=None) Subdirectory name within output_dir. Auto-generated from bundle name if not specified.
  --asset-types [{Texture2D,TextAsset,Mesh,ALL} ...]
                        (list[Literal['Texture2D', 'TextAsset', 'Mesh', 'ALL']], default=['Texture2D', 'TextAsset', 'Mesh']) List of asset types to extract.
  --enable-spine-downgrade
                        (bool, default=False) Enable Spine skeleton downgrade.
  --spine-converter-path SPINE_CONVERTER_PATH
                        (pathlib.Path | None, default=None) Full path to SpineSkeletonDataConverter.exe.
  --target-spine-version TARGET_SPINE_VERSION
                        (str, default=3.8.75) Target Spine version for downgrade (e.g., "3.8.75").
  --unpack-atlas        (bool, default=False) Unpack Atlas into individual PNG frames while keeping the original files.
  -h, --help            show this help message and exit
```

## Batch-Update
```
usage: bamt-cli batch-update [--output-dir OUTPUT_DIR] [--resource-dir RESOURCE_DIR] [--no-crc]
                             [--extra-bytes EXTRA_BYTES] [--asset-types [{Texture2D,TextAsset,Mesh,ALL} ...]]
                             [--compression {lzma,lz4,original,none}] [--enable-spine-conversion]
                             [--spine-converter-path SPINE_CONVERTER_PATH]
                             [--target-spine-version TARGET_SPINE_VERSION]
                             [--strategy {path_id,cont_name_type,name_type}] [-h]
                             input_dir

Batch update multiple Mod files, migrating assets from old Mods to new game bundles.

This command scans the input directory for .bundle files, automatically finds corresponding
new game bundles in the resource directory, and updates them all in batch.

Examples:
  # Batch update all bundles in a directory
  bamt-cli batch-update "C:\path\to\old_mods\"

  # Specify resource directory for auto-search
  bamt-cli batch-update "C:\path\to\old_mods\" --resource-dir "C:\game\resources"

  # Disable CRC fixing
  bamt-cli batch-update "C:\path\to\old_mods\" --no-crc

  # Enable Spine conversion
  bamt-cli batch-update "C:\path\to\old_mods\" --enable-spine-conversion --spine-converter-path "C:\tools\SpineSkeletonDataConverter.exe"

positional arguments:
  input_dir             (Path, required) Directory containing old Mod bundle files to update.

options:
  --output-dir OUTPUT_DIR
                        (Path, default=output) Directory to save the generated Mod files.
  --resource-dir RESOURCE_DIR
                        (pathlib.Path | None, default=None) Path to the game resource directory for searching new bundles.
  --no-crc              (bool, default=False) Disable CRC fix function.
  --extra-bytes EXTRA_BYTES
                        (str | None, default=None) Extra bytes in hex format (e.g., "0x08080808" or "QWERTYUI").
  --asset-types [{Texture2D,TextAsset,Mesh,ALL} ...]
                        (list[Literal['Texture2D', 'TextAsset', 'Mesh', 'ALL']], default=['Texture2D', 'TextAsset', 'Mesh']) List of asset types to replace.
  --compression {lzma,lz4,original,none}
                        (Literal['lzma', 'lz4', 'original', 'none'], default=lzma) Compression method.
  --enable-spine-conversion
                        (bool, default=False) Enable Spine skeleton conversion.
  --spine-converter-path SPINE_CONVERTER_PATH
                        (pathlib.Path | None, default=None) Full path to SpineSkeletonDataConverter.exe.
  --target-spine-version TARGET_SPINE_VERSION
                        (str, default=4.2.33) Target Spine version.
  --strategy {path_id,cont_name_type,name_type}
                        (Literal['path_id', 'cont_name_type', 'name_type'], default=path_id) Match strategy.
  -h, --help            show this help message and exit
```

## Report

```
usage: bamt-cli report [--output-dir OUTPUT_DIR] [--resource-dir RESOURCE_DIR] [--enable-render]
                       [--spine-viewer-path SPINE_VIEWER_PATH] [--bacii-path BACII_PATH] [--name-field NAME_FIELD]
                       [--report-format {list,table}] [-h]

Generate a report of all modded bundle files in the game directory.

Note: The feature recognizes a "modded" bundle as one that has a trailing byte greater than 0.
      For a game version that CRC check is unnecessary, modded bundles may not be recognized.

Examples:
  # Generate report with auto-detected game directory
  bamt-cli report

  # Generate table format report
  bamt-cli report --report-format table

  # Generate report with Spine preview images
  bamt-cli report --enable-render --spine-viewer-path "C:\path\to\SpineViewerCLI.exe"

  # Use character name mapping
  bamt-cli report --bacii-map-path "C:\path\to\BA-Characters-Internal-ID.csv" --name-field "name_jp"

options:
  --output-dir OUTPUT_DIR
                        (Path, default=output\reports) Directory to save the report file.
  --resource-dir RESOURCE_DIR
                        (pathlib.Path | None, default=None) Path to the game resource directory.
  --enable-render       (bool, default=False) Enable Spine preview rendering.
  --spine-viewer-path SPINE_VIEWER_PATH
                        (pathlib.Path | None, default=None) Path to SpineViewerCLI.exe.
  --bacii-path BACII_PATH
                        (pathlib.Path | None, default=None) Path to BA-Characters-Internal-ID.csv.
  --name-field NAME_FIELD
                        (str, default=full_name) Character name field to display.
  --report-format {list,table}
                        (Literal['list', 'table'], default=list) Report output format.
  -h, --help            show this help message and exit
```

## Backup

```
usage: bamt-cli backup [--output-dir OUTPUT_DIR] [--resource-dir RESOURCE_DIR] [--yes] [-h]

Backup all modded bundle files from the game directory.

Note: The feature recognizes a "modded" bundle as one that has a trailing byte greater than 0.
      For a game version that CRC check is unnecessary, modded bundles may not be recognized.

Examples:
  # Backup with auto-detected game directory
  bamt-cli backup

  # Backup with custom paths
  bamt-cli backup --resource-dir "C:\path\to\game" --output-dir "C:\backups"

  # Auto-confirm clearing existing backup directory
  bamt-cli backup --yes

options:
  --output-dir OUTPUT_DIR
                        (Path, default=output\backup) Directory to save the backup files.
  --resource-dir RESOURCE_DIR
                        (pathlib.Path | None, default=None) Path to the game resource directory.
  --yes                 (bool, default=False) Automatically confirm clearing the existing backup directory.
  -h, --help            show this help message and exit
```