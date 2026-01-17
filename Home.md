# Ghost of Tsushima Blender Toolkit

![Version](https://img.shields.io/badge/version-1.1.0-blue?style=flat-square)
![Blender](https://img.shields.io/badge/Blender-4.0%2B-orange?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

**The ultimate all-in-one solution for Ghost of Tsushima modding.**  
Import models with textures, modify them with full skeleton support, and inject them back into the game with automatic texture conversion. No external tools required.

---

## ☕ Support the Development

**This tool is 100% Free and Open Source.**

Developing this toolkit took **countless hours** of reverse engineering, coding, and testing to decrypt the game's proprietary file formats. I provide this for free because I love the modding community and want to see what you create.

However, maintaining this tool and adding new features (like the new Texture System) takes a lot of effort. **If this tool saved you time or helped you release a mod, please consider to support my work an buy me a coffee.** It keeps me motivated to continue development!

[![Ko-fi](https://img.shields.io/badge/Ko--fi-Buy%20me%20a%20coffee-red?style=for-the-badge&logo=kofi)](https://ko-fi.com/dave349234)
[![Nexus Mods](https://img.shields.io/badge/Nexus%20Mods-My%20Profile-blue?style=for-the-badge&logo=nexusmods)](https://www.nexusmods.com/profile/Dave349234)

---

## Key Features

*   **Full Importer:** Import `.xmesh` files with correct LODs.
*   **Auto-Texture Import (New):** Automatically finds, converts, and applies game textures (Diffuse, Normal, Specular, etc.) to the model inside Blender upon import.
*   **Auto-Texture Export (New):** The tool reads your Blender materials (Principled BSDF) and automatically converts/exports your custom textures to the game's `.sps` format during injection.
*   **UV & Weight Fixes:** Completely rewritten parser for UV Maps and Bone Weights to ensure 100% accuracy with no broken geometry or spiky deformations.
*   **Skeleton & Rigging:** Automatically imports the game skeleton with correct hierarchy.
*   **Mod Injector:** Inject custom meshes back into the game archives without manual hex editing.
*   **Auto-Rigging:** "Snap to Bone" feature to easily rig static items (like helmets or swords) to a specific bone.
*   **Mod Combiner:** Merge multiple `.xpps` mods from different creators into a single compatibility patch.

---

## Installation

1.  Download the latest `.zip` from the **Releases** tab.
2.  Open Blender (**Version 4.0 or higher**).
3.  Go to `Edit` -> `Preferences` -> `Add-ons`.
4.  Click **Install...** and select the downloaded zip file.
5.  Check the box to enable **"Import-Export: Ghost of Tsushima Tool"**.

---

## Comprehensive Workflow Guide

Follow this guide to ensure your textures and meshes load correctly.

### Part 1: Setup & Import
*Before importing, tell the tool where your game files are.*

1.  Open the **Ghost Tool** tab in the N-Panel.
2.  **Model:** Select the `.xmesh` file you want to edit.
    *   *Note:* The `hero.xpps` and `game.sprig.texmeshman` files must be in the same folder as the `.xmesh`.
3.  **Texture Root:** Select the folder where you have dumped the game's raw texture assets (the `.sps` files).
    *   *Crucial:* If you set this path, the tool will **automatically search and import textures** for the model.
4.  Click **Scan Model**.
5.  Select the desired mesh parts in the list.
6.  Click **Import Checked** or **Import All**.
    *   *Result:* The mesh appears in the viewport, rigged to the skeleton, with **Materials and Textures already applied**.

### Part 2: Modding in Blender
*Now you can modify the mesh or create a completely new one.*

1.  **Geometry:** Edit the mesh as needed. Ensure you stay within reasonable vertex counts.
2.  **Rigging:**
    *   The mesh must be parented to the imported skeleton.
    *   Use **Vertex Groups** matching the bone names (e.g., `Bone_0`, `Bone_1`) for weighting.
    *   *Tip:* Use the "Snap to Bone" tool in the panel for rigid objects like masks or helmets.
3.  **Materials & Textures (New System):**
    *   Select your mesh and go to the **Shader Editor**.
    *   Use a standard **Principled BSDF** node.
    *   Connect your textures to the corresponding inputs:
        *   **Base Color** -> Diffuse Map
        *   **Normal** -> Normal Map (via Normal Map node)
        *   **Roughness** -> Roughness Map
        *   **Metallic** -> Metallic Map
        *   **Emission** -> Emission Map
    *   *Note:* You do not need to convert anything. Use standard `.png`, `.jpg`, or `.tga` files. The tool handles the rest.

### Part 3: Export & Injection
*The tool will now package your mod.*

1.  Select the **Original .xmesh file** in the tool panel.
2.  In the "Found Meshes" list, select the original part you are replacing (e.g., the original helmet).
3.  Click **Add to Inject List**.
4.  In the "Injector" section below, assign your **Custom Blender Object** to the slot.
5.  Ensure **Texture Assets Root** is still set correctly.
6.  Click **Inject / Export Mod**.

**What happens now?**
*   The tool calculates the new geometry.
*   It reads your Material Nodes.
*   It automatically converts your textures to the game's `.sps` format using `texconv`.
*   It creates a new mod folder ready for packing.

---

## Advanced Tools

### Mod Combiner (Conflict Solver)
If you use multiple mods that edit the same character file (e.g., a Hair mod and a Cape mod), they will conflict.
1.  Load the original `hero.xpps`.
2.  Add the `.xpps` files from the mods you want to combine.
3.  Click **Scan for Changes**.
4.  The list will show you which mesh parts are being modified. Select the version you want to keep.
5.  Click **Create Merged Mod** to generate a compatibility patch.

### Texture Inspector
If you want to know exactly which texture file (hash) belongs to a specific mesh:
1.  Select a mesh in the list.
2.  Click **Show Textures**.
3.  A popup will list all associated texture filenames found in the database.

---

## Important Technical Limitations

*   **Vertex Count Limit:** You **cannot** exceed the vertex count of the original mesh you are replacing. The tool injects data into existing pre-allocated memory buffers.
    *   *Solution:* If export fails, use Blender's "Decimate" modifier to lower the poly count.
*   **File Support:** Currently optimized for Character Models (`hero_...`).

---

## Changelog

### v1.1.0 - The Texture & Stability Update
*   **NEW: Auto-Texture Export:** The tool now fully supports custom textures. It analyzes your Blender Material nodes and converts your images to `.sps` automatically during injection.
*   **NEW: Auto-Texture Import:** When importing a game mesh, the tool now attempts to locate and apply the original textures from your dump folder automatically.
*   **FIX: Broken UV Maps:** Fixed a critical bug in the parser that caused UVs to be scrambled or flipped on certain armor pieces.
*   **FIX: Bone Weights:** Fixed an issue where vertex weights were not normalized correctly, causing "spiky" deformations during animation.
*   **FIX:** Improved stability when handling missing DB files.

---

## License & Permissions

**Copyright (c) 2025 Dave349234**

This project is licensed under the **MIT License**.

**Attribution Requirement:**
You are free to use, modify, and redistribute this software (even commercially). However, you **MUST** explicitly credit the original author (**Dave349234**) and link back to the original [Nexus Mods Profile](https://www.nexusmods.com/profile/Dave349234) or [Ko-fi Page](https://ko-fi.com/dave349234).

See the [LICENSE](https://github.com/coolab342/Ghost-of-Tsushima-Toolkit-for-Blender/blob/main/LICENSE.txt) file for details.

---

**This addon uses DirectXTex by Microsoft.**
DirectXTex is licensed under the MIT License.
Copyright (c) Microsoft Corporation.
https://github.com/microsoft/DirectXTex
The DirectXTex executables are redistributed unmodified.

---

*Made with ❤️*

*Disclaimer: This tool is not affiliated with Sucker Punch Productions or Sony Interactive Entertainment.*
