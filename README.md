# 🌿 Leaflytic — Plant Disease Prediction

A complete, end-to-end **Machine Learning + Flask web app** that predicts plant
leaf diseases from a photo. Upload a leaf image on a polished HTML/CSS web
interface and get an instant diagnosis, confidence score, treatment
recommendation, and a searchable history — all backed by a trained
scikit-learn model and a SQLite database.

---

## ✨ Features

- 🧠 **ML-powered prediction** — a `RandomForestClassifier` trained on
  handcrafted image features (color statistics, histograms, texture/edge
  energy, spot-anomaly ratio).
- 🌐 **Attractive web UI** — custom HTML5 + hand-written CSS (no frontend
  framework), drag-and-drop upload, live image preview, animated confidence
  bars, and a responsive botanical design system.
- 🗄️ **SQLite database** — every prediction is logged (image, predicted
  class, confidence, severity, timestamp) and browsable on a History page.
- 📊 **Full probability breakdown** — see the confidence for every disease
  class, not just the top prediction.
- 🖼️ **Included dataset** — a ready-to-use synthetic leaf-image dataset
  (5 classes, 300 images) so the whole project **runs immediately, offline**.
  Swap in a real dataset (e.g. PlantVillage) any time — see below.
- 🩺 **Actionable results** — each diagnosis includes a plain-language
  description and a recommended treatment/action.

---

## 🗂️ Project Structure

```
plant-disease-prediction/
├── app.py                     # Flask application (routes, upload handling)
├── requirements.txt
├── README.md
│
├── dataset/
│   ├── generate_dataset.py    # Creates the synthetic offline dataset
│   └── train/                 # Leaf images, organized by class
│       ├── Healthy/
│       ├── Bacterial_Blight/
│       ├── Leaf_Spot/
│       ├── Powdery_Mildew/
│       └── Rust/
│
├── model/
│   ├── features.py            # Image -> feature vector extraction
│   ├── train_model.py         # Trains & saves the RandomForest model
│   ├── plant_disease_model.pkl # Trained model (generated)
│   ├── labels.json            # Class list (generated)
│   └── disease_info.json      # Description/treatment per class (generated)
│
├── database/
│   ├── db.py                  # SQLite helper functions
│   └── plant_disease.db       # Prediction history (generated at runtime)
│
├── templates/                 # Jinja2 / HTML templates
│   ├── base.html
│   ├── index.html             # Upload / scan page
│   ├── result.html            # Prediction result page
│   ├── history.html           # Prediction history table
│   └── about.html             # How-it-works / model info
│
└── static/
    ├── css/style.css          # Full design system
    ├── js/main.js             # Upload preview / drag-drop UX
    └── uploads/                # Uploaded leaf images are stored here
```

---

## ⚙️ How It Works

1. **Upload** — the user drops/selects a leaf photo on the home page.
2. **Feature extraction** (`model/features.py`) — the image is resized to
   128×128 and converted into a 33-value feature vector: per-channel color
   mean/std, color histograms, edge-texture energy, and a "spot anomaly"
   ratio that captures brown/white blotches against green leaf tissue.
3. **Prediction** — the vector is scaled and passed through a `RandomForest`
   (300 trees) trained in `model/train_model.py`, returning a class +
   confidence score for all 5 disease categories.
4. **Logging** — the result is saved to `database/plant_disease.db`
   (SQLite) via `database/db.py`.
5. **Display** — `result.html` shows the diagnosis, a confidence bar,
   severity badge, description, recommended action, and the full
   probability breakdown across all classes.

---

## 🚀 Getting Started

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Generate the dataset (already included, but regenerate anytime)

```bash
python dataset/generate_dataset.py
```

This creates 300 synthetic leaf images across 5 classes under
`dataset/train/`, so the project works fully offline without needing to
download anything.

### 3. Train the model

```bash
python model/train_model.py
```

This extracts features from every image, trains the RandomForest
classifier, prints an accuracy report, and saves:
- `model/plant_disease_model.pkl`
- `model/labels.json`
- `model/disease_info.json`

### 4. Run the web app

```bash
python app.py
```

Then open **http://127.0.0.1:5000** in your browser. 🎉

---

## 🔁 Using a Real Dataset (recommended for real-world accuracy)

The included dataset is **synthetic** (procedurally generated leaf-like
images) purely so the project is runnable end-to-end without internet
access. For real diagnostic accuracy, swap it out for an actual labeled
leaf dataset such as:

- **PlantVillage** — https://www.kaggle.com/datasets/emmarex/plantdisease
- Any other labeled leaf-disease image collection

**Steps:**
1. Replace the folders under `dataset/train/` with your real classes, e.g.:
   ```
   dataset/train/Tomato_Healthy/*.jpg
   dataset/train/Tomato_Bacterial_Spot/*.jpg
   dataset/train/Tomato_Late_Blight/*.jpg
   ...
   ```
2. Update the `DISEASE_INFO` dictionary in `model/train_model.py` with
   descriptions/recommendations for your new class names.
3. Re-run:
   ```bash
   python model/train_model.py
   ```
4. Restart `app.py` — no other code changes required.

> 💡 Tip: for even higher accuracy on real photographs, consider swapping
> the handcrafted-feature `RandomForest` in `model/train_model.py` for a
> CNN (e.g. using TensorFlow/Keras or PyTorch) trained directly on the raw
> images. The Flask app, database, and UI layers don't need to change —
> only `model/features.py` (feature extraction) and how `app.py` loads/
> calls the model.

---

## 🖥️ Pages

| Page | Route | Description |
|---|---|---|
| Scan | `/` | Upload a leaf photo for diagnosis |
| Result | `/predict` (POST) | Shows prediction, confidence, treatment |
| History | `/history` | Table of all past scans, with a per-class stats strip |
| About | `/about` | Explains the pipeline, model, and recognized diseases |

**API**
- `GET /api/stats` — JSON summary of total scans and per-class counts.

---

## 🌱 Recognized Disease Classes

| Class | Severity | Signature |
|---|---|---|
| Healthy | None | Uniform color, no anomalies |
| Bacterial Blight | High | Angular, water-soaked lesions along veins |
| Leaf Spot | Medium | Circular brown/tan spots |
| Powdery Mildew | Medium | Pale powdery fungal film |
| Rust | High | Orange-brown pustules |

---

## 🛠️ Tech Stack

- **Backend:** Python 3, Flask
- **ML:** scikit-learn (`RandomForestClassifier`), Pillow (image processing)
- **Database:** SQLite
- **Frontend:** HTML5, hand-authored CSS (Fraunces + Work Sans + JetBrains Mono), vanilla JS

---

## 📌 Notes

- Model accuracy on the bundled synthetic dataset is high (~100%) simply
  because the synthetic images are procedurally distinct — this validates
  that the **pipeline** works correctly. Real-world accuracy will depend on
  the quality/size of whatever dataset you train on (see the section above).
- Uploaded images are stored in `static/uploads/`; the SQLite database file
  is created automatically the first time you run `app.py`.
- Max upload size is 8MB; accepted formats are JPG, PNG, and WEBP.

---

## 📄 License

Free to use and modify for learning, coursework, or personal projects.
