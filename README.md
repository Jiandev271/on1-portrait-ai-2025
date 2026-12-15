<h1 align="center">On1 Portrait AI 2025 - AI Portrait Retouching Suite on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-3fb950?style=flat&labelColor=161b22" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-0891b2?style=flat&labelColor=161b22" alt="Version 2026.1"></p>

<p align="center"><i>On1 Portrait AI 2025 - portrait retouching, AI face detection, skin smoothing, eye enhancement</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="On1 Portrait AI 2025 on Windows, reference page banner" width="100%"></p>

<h2 align="center">🧰 Windows 10/11 Download</h2>

<p align="center">
  <a href="https://jiandev271.github.io/on1-portrait-ai-2025/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a Face Recovery model that rebuilds fine skin texture at 200 percent zoom in the Detail panel without flattening pores.
* Improved batch processing speed by roughly 35 percent when exporting 200 or more RAW files to JPEG or TIFF through the Export dialog.
* Fixed a crash that occurred when loading Canon CR3 files with embedded HDR PQ metadata on machines with less than 16 GB of RAM.
* Removed the legacy Perfect Brush tool from the Retouch toolbar; the newer Mask AI brush now covers the same edge-aware selection work.
* Updated the bundled camera profile database to include profiles for Sony A7R V, Nikon Z8, and Fujifilm X-S20 RAW files.

## Recent releases

| Version | Date | Highlights |
|---|---|---|
| 2025.5 | 2025-09-18 | Face Recovery model, faster batch export, Canon CR3 fix |
| 2025.4 | 2025-07-29 | Eye Sharpening slider, XMP sidecar sync, GPU memory fix |
| 2025.3 | 2025-06-11 | Mask AI edge refinement, redesigned Presets panel, HEIC import |
| 2025.2 | 2025-04-22 | Skin Tone Match tool, lens correction profiles, trial-mode fix |
| 2025.1 | 2025-03-04 | Initial 2025 release, new face detection engine, multitasking tray |
​
## Core features

* Detect faces automatically and apply separate skin, eye, mouth, and teeth adjustments per detected face.
* Adjust skin smoothing, texture recovery, blemish removal, and shine reduction on independent sliders.
* Enhance eyes with catchlight, sharpen iris detail, and whiten sclera using AI-generated masks.
* Refine masks manually with the Mask AI brush, polygon lasso, and edge-aware feather controls.
* Batch process folders of RAW, JPEG, TIFF, PSD, and HEIC files with per-file AI face detection.
* Apply and edit presets, save custom looks, and sync adjustments across multiple selected files.
* Export to JPEG, TIFF, PSD, and DNG with configurable color space, bit depth, and resize settings.
* Run as a standalone editor or as a plugin host target from Lightroom Classic and Photoshop on Windows.

## Migration from previous versions

Version 2025 uses a new catalog format and stores presets under a revised folder layout, so catalogs and custom presets created in 2024 or earlier will not appear automatically after the upgrade. The legacy Perfect Brush tool has been removed and replaced by the Mask AI brush, and any saved brush presets tied to the old tool are dropped during migration. Existing catalogs remain readable for reference but are not converted in place.

Before upgrading, back up the catalogs folder and the presets folder from your user profile on Windows, then install 2025 alongside the previous version rather than over it. After first launch, run the Import Settings command from the File menu to bring over presets, watermarks, and export profiles; catalogs must be reopened and resaved individually under the new format.

## FAQ

### Does the 2025 catalog format support older catalogs opened read-only?

Older catalogs open in read-only mode so you can browse and export finished files, but metadata edits and new face masks are only saved after the catalog is converted and resaved under the 2025 format.

### Can the Mask AI brush replace all the work the removed Perfect Brush handled?

The Mask AI brush covers edge-aware selections, edge feathering, and paint-over corrections, but it does not expose the old Perfect Brush pressure curves; those curves are now handled by the brush settings in Preferences.

### Which GPU models benefit from the new Face Recovery model?
​
Face Recovery runs mainly on the CPU and uses the GPU only for preview rendering, so any DirectX 12 capable card approved in the release notes will preview the model without extra configuration.
​
### How are plugin updates handled for Lightroom Classic and Photoshop?

The plugin installer registers the current version path automatically on Windows, but if both versions remain installed you should re-register the plugin from the 2025 application's Preferences under Plugins so the host loads the new path.

## Notes

On1 Portrait AI is a product of ON1, Inc. Windows, Lightroom Classic, and Photoshop are trademarks of their respective owners. Feature availability and version numbering follow ON1's published release schedule.

<!-- m:8f2b99a8e3 -->

