# YOLO Training Notebook for Rugs.fun

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Dutchthenomad/YOLO-Notebook/blob/main/train_rugs_yolo.ipynb)

**Train YOLOv8 model to detect game elements in Rugs.fun gameplay**

## 🎯 Quick Start - Google Colab (Recommended)

1. **Click "Open in Colab" badge above** ☝️
2. **Enable GPU**: Runtime → Change runtime type → T4 GPU
3. **Upload dataset**: When prompted in Cell 3, upload your dataset zip
4. **Run all cells**: Runtime → Run all
5. **Wait ~40-50 minutes** for training to complete
6. **Download trained model**: `best.pt` from files panel

## 📊 Dataset Requirements

**Dataset Format**: YOLOv8
- **361 images** (289 train / 49 valid / 23 test)
- **9 classes**: BET AMOUNT, COUNTDOWN, PNL, PRESALE, Price, RUGGED, SIDE BET, WALLET, WON
- **Image size**: 1920x1080 (game resolution)

**Where to get dataset**:
- Export from Roboflow in YOLOv8 format
- Or use your pre-annotated dataset at: `/home/nomad/rugs_training_data/rugs-dataset-v2.v5-rugs-361-v3.yolov8`

## 🚀 Training Configuration

- **Model**: YOLOv8n (nano) - fastest for real-time inference
- **Epochs**: 150 with early stopping (patience=20)
- **Batch Size**: 16 (GPU) or 4 (CPU)
- **Image Size**: 1920x1920
- **Augmentation**: Strong (HSV, scale, flip) to prevent overfitting

## 📈 Expected Results

**Training Time**:
- **GPU (Colab T4)**: ~40-50 minutes
- **CPU**: ~37 minutes (not recommended)

**Expected Accuracy** (361 images):
- Price: 96%+
- Wallet Balance: 93%+
- PNL: 75-80%
- Bet Amount: 70%+
- Countdown: 60-70%
- Rugged: 65-75%

## 📝 Local Training (Alternative)

If you prefer to train locally:

```bash
# Clone repo
git clone https://github.com/Dutchthenomad/YOLO-Notebook.git
cd YOLO-Notebook

# Install dependencies
pip install -r requirements.txt

# Open notebook in Jupyter or VS Code
jupyter notebook train_rugs_yolo.ipynb
# OR
code train_rugs_yolo.ipynb
```

## 🔧 Troubleshooting

**Issue: Out of GPU Memory**
- Reduce batch size in Cell 4: `BATCH_SIZE = 8`

**Issue: Dataset upload fails**
- Use Google Drive mount instead (instructions in Cell 3)
- Or upload smaller zip without test images

**Issue: Training too slow**
- Verify GPU is enabled: `Runtime → Change runtime type → T4 GPU`
- Check GPU is active in Cell 1 output

**Issue: Model accuracy too low**
- Collect more training data (target: 500+ images)
- Ensure balanced class distribution
- Increase epochs: `epochs: 200`

## 📚 Documentation

- **Colab Training Guide**: See `docs/COLAB_TRAINING_GUIDE.md` (in main CV-BOILER-PLATE repo)
- **Dataset Annotation**: See `docs/STRATEGIC_ANNOTATION_GUIDE.md`
- **Project Context**: See main repo at [CV-BOILER-PLATE-FORK](https://github.com/Dutchthenomad/CV-BOILER-PLATE-FORK)

## 📊 After Training

Once training completes:

1. **Download model**: Get `best.pt` from Colab files panel
2. **Test on screenshots**: Use trained model for inference
3. **A/B test**: Compare new model vs previous version
4. **Deploy**: Integrate into game automation pipeline

## 🎮 About Rugs.fun

Rugs.fun is a multiplayer game where players predict price movements. This YOLO model detects game elements (price, balance, buttons) to enable automated gameplay analysis and bot development.

## 📄 License

MIT License - See main CV-BOILER-PLATE project

## 🤝 Contributing

This is a personal training notebook. For the full game automation framework, see [CV-BOILER-PLATE-FORK](https://github.com/Dutchthenomad/CV-BOILER-PLATE-FORK).

---

**Ready to train?** Click the "Open in Colab" badge at the top! 🚀
