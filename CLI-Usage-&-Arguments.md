# BAMT-CLI Usage & Arugments

Due to the technical limitation of the `Tap` library, the compiled binary file cannot display parameter variable annotations.

When running the source code, the parameter variable annotations will be displayed in the help information.

## Main Tap
```
usage: bamt-cli [-h] {update,batch-update,merge,split,batch-legacy,pack,extract,crc,env} ...

BA Modding Toolkit - Command Line Interface.

positional arguments:
  {update,batch-update,merge,split,batch-legacy,pack,extract,crc,env}
                        Available commands
    update              Update or port a Mod, migrating assets from an old Mod to a specific Bundle.
    batch-update        Batch update multiple Mod files from an input directory.
    merge               Merge assets from multiple reference bundles into base bundle (many-to-one).
    split               Split assets from base bundle into multiple reference bundles (one-to-many).
    batch-legacy        Batch convert legacy Global bundles to modern format (batch process for split).
    pack                Pack contents from an asset folder into a target bundle file.
    extract             Extract assets from Unity Bundle files.
    crc                 Tool to fix file CRC32 checksum or calculate/compare CRC32 values.
    env                 Display system information and library versions.

options:
  -h, --help            show this help message and exit
```

## Update
```
usage: bamt-cli update [--output-dir OUTPUT_DIR] [--target TARGET] [--resource-dir RESOURCE_DIR] [--no-crc] [--extra-bytes EXTRA_BYTES]
                       [--asset-types {Texture2D,TextAsset,Mesh,ALL} [{Texture2D,TextAsset,Mesh,ALL} ...]] [--compression {lzma,lz4,original,none}] [--enable-spine-conversion]
                       [--spine-converter-path SPINE_CONVERTER_PATH] [--target-spine-version TARGET_SPINE_VERSION] [--strategy {path_id,cont_name_type,name_type}] [-h]
                       old

Update or port a Mod, migrating assets from an old Mod to a specific Bundle.


Examples:
  # Automatically search for new file and update
  bamt-cli update "C:\path\to\old_mod.bundle"

  # Disable CRC fixing
  bamt-cli update "old_mod.bundle" --no-crc

  # Manually specify new file and update
  bamt-cli update "old_mod.bundle" --target "C:\path\to\new_game_file.bundle" --output-dir "C:\path\to\output"

  # Enable Spine skeleton conversion
  bamt-cli update "old.bundle" --enable-spine-conversion --spine-converter-path "C:\path\to\SpineSkeletonDataConverter.exe" --target-spine-version "4.2.0808"

positional arguments:
  old                   (Path, required) Path to the old Mod bundle file.

options:
  --output-dir OUTPUT_DIR
                        (Path, default=output) Directory to save the generated Mod file (Default: ./output/).
  --target TARGET       (pathlib.Path | None, default=None) Path to the new game resource bundle file (Overrides --resource-dir if provided).
  --resource-dir RESOURCE_DIR
                        (pathlib.Path | None, default=None) Path to the game resource directory. Will try to find the directory automatically if not provided.
  --no-crc              (bool, default=False) Disable CRC fix function.
  --extra-bytes EXTRA_BYTES
                        (str | None, default=None) Extra bytes in hex format (e.g., "0x08080808" or "QWERTYUI") to append before CRC correction.
  --asset-types {Texture2D,TextAsset,Mesh,ALL} [{Texture2D,TextAsset,Mesh,ALL} ...]
                        (list[str], default=['Texture2D', 'TextAsset', 'Mesh']) List of asset types to replace.
  --compression {lzma,lz4,original,none}
                        (Literal['lzma', 'lz4', 'original', 'none'], default=lzma) Compression method for Bundle files.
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
usage: bamt-cli crc [--original ORIGINAL] [--resource-dir RESOURCE_DIR] [--check-only] [--no-backup] [--extra-bytes EXTRA_BYTES] [-h] modified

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
usage: bamt-cli pack --bundle BUNDLE --folder FOLDER [--output-dir OUTPUT_DIR] [--no-crc] [--extra-bytes EXTRA_BYTES] [--compression {lzma,lz4,original,none}] [--enable-spine-conversion]
                     [--spine-converter-path SPINE_CONVERTER_PATH] [--target-spine-version TARGET_SPINE_VERSION] [-h]

Pack contents from an asset folder into a target bundle file.

Example:
  bamt-cli pack --bundle "C:\path\to\target.bundle" --folder "C:\path\to\assets" --output-dir "C:\path\to\output"

options:
  --bundle BUNDLE       (Path, required) Path to the target bundle file to modify.
  --folder FOLDER       (Path, required) Path to the folder containing asset files.
  --output-dir OUTPUT_DIR
                        (Path, default=output) Directory to save the modified bundle file.
  --no-crc              (bool, default=False) Disable CRC fix function.
  --extra-bytes EXTRA_BYTES
                        (str | None, default=None) Extra bytes in hex format (e.g., "0x08080808" or "QWERTYUI") to append before CRC correction.
  --compression {lzma,lz4,original,none}
                        (Literal['lzma', 'lz4', 'original', 'none'], default=lzma) Compression method for Bundle files.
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
usage: bamt-cli extract [--output-dir OUTPUT_DIR] [--subdir SUBDIR] [--asset-types {Texture2D,TextAsset,Mesh,ALL} [{Texture2D,TextAsset,Mesh,ALL} ...]] [--enable-spine-downgrade]
                        [--spine-converter-path SPINE_CONVERTER_PATH] [--target-spine-version TARGET_SPINE_VERSION] [--unpack-atlas] [-h]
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
  --asset-types {Texture2D,TextAsset,Mesh,ALL} [{Texture2D,TextAsset,Mesh,ALL} ...]
                        (list[str], default=['Texture2D', 'TextAsset', 'Mesh']) List of asset types to extract.
  --enable-spine-downgrade
                        (bool, default=False) Enable Spine skeleton downgrade.
  --spine-converter-path SPINE_CONVERTER_PATH
                        (pathlib.Path | None, default=None) Full path to SpineSkeletonDataConverter.exe.
  --target-spine-version TARGET_SPINE_VERSION
                        (str, default=3.8.75) Target Spine version for downgrade (e.g., "3.8.75").
  --unpack-atlas        (bool, default=False) Unpack Atlas into individual PNG frames while keeping the original files.
  -h, --help            show this help message and exit
```

