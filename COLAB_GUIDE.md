# Google Colab Training Guide - Quick Reference

## 🚀 5-Minute Setup

### Step 1: Open Notebook
Click: [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Dutchthenomad/YOLO-Notebook/blob/main/train_rugs_yolo.ipynb)

### Step 2: Enable GPU
1. Click: `Runtime` → `Change runtime type`
2. Select: `T4 GPU`
3. Click: `Save`

### Step 3: Upload Dataset
In Cell 3, you'll see:
```python
# Upload dataset zip
from google.colab import files
uploaded = files.upload()  # Click "Choose Files"
```
1. Click "Choose Files"
2. Select your dataset zip (e.g., `rugs-dataset-v2.v5-rugs-361-v3.yolov8.zip`)
3. Wait for upload (~6-8 MB, takes 1-2 minutes)

### Step 4: Extract Dataset
```python
!unzip -q 'rugs-dataset-v2.v5-rugs-361-v3.yolov8.zip'
```
This runs automatically after upload.

### Step 5: Run Training
Click: `Runtime` → `Run all`

**Wait ~40-50 minutes** (GPU training time)

### Step 6: Download Model
1. Open files panel (folder icon on left)
2. Navigate to: `runs/detect/train/weights/`
3. Right-click `best.pt` → Download
4. Save as: `rugs_yolo_v5.pt`

---

## 📊 What to Watch

### Cell 1: Environment Check
```
🖥️  Running on: Google Colab
🎮 Device: cuda
   GPU: Tesla T4
```
✅ Verify GPU is active (not CPU)

### Cell 3: Dataset Verification
```
✅ Dataset found: /content/rugs-dataset-v2.v5-rugs-361-v3.yolov8
📊 Dataset Split:
   Train: 289 images
   Valid: 49 images
   Test:  23 images
   Total: 361 images
```
✅ Verify all 361 images loaded

### Cell 6: Training Progress
```
Epoch    GPU_mem    box_loss    cls_loss    dfl_loss    Instances    Size
1/150      1.23G      1.234       0.567       1.234         45       1920
50/150     1.23G      0.234       0.123       0.456         45       1920
100/150    1.23G      0.123       0.067       0.234         45       1920
```
Watch losses decrease over time.

### Cell 7: Final Results
```
📊 Test Set Results:
   mAP50: 0.9234      ← Target: >0.90 ✅
   mAP50-95: 0.7845   ← Target: >0.75 ✅
```

---

## 🔧 Common Issues

### GPU Not Active
**Problem**: Cell 1 shows `Device: cpu`

**Fix**:
1. `Runtime` → `Change runtime type`
2. Select `T4 GPU` (not `None`)
3. `Save`
4. Re-run Cell 1

### Dataset Upload Fails
**Problem**: Upload stuck or times out

**Fix (Use Google Drive)**:
1. Upload dataset to Google Drive
2. In Cell 3, uncomment:
   ```python
   from google.colab import drive
   drive.mount('/content/drive')
   DATASET_PATH = Path('/content/drive/MyDrive/rugs-dataset-v2.v5-rugs-361-v3.yolov8')
   ```
3. Run cell

### Out of Memory
**Problem**: `CUDA out of memory` error

**Fix**: Reduce batch size in Cell 4:
```python
BATCH_SIZE = 8  # Reduce from 16 to 8
```

### Training Disconnected
**Problem**: Colab disconnects during training

**Fix**: Keep browser tab active or add keep-alive script:
```python
# Add to Cell 6 (before training)
from IPython.display import Javascript
display(Javascript('''
  function ConnectButton(){
    console.log("Connect pushed");
    document.querySelector("#top-toolbar > colab-connect-button").shadowRoot.querySelector("#connect").click()
  }
  setInterval(ConnectButton, 60000);
'''))
```

---

## ⏱️ Timeline

| Phase | Time | What Happens |
|-------|------|--------------|
| Setup | 5 min | Upload dataset, verify GPU |
| Training | 40-50 min | YOLOv8 training (150 epochs) |
| Evaluation | 5 min | Test set validation |
| Download | 2 min | Download trained model |
| **Total** | **~50-60 min** | End-to-end |

---

## ✅ Success Checklist

Before downloading model, verify:
- [ ] GPU was active (`cuda` not `cpu`)
- [ ] All 361 images loaded
- [ ] Training completed without errors
- [ ] mAP50 > 0.90
- [ ] mAP50-95 > 0.75
- [ ] `best.pt` file exists in `runs/detect/train/weights/`

---

## 📈 After Training

1. **Transfer model to server**:
   ```bash
   scp ~/Downloads/rugs_yolo_v5.pt nomad@server:/home/nomad/Desktop/CV-BOILER-PLATE-FORK/models/
   ```

2. **Test model**:
   ```bash
   cd ~/Desktop/CV-BOILER-PLATE-FORK
   .venv/bin/python3 scripts/test_yolo_model.py --model models/rugs_yolo_v5.pt
   ```

3. **A/B test vs old model**:
   ```bash
   .venv/bin/python3 scripts/run_ab_test_session.py \
     --model-v3 models/rugs_yolo_v3.pt \
     --model-v5 models/rugs_yolo_v5.pt
   ```

4. **Deploy to production** if accuracy ≥ 85%

---

**Questions?** See main README.md or open an issue.

**Ready?** Click the Colab badge and start training! 🚀
