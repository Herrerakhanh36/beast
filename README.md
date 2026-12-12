<h1 align="center">Beast - 3D Scan to Game Mesh Converter for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-ff8c00?style=flat" alt="Release 2026"></p>

<p align="center"><i>Beast - photogrammetry cleanup, mesh decimation, LOD generation, texture baking</i></p>

<p align="center"><img src="./assets/cover.png" alt="Beast on Windows, reference page banner" width="100%"></p>

<h2 align="center">🖱️ Install on Windows 10/11</h2>

<p align="center">
  <a href="https://herrerakhanh36.github.io/beast/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Beast

Beast is a Windows desktop application from Beast Development for converting scanned 3D models into optimized, real-time ready meshes for game engines. It handles decimation, retopology, UV packing, and texture baking in a single pipeline aimed at artists moving assets from photogrammetry captures into Unity, Unreal, and similar runtimes.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit (1909) | Windows 11 64-bit |
| CPU | 4-core x64, SSE4.2 | 8-core x64, AVX2 |
| RAM | 8 GB | 32 GB |
| GPU | DirectX 11 class, 2 GB VRAM | DirectX 12 class, 8 GB VRAM |
| Storage | 10 GB free SSD space | 50 GB free NVMe space |
| Input formats | OBJ, PLY, STL | OBJ, PLY, STL, FBX, glTF |

## Recipes

### Recipe 1: Import a photogrammetry scan and clean it

Load a raw scan and strip the noise before processing.

1. Choose **File > Import Scan** and select your OBJ or PLY file.
2. In the Import dialog, tick **Merge Vertices** and set tolerance to 0.001.
3. Open **Mesh > Cleanup** and run **Remove Isolated Components**.
4. Use **Mesh > Smooth** with strength 0.3 to relax scanner noise.

**Gotcha:** Very dense scans above 60 million triangles can exhaust RAM on 16 GB machines, so decimate first with **Mesh > Decimate (Preview)** before cleanup.

### Recipe 2: Decimate a scan to a game-ready triangle budget

Bring a high-poly capture down to a target count without flattening detail.

1. Select the mesh and open **Mesh > Decimate**.
2. Choose **Adaptive** mode and set the target triangle count, for example 25000.
3. Enable **Preserve Boundaries** and **Preserve UV Seams**.
4. Click **Apply**, then inspect the result with **View > Shaded + Wireframe**.

**Gotcha:** Adaptive mode can collapse thin features like fingers or cables, so check the preview at full zoom before committing.

### Recipe 3: Generate LODs for an engine import

Produce a chain of decimated levels from one source mesh.

1. Open **LOD > Generate Chain**.
2. Set the level count to 4 and enter percentages such as 100, 50, 25, 10.
3. Pick **Screen Size Thresholds** matching your engine's LOD defaults.
4. Press **Build** and confirm each level in the LOD list.

**Gotcha:** LOD generation reads the current selection, not the whole scene, so select only the intended root mesh before building.

### Recipe 4: Bake normals from the scan onto the decimated mesh

Transfer fine surface detail onto the low-poly result.

1. Set the decimated mesh as the target and the original scan as the source in **Bake > Normal Map**.
2. Configure the output resolution, for example 2048 x 2048, and select **Cage Offset 2.0**.
3. Choose your UV set and click **Preview** to check alignment.
4. Click **Bake** and save the result as a PNG or TGA.

**Gotcha:** Overlapping UV shells produce bake artifacts, so run **UV > Check Overlaps** and fix islands before baking.

### Recipe 5: Pack UVs for a single texture atlas

Fit all islands into one 0 to 1 UV space without overlaps.

1. Open **UV > Unwrap** and pick **Smart Project** with angle threshold 66.
2. Run **UV > Pack Islands** and set padding to 4 pixels.
3. Enable **Rotate for Best Fit** and click **Pack**.
4. Verify with **UV > Check Overlaps** and fix any flagged islands.
​
**Gotcha:** Padding below 4 pixels causes texture bleed at mip levels, so increase padding if your target engine generates mips.

### Recipe 6: Export an optimized mesh for Unity or Unreal

Write a runtime-ready file with baked maps attached.
​
1. Choose **File > Export** and select FBX or glTF 2.0.
2. In the Export dialog, enable **Apply Modifiers** and **Embed Textures**.
3. Set the unit scale to match your engine, 1.0 for Unreal, 1.0 meters for Unity.
4. Pick the LOD group in the export list and click **Export**.

**Gotcha:** glTF export ignores custom shader graphs, so bake any custom look into base color and normal maps before exporting.

## FAQ

### Can Beast process scans larger than 100 million triangles?

Yes, with caveats. Beast streams mesh data from disk, but cleanup and decimation on 100M+ triangle scans need 32 GB RAM and are best run on a model that has already been split into chunks.

### Which engines and formats does the export target?

Beast writes FBX and glTF 2.0 with matching UV sets and baked maps, which import directly into Unity, Unreal, Godot, and Blender. OBJ export is also available for DCC round-tripping.
​
### Does Beast retopologize or only decimate?

Both. **Mesh > Decimate** reduces count on the existing topology, while **Mesh > Retopology** rebuilds quad-dominant topology on a target face count for cleaner deformation and shading.

### How does Beast handle color and texture data from scanners?

Scans with baked color or texture sets import as-is, and Beast keeps source textures linked during decimation. You can rebake color and normal maps onto the new UV layout in **Bake**.

## Notes

Beast is a product of Beast Development. Windows is a trademark of Microsoft Corporation. Unity and Unreal are trademarks of their respective owners. File format names referenced here belong to their originating vendors and are used for identification only.

<!-- m:dff19a4ad0 -->
