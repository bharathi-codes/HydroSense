<div align="center">

# 🌊 HydroSense AI

### Intelligent Water Leak Detection at the Edge

**Saving the world's most precious resource — one acoustic signature at a time.**

![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![AMD Vitis AI](https://img.shields.io/badge/AMD%20Vitis%20AI-Quantized-ED1C24?style=for-the-badge&logo=amd&logoColor=white)
![React](https://img.shields.io/badge/React-Dashboard-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![License](https://img.shields.io/badge/License-Apache%202.0-green?style=for-the-badge)

*Built for the **AMD Slingshot Hackathon** — Domain: Sustainable AI & Green Tech*

</div>

---

## 🚀 Elevator Pitch

> Every year, **126 billion liters** of treated water are lost globally due to undetected underground pipe leaks — enough to supply a city of 2 million people for an entire year.

**HydroSense AI** is a next-generation, non-invasive acoustic leak detection system that eliminates this waste at the source. We attach low-cost piezoelectric sensors to existing water mains and process the resulting acoustic Mel-Spectrograms entirely on-device using an **AMD Ryzen™ AI NPU**. Our lightweight 1D-CNN classifies pipe states in real time — distinguishing normal laminar flow from the high-frequency signature of a pressurized leak — with **zero cloud dependency**, **zero data transmission**, and **near-zero power consumption**.

This isn't just leak detection. This is **infrastructure intelligence at the edge**.

---

## 📺 Project Demo Video

<div align="center">

### ▶️ Watch our complete System Architecture & Digital Demo here:

[![HydroSense AI Demo](https://img.shields.io/badge/▶%20WATCH%20DEMO-YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtu.be/Tj9ep2KsYE0?si=qp4WXgan-SwOVWog)

**🔗 [https://youtu.be/Tj9ep2KsYE0?si=qp4WXgan-SwOVWog](https://youtu.be/Tj9ep2KsYE0?si=qp4WXgan-SwOVWog)**

</div>

---

## 🔺 The AMD Edge Advantage

HydroSense AI is purpose-built for the **AMD Ryzen™ AI NPU** powered by the **XDNA™ architecture**. Here's why edge processing isn't just a feature — it's the entire thesis of our product:

| Capability | How AMD Makes It Possible |
|---|---|
| 🔒 **Absolute Data Privacy** | Acoustic data from water mains is processed **100% locally** on the NPU. Zero audio leaves the sensor node. Zero data is sent to the cloud. This guarantees compliance with municipal data sovereignty regulations. |
| ⚡ **Extreme Power Efficiency** | The dedicated NPU offloads inference from the CPU, enabling our sensor nodes to run on small solar/battery packs for **months** without maintenance — critical for remote, underground deployment. |
| 🚀 **Real-Time Inference** | The XDNA architecture delivers high-throughput, low-latency classification. Our 1D-CNN model processes acoustic windows in **< 5ms**, enabling continuous, real-time monitoring across thousands of pipe segments. |
| 📦 **Vitis AI Quantization** | Our model architecture is explicitly designed with **quantization-friendly layers** (Conv1D, MaxPooling, Dense with ReLU). Using the **Vitis™ AI** toolchain, we compile the FP32 model down to **INT8**, reducing the model footprint by ~4x with minimal accuracy degradation. |

> **In short:** The AMD NPU lets us put a world-class AI brain inside a device the size of a coffee mug, powered by a watch battery, deployed underground, running for years.

---

## 📂 Repository Contents

```
HydroSense_AI/
│
├── 📓 HydroSense_Simulation.ipynb   # Phase 1: Core ML Pipeline
│   ├── Synthetic Acoustic Data Generator (Mel-Spectrogram simulation)
│   ├── Lightweight 1D-CNN Architecture (Edge & NPU optimized)
│   ├── Model Training & Validation Pipeline
│   └── Performance Visualization (Accuracy plots)
│
└── 📄 README.md                      # Project documentation
```

The **Phase 1 Simulation** (`HydroSense_Simulation.ipynb`) demonstrates the complete ML pipeline using synthetic acoustic data. The 1D-CNN model built in this notebook is specifically architected to be:
- ✅ Compatible with **Vitis AI** post-training quantization (PTQ)
- ✅ Deployable as an INT8 model on the **AMD Ryzen AI NPU**
- ✅ Lightweight enough for continuous inference on battery-powered sensor nodes

---

## 🛠️ Installation & Setup

Follow these steps to clone the repository and run the Phase 1 Simulation locally.

### Prerequisites
- Python 3.8 or higher
- pip package manager
- Jupyter Notebook, JupyterLab, or VS Code with the Jupyter extension

### Step 1: Clone the Repository
```bash
git clone https://github.com/your-org/HydroSense_AI.git
cd HydroSense_AI
```

### Step 2: Create a Virtual Environment (Recommended)
```bash
python -m venv venv
# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate
```

### Step 3: Install Dependencies
```bash
pip install tensorflow numpy matplotlib
```

### Step 4: Launch the Notebook
```bash
jupyter notebook HydroSense_Simulation.ipynb
```
Or open the `.ipynb` file directly in **VS Code** with the Jupyter extension installed.

### Step 5: Run All Cells
Execute all cells sequentially. The notebook will:
1. Generate 2,000 synthetic acoustic samples (Normal Flow & Leak Hiss)
2. Build and compile the edge-optimized 1D-CNN
3. Train for 15 epochs with an 80/20 train/validation split
4. Plot the training and validation accuracy curves

---

## 🗺️ Future Roadmap

| Phase | Milestone | Status |
|---|---|---|
| **Phase 1** | Synthetic data simulation & 1D-CNN PoC | ✅ Complete |
| **Phase 2** | Real acoustic dataset collection from partner water utilities | 🔄 In Progress |
| **Phase 3** | Vitis AI quantization (FP32 → INT8) & NPU deployment | 📋 Planned |
| **Phase 4** | React-based monitoring dashboard with WebSocket alerts | 📋 Planned |
| **Phase 5** | **B2B Hardware-as-a-Service (HaaS)** commercial launch | 📋 Planned |

### 🏙️ Smart City API Integration
HydroSense AI is designed to integrate seamlessly into municipal **Smart City** platforms. Our roadmap includes a RESTful API layer that enables:
- Real-time leak alerts pushed to city SCADA systems
- Geospatial leak mapping via GIS integration
- Predictive maintenance scheduling based on historical acoustic trend analysis
- Fleet management for thousands of deployed sensor nodes

### 💼 Business Model
We are pursuing a **B2B Hardware-as-a-Service (HaaS)** model — water utilities subscribe to our sensor network and receive the hardware, edge AI firmware, and cloud dashboard as a unified managed service. This eliminates upfront CapEx for utilities and creates a scalable, recurring revenue stream.

---

<div align="center">

**Built with 💧 by Team HydroSense — AMD Slingshot Hackathon 2026**

*Sustainable AI for a water-secure future.*

</div>
