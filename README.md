# DataQuality AI (ByteFlow) ⚡

![Status](https://img.shields.io/badge/Status-Active-success)
![Tech](https://img.shields.io/badge/Stack-React_|_Python_|_GenAI-blue)

**DataQuality AI** is a GenAI-powered platform designed to automate data governance and risk analysis. Unlike traditional tools that rely on rigid rules, this system uses **Large Language Models (LLMs)** to semantically understand data, detect anomalies, and suggest automated cleaning operations through a conversational interface.

## 🚀 Key Features

* **🧠 GenAI Analyst:** A conversational AI assistant (`llm_agent.py`) that interprets natural language queries about your dataset.
* **📊 Dynamic Quality Gauge:** Real-time visualization of dataset health scores based on completeness, accuracy, and consistency.
* **🛡️ Automated Risk Detection:** Identifies missing values, outliers, and PII (Personally Identifiable Information) leaks automatically.
* **💡 Smart Recommendations:** Suggests actionable fixes (e.g., "Impute missing ages with median") which users can apply with one click.
* **📂 Drag-and-Drop Analysis:** Seamless file upload (`.csv`) with instant profiling.

## 🛠️ Tech Stack

* **Frontend:** React.js, Chart.js (for visualizations), CSS Modules.
* **Backend:** Python (Flask/FastAPI), Pandas, OpenAI/LangChain (for LLM logic).
* **AI Engine:** Custom prompt engineering for data context awareness.

## 📂 Project Structure

```text
DataQuality-AI/
├── backend/             # Python server & AI logic
│   ├── app.py           # API Entry point
│   ├── llm_agent.py     # GenAI Context Engine
│   ├── scoring.py       # Quality Score Algorithms
│   └── requirements.txt # Python dependencies
├── frontend/            # React User Interface
│   ├── src/components/  # UI Widgets (Chat, Gauge, Charts)
│   └── public/          # Static assets
└── sample_data/         # Test datasets
```

## ⚡ Getting Started

### Prerequisites
* Node.js & npm
* Python 3.8+

### 1. Setup Backend
```bash
cd backend
pip install -r requirements.txt
# Create a .env file and add your API keys
python app.py
```

### 2. Setup Frontend
```bash
cd frontend
npm install
npm start
```
