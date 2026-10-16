# Usage

[简体中文](使用方法)

## Settings

- Click the **Settings** button at the top of the main interface to open the settings window, configure the game root directory and output directory.
- Click the "Save" button to save the configuration. The program will save user settings to the `config.toml` file, and automatically restore the previous settings on next startup.

![How to update a mod with BAMT GUI](https://github.com/Agent-0808/BA-Modding-Toolkit/blob/main/docs/help/gui-help-mod-update-en.png)

## Mod Update

This feature is used to port resources from an outdated mod into currently usable Bundle files – i.e., updating a mod.

This feature can also be used to port mods between different platforms. Simply select the Bundle file from the target platform in the second step.  
For example, to port an Android mod to the Steam version, select the Android Bundle file in the top area and the target Steam Bundle file in the bottom area.  
Normally, the program will find the correct target Bundle automatically in the game directory.

1. Drag and drop the mod file(s) to be updated into the first drop area. If there are multiple files with similar names (e.g., containing `002`/`003` or `textures`/`textassets`), drop them all together.
2. The program will automatically locate the corresponding target Bundle file(s) based on the asset directory and display them in the second drop area.
3. Select the desired matching strategy. (See note below)
4. Click the "Start Update" button. The program will automatically process the files and output the updated Bundle file(s) to the specified output directory.

### Notes

- If you are updating or creating a mod for the Steam version, enable the "CRC Correction" option in the Settings page.
- The files in the top area provide the resource content (e.g., images); the files in the bottom area determine the target platform. Make sure the bottom files are the ones extracted directly from the game directory.
- If "CRC correction failed" appears, check whether the target file’s name has extra text like `(2)` at the end (often caused by copying). The program relies on the file name to parse the CRC value.
- **Matching strategy**: defines how to map resources between the source and target Bundles.
    - When converting between the **same server** (e.g., Global PC ↔ Global mobile – platform does not matter), use the `path_id` strategy for the most accurate matching.
    - When converting between **different servers** (e.g., Global PC ↔ JP PC), the `cont_name_type` strategy is recommended.

## Batch Update

1. Drag and drop a folder containing multiple mod files, or directly drag and drop multiple mod files.
2. The program will automatically identify and list all processable mod files.
3. Configure asset types and other options in the settings window.
4. Click the "Start Batch Update" button. The program will process all selected mod files in sequence.

## CRC Correction Tool

1. Drag and drop the target Bundle file to be modified into the first drop area.
2. The program will automatically parse the expected CRC value from the file name. You can modify it manually if needed.
3. The program will automatically find the corresponding original Bundle file from the asset directory.
4. Click the "Run CRC Correction" button – the program will automatically correct the CRC checksum of the Bundle file.
5. (Optional) After success, click "Replace Original File" to apply the modification. Make sure the "Create Backup" option is enabled to avoid risks.

The "Calculate CRC" button can be used to manually check the CRC checksum of one or two files.

### Note

- This page only supports a single file.

## Asset Extraction

1. Drag and drop (or browse to select) the Bundle file from which you want to extract assets.
2. Choose a folder name for the output subdirectory.
3. (Optional) In the settings window, configure the path to `SpineSkeletonDataConverter.exe` and enable the "Enable Spine Downgrade" option. This will call a third-party tool to convert extracted Spine files to Spine 3.8 format.
4. Click the "Start Extraction" button. The program will automatically extract the specified types of assets.

This feature is useful for extracting assets from existing Bundle files for modification or preview.

### Supported Types

- `Texture2D` (`.png`)
- `TextAsset` (`.skel`, `.atlas`)
- `Mesh` (exported as `.mesh.bytes`, binary format)

## Asset Packing

1. Drag and drop (or browse to select) the folder containing the assets to be packed.
   - Ensure the asset file names match the asset names inside the target Bundle file.
2. Drag and drop (or browse to select) the target Bundle file to be modified.
3. Click the "Start Packing" button – the program will pack the assets into the Bundle.
4. (Optional) After success, click "Overwrite Original File" to apply the modification. Make sure the "Create Backup" option is enabled to avoid risks.

This feature is used to create new mods, e.g., packaging modified assets into a Bundle file.

### Example

Suppose you are making a mod for character `CH0808`. You used the "Asset Extraction" feature to extract its related illustration assets into an `assets` folder. That folder should contain the following files:

- `CH0808_spr.png`
- `CH0808_spr.atlas`
- `CH0808_spr.skel`

After modifying these files, you can use the "Asset Packing" feature to pack them back into a Bundle file.

Drag the `assets` folder into the first input box, drag the corresponding Bundle file (e.g., `*-spinecharacters-ch0808_spr-*.bundle`) into the second input box, and click the "Start Packing" button. A new Bundle file will be generated.

This will replace the resources with matching names inside the target Bundle with the `*.png`, `*.skel`, and `*.atlas` files from the `assets` folder.

## Legacy Conversion

> [!WARNING]
> This feature is deprecated. Please use the **Mod Update** feature instead – it achieves the same result.

Convert between the Modern format (multiple files) and the Legacy format (single file).

1. Select the conversion direction at the top of the page (Legacy → Modern or Modern → Legacy).
2. Select the Legacy Bundle file (as the base or source file depending on direction).
3. Select the list of Modern Bundle files (multiple files; drag & drop or browse to select).
   - You can manually select multiple Modern Bundle files.
   - If you have configured the game root directory in Settings and enabled "Auto Search", matching Modern files will be automatically found after selecting the Legacy file.
4. Click the "Start Conversion" button.
   - **Modern → Legacy**: The program extracts assets from the Modern Bundle file list and merges them into the Legacy Bundle.
   - **Legacy → Modern**: The program splits the Legacy Bundle into the Modern server Bundle file list.

## File List

![FileList EN](https://github.com/Agent-0808/BA-Modding-Toolkit/blob/main/docs/help/filelist_en.png)

View and manage files in the game’s asset directory.  
After setting the correct paths, the bottom of the page will display all `.bundle` files in the target directory.  
The **Analyze** function at the top performs batch analysis of special bundle information:

- **Trailing bytes**: Detects whether a file has extra bytes at the end. For the Steam version, this essentially indicates whether a file is a mod (vs. an original file).
- **Filename parsing**: Extracts information from the file name, including the core name (e.g., `ch0808_spr`), expected CRC value, and asset type (`002`, `003`, or `textures`, `textassets`).
- **CRC check**: Calculates the actual CRC value.

It is recommended to enable both "Trailing Bytes" and "Filename Parsing", then click the "Analyze" button. After analysis, new columns will be added to the table.

If a character name table is configured, the corresponding character name will be displayed based on the core name.

Right-click on the table header to apply conditional filtering.

Right-click on one or more files to access various operations.