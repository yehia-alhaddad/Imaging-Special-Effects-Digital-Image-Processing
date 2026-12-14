# Digital Image Processing & Special Effects Suite

A modular Python computer vision and image manipulation suite implementing custom background removal, edge-preserving filtering, color grading, and multi-layer scene compositing.

## Module Breakdown
- **Background Removal & Masking (`src/background_removal/`):**
  - `RemoveBack.py`, `RemoveBackgroundManual.py`, `RemoveManBG.py`, `RemoveBackgroundRunningMan.py`, `RemoveBackgroundScientist.py` — Subject isolation and mask extraction.
  - `Transparent.py`, `CropManual.py` — Alpha channel transparency and manual ROI cropping.
- **Filtering & Enhancement (`src/filters/`):**
  - `BilateralFilter.py` — Edge-preserving smoothing.
  - `SharpenRunningMan.py`, `SharpenScientist.py` — Kernel-based sharpening.
  - `DarkenImage.py`, `YellowFilter.py` — Exposure adjustment and warm color grading.
- **Compositing & FX (`src/compositing/`):**
  - `AddObject.py`, `InsertCloud.py`, `BeakerLights.py`, `DesertParticles.py`, `Earthquake.py` — Object layering, lighting glow, particle overlays, and distortion effects.
- **Full Scene Compositions (`src/scenes/`):**
  - `AbandonedFactory.py`, `ManDesertShack.py`, `NukedCity.py`, `ZombieApocolypse.py` — End-to-end multi-layer visual compositions.

## Repository Structure
``text
├── src/
│   ├── background_removal/
│   ├── filters/
│   ├── compositing/
│   └── scenes/
└── README.md
``

## Tech Stack
- Python 3, OpenCV (`cv2`), NumPy, Pillow (`PIL`)