## Split
```
usage: bamt-cli split [--output-dir OUTPUT_DIR] [--modern-files MODERN_FILES [MODERN_FILES ...]] [--resource-dir RESOURCE_DIR] [--no-crc] [--extra-bytes EXTRA_BYTES]
                      [--asset-types {Texture2D,TextAsset,Mesh,ALL} [{Texture2D,TextAsset,Mesh,ALL} ...]] [--compression {lzma,lz4,original,none}] [-h]
                      legacy

Split assets from legacy bundle into multiple modern bundles.

This command extracts assets from the legacy bundle and distributes them to matching
assets in the modern bundle files (one-to-many conversion).

Examples:
  # Use directory auto-search for modern files
  bamt-cli split "legacy.bundle" --resource-dir "C:\path\to\modern_files\"

  # Specify multiple modern files directly
  bamt-cli split "legacy.bundle" --modern-files "sep1.bundle" "sep2.bundle" "sep3.bundle"

  # Specify output directory
  bamt-cli split "legacy.bundle" --resource-dir "./modern/" --output-dir "./output/"

  # Disable CRC fixing
  bamt-cli split "legacy.bundle" --resource-dir "./modern/" --no-crc

  # Specify asset types
  bamt-cli split "legacy.bundle" --resource-dir "./modern/" --asset-types Texture2D TextAsset

positional arguments:
  legacy                (Path, required) Path to the legacy bundle file (source of assets).

options:
  --output-dir OUTPUT_DIR
                        (Path, default=output) Directory to save the converted bundle files.
  --modern-files MODERN_FILES [MODERN_FILES ...]
                        One or more modern bundle file paths
  --resource-dir RESOURCE_DIR
                        (pathlib.Path | None, default=None) Directory containing modern bundle files (auto-search by filename prefix).
  --no-crc              (bool, default=False) Disable CRC fix function.
  --extra-bytes EXTRA_BYTES
                        (str | None, default=None) Extra bytes in hex format (e.g., "0x08080808" or "QWERTYUI").
  --asset-types {Texture2D,TextAsset,Mesh,ALL} [{Texture2D,TextAsset,Mesh,ALL} ...]
                        (list[str], default=['Texture2D', 'TextAsset', 'Mesh']) List of asset types to replace.
  --compression {lzma,lz4,original,none}
                        (Literal['lzma', 'lz4', 'original', 'none'], default=lzma) Compression method.
  -h, --help            show this help message and exit
```

