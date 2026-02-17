# Comparison of Clustering Methods for Crop-Growth Analysis Using Multi-Temporal NDVI  
## Spectral vs OPTICS

📄 Type: Research / Conference Paper  
🌍 Domain: Remote Sensing, Machine Learning, Precision Agriculture  
📊 Focus: Unsupervised clustering of multi-temporal NDVI for crop growth analysis  

---

## 📌 Overview

This repository contains the research work and materials for the paper:

"Comparison of Clustering Methods for Crop-Growth Analysis Using Multi-Temporal NDVI: Spectral vs OPTICS"

The study presents a comparative analysis of graph-based Spectral Clustering and density-based OPTICS for identifying crop growth patterns using multi-temporal NDVI satellite imagery from irrigated agricultural fields. The goal is to understand how different unsupervised clustering paradigms capture field-scale zones versus fine-scale variability in vegetation vigor.

---

## 🎯 Problem Statement

Accurate characterization of spatial and temporal variability in crop growth is essential for precision agriculture and irrigation management. However, labeled ground truth data is expensive and difficult to collect at scale. This work explores unsupervised clustering as a practical alternative to analyze multi-temporal NDVI data and compares two fundamentally different approaches:

- Spectral Clustering (graph-based)  
- OPTICS (density-based)  

The objective is to understand their strengths, limitations, and suitability for different agricultural monitoring tasks.

---

## 🗂️ Dataset

- Region: Southeast Wyoming, USA  
- Fields:  
  - Field 1: Full center-pivot irrigation field  
  - Field 2: Half-pivot irrigation field  
- Crop: Alfalfa hay  
- Dates:  
  - June 11, 2024 (Early growth)  
  - June 20, 2024 (Peak vegetative growth)  
  - September 8, 2024 (Late season / senescence)  
- Spatial Resolution: 30 m (Landsat 8)  
- Data: Satellite-derived NDVI (rescaled to [-1, 1])  

Each pixel is represented using a 3D multi-temporal feature vector:

x_i = [NDVI_1, NDVI_2, NDVI_3]

to capture crop growth dynamics over time.

---

## ⚙️ Methodology

### 1. Preprocessing
- Load NDVI rasters as float32 arrays  
- Mask non-vegetated and invalid pixels  
- Standardize features using Z-score normalization  
- Stack multi-temporal NDVI into a 3D feature space  

### 2. Spectral Clustering (Graph-Based)
- Build similarity graph using RBF kernel  
- Compute normalized graph Laplacian  
- Perform eigen decomposition  
- Use eigengap heuristic to estimate optimal number of clusters (k ≈ 4–5)  
- Apply K-means in spectral embedding space  

### 3. OPTICS (Density-Based)
- Use Euclidean distance in standardized multi-temporal space  
- Compute core distance and reachability distance  
- Generate reachability plot  
- Extract clusters using xi method  
- Automatically handle noise and varying density regions  

### 4. Evaluation
- Compare spatial cluster maps across dates  
- Use Intersection-over-Union (IoU) to measure overlap between methods  
- Analyze stacked multi-temporal results to study seasonal stability of clusters  

---

## 📊 Key Results & Insights

- Spectral Clustering:
  - Produces smooth, spatially coherent, and interpretable field-scale zones  
  - Best suited for strategic management zone delineation  
  - Highlights stable, season-long productivity patterns  

- OPTICS:
  - Produces more fragmented clusters  
  - Captures fine-scale variability, micro-stress regions, and boundary effects  
  - Best suited for diagnostic and exploratory analysis  

- The overlap between Spectral and OPTICS cluster maps is ~55%, showing they capture complementary aspects of crop growth variability.

- Stacked multi-temporal analysis shows:
  - Spectral Clustering emphasizes stable seasonal zones  
  - OPTICS remains sensitive to persistent micro-variability  

---

## 🧠 Main Conclusion

Graph-based and density-based clustering approaches offer complementary strengths for multi-temporal NDVI analysis.  
- Use Spectral Clustering for long-term, field-scale management decisions.  
- Use OPTICS for detecting fine-grained anomalies and localized variability.  

Rather than competing, these methods together support a multi-scale, data-driven precision agriculture framework.

---

## 📁 Repository Contents

- Agri_Paper.pdf – Full research paper  
- figures/ – Plots, cluster maps, IoU matrices (optional)  
- supplementary/ – Additional material (optional)  

---

## 📄 Paper

Title: Comparison of Clustering Methods for Crop-Growth Analysis Using Multi-Temporal NDVI: Spectral vs OPTICS  
Authors: Srikari Shasi Patel, **Kuricheti Prerana**, Sajith Variyar V. V., Ramesh Sivanpillai  
Affiliations:  
- Amrita School of Artificial Intelligence, Amrita Vishwa Vidyapeetham, India  
- Wyoming GIS Center, University of Wyoming, USA  




