### Settings

- Click the **Settings** button at the top of the main interface to open the settings window, configure the game root directory and output directory.
- Click the "Save" button to save the configuration, which will be automatically restored upon next startup.

![How to update a mod with BAMT GUI](https://github.com/Agent-0808/BA-Modding-Toolkit/blob/main/docs/help/gui-help-mod-update-en.png)

### Mod Update

#### Single Update

1. Drag and drop or browse to select the old Mod Bundle file that needs to be updated
2. The program will automatically find the corresponding target Bundle file in the resource directory
3. Click the "Update" button, the program will automatically process and generate the updated Bundle file
4. (Optional) After success, click "Overwrite" to apply the modifications. Please ensure the "Create Backup" option is enabled to prevent risks.

If the mod is for the Steam version, please check the "CRC Correction" option.

This feature can also be used to port mods between different platforms, just select the Bundle file from the corresponding platform in step 2.

#### Batch Update

1. Drag and drop or browse to select a folder containing multiple Mod files, or directly drag and drop multiple Mod files
2. The program will automatically identify and list all processable Mod files
3. Configure asset types and other options in the settings window
4. Click the "Start" button, the program will process all selected Mod files in sequence

### CRC Tool

1. Drag and drop or browse to select the target Bundle file that needs to be modified
2. The program will automatically find the corresponding original Bundle file in the resource directory
3. Click the "Correct" button: automatically corrects the Bundle file's CRC checksum
4. (Optional) After success, click "Overwrite" to apply the modifications. Please ensure the "Create Backup" option is enabled to prevent risks.

The "Calculate" button can be used to manually view the CRC checksum of a single file or two files.

### Asset Extractor

1. Drag and drop or browse to select the Bundle file to extract assets from
2. Select an output directory, the program will automatically create a subdirectory named after the Bundle file
3. (Optional) In the settings window, configure `SpineSkeletonDataConverter.exe` program path, and enable "Enable Spine Downgrade" option. If enabled, the program will automatically call the third-party program to convert the Spine files to Spine 3.8 format in the extraction process.
4. Click the "Extract" button, the program will extract the assets.

This feature is for extracting assets from existing Bundle files for modification or preview.

Supported asset types: `Texture2D` (`.png`), `TextAsset`(`.skel`、`.atlas`)

### Asset Packer

1. Drag and drop or browse to select the folder containing assets to be packed
    - Supported file types: `.png` (textures), `.skel`, `.atlas` (Spine animation files)
    - Ensure asset filenames match the asset names in the target Bundle file
2. Drag and drop or browse to select the target Bundle file that needs to be modified
3. Click the "Pack" button: performs the asset packing operation
4. (Optional) After success, click "Overwrite" to apply the modifications. Please ensure the "Create Backup" option is enabled to prevent risks.

This feature is for creating new Mods, such as quickly packaging modified assets into Bundle files.

#### Example

Assume you are creating a mod for character `CH0808`, and you have extracted the related illustration assets to a `texture` folder using the "Asset Extractor" feature. This directory should contain the following files:

- CH0808_spr.png
- CH0808_spr.atlas
- CH0808_spr.skel

After modifying these files, you can package them into a Bundle file using the "Asset Packer" feature.

Drag the `texture` folder to the first input box of the interface, and drag the corresponding Bundle file (e.g., `*-spinecharacters-ch0808_spr-*.bundle`) to the second input box of the program, then click the "开始打包" (Start Packing) button to generate a new Bundle file.

This will replace the assets with the same name in the target Bundle with the `*.png`, `*.skel`, and `*.atlas` files from the `texture` folder.

### JP/GL Conversion

Conversion between JP server format (two separate Bundle files) and Global server format (one Bundle file) for a mod that modified the Spine assets.

1. Select the conversion direction at the top of the page (JP -> Global or Global -> JP)
2. Select the Global server Bundle file (as the base file or source file depending on the conversion direction)
3. Select the JP server Bundle file list (supports multiple files, can be dragged and dropped or browsed to select)
   - You can manually select multiple JP server Bundle files
   - If you have configured the game root directory in the settings and enabled "Auto Search", the matching JP files will be automatically found after selecting the Global server file
4. Click the "Convert" button
   - JP -> Global: The program will extract assets from the list of JP server Bundle files and merge them into the Global server version file
   - Global -> JP: The program will split the Global server format Bundle into the list of JP server Bundle files