## Merge
```
Merge assets from multiple modern bundles into legacy bundle.

This command extracts assets from modern bundle files and merges them into
the legacy bundle file (many-to-one conversion).

Examples:
  # Use directory auto-search for modern files
  bamt-cli merge "legacy.bundle" --resource-dir "C:\path\to\modern_files\"

  # Specify multiple modern files directly
  bamt-cli merge "legacy.bundle" --modern-files "mod1.bundle" "mod2.bundle"

  # Specify output directory
  bamt-cli merge "legacy.bundle" --resource-dir "./modern/" --output-dir "./output/"

  # Disable CRC fixing
  bamt-cli merge "legacy.bundle" --resource-dir "./modern/" --no-crc

  # Specify asset types
  bamt-cli merge "legacy.bundle" --resource-dir "./modern/" --asset-types Texture2D TextAsset

positional arguments:
  legacy                (Path, required) Path to the legacy bundle file (to be modified).

options:
  --output-dir OUTPUT_DIR
                        (Path, default=output) Directory to save the merged bundle file.
  --modern-files MODERN_FILES [MODERN_FILES ...]
                        One or more modern bundle file paths
  --resource-dir RESOURCE_DIR
                        (pathlib.Path | None, default=None) Directory containing modern bundle files (auto-search by filename prefix).
  --no-crc              (bool, default=False) Disable CRC fix function.
  --extra-bytes EXTRA_BYTES
                        (str | None, default=None) Extra bytes in hex format (e.g., "0x08080808" or "QWERTYUI").
  --asset-types {Texture2D,TextAsset,Mesh,ALL} [{Texture2D,TextAsset,Mesh,ALL} ...]
                        (list[str], default=['Texture2D', 'TextAsset', 'Mesh']) List of asset types to replace.
  --compression {lzma,lz4,original,none}
                        (Literal['lzma', 'lz4', 'original', 'none'], default=lzma) Compression method.
  -h, --help            show this help message and exit
```


## Batch-Update
```
usage: bamt-cli batch-update [--output-dir OUTPUT_DIR] [--resource-dir RESOURCE_DIR] [--no-crc] [--extra-bytes EXTRA_BYTES]
                             [--asset-types {Texture2D,TextAsset,Mesh,ALL} [{Texture2D,TextAsset,Mesh,ALL} ...]] [--compression {lzma,lz4,original,none}] [--enable-spine-conversion]
                             [--spine-converter-path SPINE_CONVERTER_PATH] [--target-spine-version TARGET_SPINE_VERSION] [--strategy {path_id,cont_name_type,name_type}] [-h]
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
  --asset-types {Texture2D,TextAsset,Mesh,ALL} [{Texture2D,TextAsset,Mesh,ALL} ...]
                        (list[str], default=['Texture2D', 'TextAsset', 'Mesh']) List of asset types to replace.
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


## Batch-Legacy
```
usage: bamt-cli batch-legacy [--output-dir OUTPUT_DIR] [--resource-dir RESOURCE_DIR] [--no-crc] [--extra-bytes EXTRA_BYTES]
                             [--asset-types {Texture2D,TextAsset,Mesh,ALL} [{Texture2D,TextAsset,Mesh,ALL} ...]] [--compression {lzma,lz4,original,none}] [-h]
                             input_dir

Batch convert legacy (old) Global server bundles to modern format.

This command scans the input directory for .bundle files, automatically finds corresponding
modern Global server bundles in the resource directory, and converts them all in batch.

Examples:
  # Batch convert all legacy bundles in a directory
  bamt-cli batch-legacy "C:\path\to\legacy_mods\"

  # Specify resource directory for auto-search
  bamt-cli batch-legacy "C:\path\to\legacy_mods\" --resource-dir "C:\game\resources"

  # Disable CRC fixing
  bamt-cli batch-legacy "C:\path\to\legacy_mods\" --no-crc

positional arguments:
  input_dir             (Path, required) Directory containing legacy bundle files to convert.

options:
  --output-dir OUTPUT_DIR
                        (Path, default=output) Directory to save the converted bundle files.
  --resource-dir RESOURCE_DIR
                        (pathlib.Path | None, default=None) Path to the game resource directory for searching modern bundles.
  --no-crc              (bool, default=False) Disable CRC fix function.
  --extra-bytes EXTRA_BYTES
                        (str | None, default=None) Extra bytes in hex format (e.g., "0x08080808" or "QWERTYUI").
  --asset-types {Texture2D,TextAsset,Mesh,ALL} [{Texture2D,TextAsset,Mesh,ALL} ...]
                        (list[str], default=['Texture2D', 'TextAsset', 'Mesh']) List of asset types to replace.
  --compression {lzma,lz4,original,none}
                        (Literal['lzma', 'lz4', 'original', 'none'], default=lzma) Compression method.
  -h, --help            show this help message and exit
```
