# Training your own model

Optional. You only need this to improve or adapt the vision model. Running CalvingCatcher does **not** need it.

> 🤗 **All information about the models** (weights, benchmarks, train script) is on Hugging Face: **<https://huggingface.co/CowcatcherAI>**

## Steps

1. Collect images (the **Export** button on AI Detector's Recordings page downloads your detections as a ZIP).
2. Label them in YOLO format (class + box per `.txt` file) with any annotation tool. Classes: `waterbag`, `legs`, `head`, `body`, `calf`.
3. Copy `dataset.example.yaml` to `dataset.yaml` and set `path`.
4. Install and train:

```powershell
pip install ultralytics
python train.py
```

The best weights end up in `runs/detect/train*/weights/best.pt`. Put that file (or its URL) in the `yolo.model` field of your [config.json](../config.json).

## What `train.py` sets

| Setting | Value | Meaning |
| :-- | :-- | :-- |
| base model | `yolo26m.pt` | Medium-sized Ultralytics YOLO: good balance of speed and accuracy |
| `imgsz` | 960 | Training image size. Check the model card on Hugging Face for the size a published model was trained at |
| `epochs` / `patience` | 70 / 20 | Training stops early after 20 epochs without improvement |
| `batch` | 8 | Lower it if you run out of GPU memory |
| `close_mosaic` | 10 | Mosaic is switched off for the last 10 epochs |
| `fraction` | 1.0 | Use less (e.g. `0.05`) for a quick test run |
| `workers` | 0 | Most stable on Windows |
| augmentation | rotate 22.5°, scale ±50%, flip 50%, hue/saturation, mosaic; no shift, no brightness change | Robust to camera angle without distorting the calving scene |

## Notes

- Datasets from farms are **private** and not published. Only models, scripts and annotation rules are open.
- Models are AGPL-3.0 (inherited from Ultralytics).
- More background: the [Research page](https://jacobsfarm.github.io/website/research/).
