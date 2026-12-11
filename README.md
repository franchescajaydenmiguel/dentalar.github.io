# Dental Micro-CT XR Explorer (`dentalar.github.io`)

Dental X BME MicroCT Project — Augmented Reality Gallery of Teeth Samples built with **Google XR Blocks**, **Three.js**, and **WebXR**.

Live site: [Dental Micro-CT XR Explorer](https://franchescajaydenmiguel.github.io/dentalar.github.io/)

---

## 🔬 Dataset Overview (Sample S2428)

* **Original Format**: 1,834 DICOM slices (`.DCM;1`)
* **Raw Dataset Size**: ~1.50 GB (818 KB / slice)
* **Image Matrix**: 680 × 600 pixels, 16-bit signed integer (`int16`)
* **Spatial Resolution**: 0.013 mm × 0.013 mm (isotropic 13 µm)
* **Slice Thickness**: 0.013 mm (total physical height: ~23.92 mm)
* **Intensity Range**: -7,476 to +32,767 HU equivalent (dense enamel and dentin)

---

## ⚡ Data Compression & Shrinking Pipeline

Because 1.5 GB exceeds GitHub Pages recommended limits, we preprocess the scan with [`scripts/convert_dicom.py`](scripts/convert_dicom.py):

1. **Z-Axis Subsampling (`--stride 8`)**:
   - Takes every 8th slice, reducing slice count from 1,834 to 230 slices.
   - Retains a sub-millimeter depth increment of **0.104 mm**, ensuring smooth cross-section scrubbing across the entire 24 mm tooth.
2. **Spatial Downscaling (`--scale 0.5`)**:
   - Resamples each slice from 680×600 to 340×300 (a 4× area reduction).
   - Preserves fine anatomical structures (enamel boundary, dentin-enamel junction, root pulp canals).
3. **Calibrated Density Normalization**:
   - Normalizes raw 16-bit CT values into 8-bit grayscale across [0, 28000].
   - Compresses slices into optimized PNG format (~52 KB per slice).
4. **Compression Results**:
   - **Original Dataset**: ~1,500 MB (1.5 GB)
   - **Compressed Dataset**: **12.05 MB** (**>99.2% reduction**)
   - Full dataset loads in seconds and fits well within GitHub Pages limits.

### Running the Slice Converter
```bash
py scripts/convert_dicom.py --input_dir "S2428" --stride 8 --scale 0.5 --format png
```

---

## S2428 anatomical model

The viewer uses the approved Enhanced S2428 surface in `data/tooth_anatomy_enhanced.glb`. The 58.5 MB GLB contains about 4.72 million triangles. Meshopt compression preserves the approved Enhanced positions and normals exactly. The triangle indices and pulp geometry match the previous release. The model retains the original anatomical colors and crown-up orientation. Three.js 0.186.0 loads its matching Meshopt decoder from the existing pinned CDN import map.

The three layers can be shown, hidden, or adjusted independently. Drag the tooth with the left mouse button or use the rotation buttons and slider. Use the XR Blocks simulator mouse controls to change the view. **Recenter** returns the tooth to its starting placement. **Reset All** also restores layer and CT controls.

The original anatomical and five-layer GLBs are retained. The other research models and source scans are kept locally. The Enhanced model was selected for its smoother external surface. The previous release and research models remain recoverable locally and in Git history where previously tracked. GitHub Pages serves the viewer as static files. Asset paths are relative to the site, including when it is hosted in a repository subdirectory.

## 🥽 WebXR & XR Blocks Architecture

The web viewer leverages Google's **XR Blocks** SDK and **Three.js**:

* **Retained Spatial UI (`UICard`)**:
  - A world-space, glassmorphic floating control panel built with XR Blocks' flexbox system.
  - Available during immersive WebXR sessions with direct raycasting and hand pinch interaction. Desktop and mobile use the on-screen controls.
* **Dual Sliders**:
  1. **Depth Slice Slider (`UISlider`)**: Smoothly traverses through depth from crown to root (0.104 mm per step). The 3D slice plane physically glides up and down inside the anatomical bounding cage.
  2. **Density / Window Level Slider (`UISlider`)**: Adjusts density thresholding and contrast midpoint in real time on the GPU. Allows dynamic filtering from soft tissue and background wax to hard dentin and mineralized enamel.
  3. **Window Width Slider (`UISlider`)**: Tunes CT contrast windowing.
* **GPU Density Shader**:
  - Double-sided custom fragment shader evaluating scalar intensity in real-time.
  - Includes a **False-Color Heatmap mode** (soft tissue in blue, dentin in amber, dense enamel in bright white).
* **Cross-Platform Responsive HUD**:
  - Provides bidirectional synchronization between the 3D XR Blocks Spatial UI and a 2D HTML/CSS on-screen overlay for phone, tablet, and desktop viewers.

---

## 🚀 Running Locally

```bash
# Start a local web server
python -m http.server 8000 --bind 127.0.0.1

# Open in browser
http://localhost:8000
```
