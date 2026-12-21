# UrbanQuality AI: Automated Urban Space Quality Mapping

An end-to-end system for the quantitative visual assessment of urban fabric, integrating Computer Vision (DINOv2, CLIP, YOLO/ALPR), Geographic Information Systems (GIS), and spatial data analytics.

---

## 📌 About the Project

This project provides tools for data-driven identification of areas requiring revitalization. Using a fine-tuned DINOv2 Vision Transformer multi-head architecture and a geospatial processing pipeline, the system evaluates street-level and spherical (360°) imagery across six psycho-social categories (trained on Place Pulse 2.0):

- Safer  
- Wealthier  
- More Beautiful  
- Livelier  
- Less Depressing  
- Less Boring  

The system enables consistent, repeatable visual assessment across large areas—applying a uniform scale faster and at lower cost than manual audits, with a particular focus on degraded and post-industrial sites.

---

## 🏗️ Tool Ecosystem

The project is organized into two repositories:

### ⚙️ [UQ Training Engine](https://github.com/UrbanQuality-AI/uq-training-engine)
CLI training and hyperparameter optimization engine (`uq_training_engine`, commands `train` and `optuna`). Trains a multi-head ViT (`timm`, default `vit_base_patch14_reg4_dinov2.lvd142m`) using pairwise ranking loss combined with auxiliary Smooth L1 regression to TrueSkill targets (fitted from training splits to avoid leakage), separate backbone/head learning rates under `OneCycleLR`, Optuna (TPE) tuning, and per-epoch Bradley-Terry calibrators (0–100 scale).

### 🖥️ [UQ Desktop Processor](https://github.com/UrbanQuality-AI/uq-desktop-processor)
PySide6 desktop application (GUI) and reusable Python library (`uq_desktop_processor`) for operational deployment:

- Rural Postman drive routing (OR-Tools SCIP on OSMnx graphs) and road sampling (GeoJSON / GPKG)  
- Street-level imagery downloads and GPS-synced panorama extraction from drive video (`.mp4` / `.insv` + GPX)  
- Multi-pass 360° anonymization (faces, vehicles, and vehicle-scoped license plates with EXIF preservation)  
- Diagonal perspective view cropping, CLIP street-view prefiltering, DINOv2 scoring, and GeoPackage (`GPKG`) export  

---

## 🚀 Project Workflow

1. **Model Training & Calibration**  
   Fit TrueSkill rankings, train or tune the multi-head DINOv2 backbone (`train` / `optuna`), and export checkpoints with Bradley-Terry win-rate calibrators.

2. **Route Optimization & Sampling**  
   Solve the Rural Postman Problem with OR-Tools SCIP on cleaned OSMnx drive graphs (dropping motorways/trunks and penalizing U-turns) to export GPX routes, or generate spacing-based sampling points.

3. **Data Acquisition & Anonymization**  
   Download street-level imagery from Mapillary or capture your own geotagged panoramas from field video + GPX, then blur faces and license plates across full-frame and seam-wrapping sliding tiles.

4. **View Cropping, Prefiltering & Export**  
   Reproject panoramas into four diagonal perspective views, drop non-street frames with CLIP, score views with DINOv2, and write GPS-linked GeoPackage layers.

---

## 🛠️ Tech Stack

### Artificial Intelligence
- Python (3.12–3.14)  
- PyTorch 2.x (CUDA)  
- DINOv2 (`timm`)  
- OpenAI CLIP  
- Ultralytics YOLO & `fast-alpr` (ONNX Runtime)  
- Optuna  
- TrueSkill  

### Geoinformatics
- GeoPandas  
- OSMnx  
- Shapely  
- Pyogrio & Fiona  
- OR-Tools (SCIP), `gpxpy`, `pydeck`  

### Data Science
- Pandas & NumPy  
- SciPy  
- Scikit-learn  

### Software Engineering
- PySide6 (Qt)  
- Pillow, OpenCV (headless), `piexif`, `py360convert`  
- Poetry & MkDocs  
- `mypy`, Ruff, Black, pre-commit  
- GitHub Actions (CI/CD)  

---

## 📈 Research Aspect

The primary research objective is adapting ViT perception models to degraded urban environments and translating pairwise comparisons into spatial GIS layers. Evaluation combines pairwise accuracy, exploratory rank correlation against TrueSkill (Spearman ρ, via optional --trueskill-json or --votes-csv), reference runs on a dual Tesla T4 (2× T4, Kaggle) setup, and qualitative spatial checks.

Diagnostic attention-rollout and aesthetics-attribution panels comparing high- and low-scoring street views (stacked for readability):

<p align="center">
  <img src="images/attention_high_score_katowice.png" width="850" alt="DINOv2 attention and aesthetics attribution — highest-scored frame">
</p>

<p align="center">
  <img src="images/attention_low_score_katowice.png" width="850" alt="DINOv2 attention and aesthetics attribution — lowest-scored frame">
</p>

The attribution maps show a **positive aesthetics signal** driven primarily by well-maintained urban greenery and street trees, contrasted with a **negative signal** over neglected facades, graffiti, and construction or repair zones[cite: 1, 2].

---

## 📸 Screenshots

### GUI Processor Interface
A desktop application for managing the data processing pipeline, from route planning and video/street-level ingestion to anonymization, CLIP prefiltering, and DINOv2 inference.

<p align="center">
  <img src="images/gui.png" width="800" alt="GUI Processor Interface">
</p>

---

### Spatial Analysis Result (Los Angeles — *More Beautiful*)
Metro-scale spatial analysis generated from 69,595 street-level sampling points:

<p align="center">
  <img src="images/la_results.png" width="800" alt="Los Angeles spatial analysis — More Beautiful">
</p>

- High visual scores cluster in wealthier, greener areas such as Beverly Hills
- Strongly negative scores align with heavy-industrial corridors around the airport and especially **Vernon** (predominantly industrial with minimal residential fabric)

Zoomed-in view of Downtown Los Angeles illustrating fine-grained intra-district contrast:

<p align="center">
  <img src="images/downtown_results.png" width="800" alt="Downtown Los Angeles spatial analysis — More Beautiful">
</p>

- Clear internal split between the maintained commercial/civic core and distressed pockets such as **Skid Row** and major freeway corridors[cite: 4]

---

<p align="center">
  <img src="images/icon.png" width="500" alt="UrbanQuality AI Icon">
</p>
