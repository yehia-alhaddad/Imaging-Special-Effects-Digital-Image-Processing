# Imaging Special Effects & Digital Image Processing

A collection of Python scripts for digital image processing, compositing, and special effects, developed for the Imaging and Special Effects module.

## Scripts Overview

### Background Removal & Masking
- `RemoveBack.py`, `RemoveBackgroundManual.py`, `RemoveManBG.py` — Manual and mask-based background removal.
- `RemoveBackgroundRunningMan.py`, `RemoveBackgroundScientist.py` — Subject isolation for specific scene assets.
- `Transparent.py` — Alpha channel and transparency processing.
- `CropManual.py` — Manual region-of-interest cropping.

### Filtering & Enhancement
- `BilateralFilter.py` — Edge-preserving smoothing using a bilateral filter.
- `DarkenImage.py` — Brightness/exposure reduction.
- `YellowFilter.py` — Color grading with a warm/yellow tint.
- `SharpenRunningMan.py`, `SharpenScientist.py` — Kernel-based image sharpening.

### Scene Compositing & Special Effects
- `AddObject.py`, `InsertCloud.py` — Layering and compositing objects and clouds into base scenes.
- `BeakerLights.py` — Lighting and glow effects.
- `DesertParticles.py` — Particle overlay effects.
- `Earthquake.py` — Motion/shake distortion effects.
- `AbandonedFactory.py`, `ManDesertShack.py`, `NukedCity.py`, `ZombieApocolypse.py` — Multi-layer post-apocalyptic scene compositions.

## Tech Stack
- Python 3
- OpenCV (`cv2`), NumPy, Pillow (PIL)
