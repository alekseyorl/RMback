# RemBG — local batch background removal (v1..v3)

This workspace contains a small local tool to remove backgrounds from product photos.

Quick summary of branches in this repo:
- `remove_bg.py` — original simple script using BRIA library (replaced with rembg fallback).
- `remove_bg_v2.py` — improved pipeline with simple alpha refinement and folder-preserving batch.
- `remove_bg_v3.py` — quality-first pipeline (produces trimaps and annotations for high-quality matting). GUI helper `gui_annotator.py` helps collect scribbles.

Getting started (Windows PowerShell)
1. Create & activate venv
```powershell
Set-Location -Path 'C:\Users\lexal\OneDrive\Рабочий стол\RemBG'
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
```
2. Install requirements (GPU)
```powershell
python -m pip install -r requirements.txt
# If you have CUDA and want ONNX GPU support, ensure you have a compatible NVIDIA driver + CUDA toolkit.
# The repository already includes onnxruntime-gpu in requirements but pip will pick the wheel that matches your environment.
```

3. Run v3 pipeline on a folder
```powershell
python remove_bg_v3.py --input path\to\images
```

4. Use the annotator GUI to correct problem images and collect scribbles (FG/BG)
```powershell
python gui_annotator.py
```

Notes & next steps
- `remove_bg_v3.py` currently uses `rembg` for segmentation and generates adaptive trimaps into `<input>_annotations/` next to the input folder. These trimaps are useful to run a high-quality matting model (GCA/MODNet) later.
- If you want, I will integrate a local ONNX matting model (GCA) and run it on the trimaps to produce improved alpha mattes. This requires downloading the ONNX model weights (I can automate that) and wiring the inference which depends on the model's input/output signature.

If anything is unclear or you want me to proceed with ONNX matting integration (GCA), tell me and I'll continue.
