# MADDIS — Requirements Specification

## Multi-Agent Drug Discovery Intelligence System

---

## 1. Project Overview

**MADDIS** is a fully autonomous, AI-powered drug discovery platform that uses a multi-agent architecture to replicate and accelerate the entire 9-phase drug discovery pipeline — from target selection to lead optimization — in hours instead of years.

**Problem Statement:**
Drug discovery in India takes 10–15 years and costs ₹5,000–8,000 crores ($600M–$1B) per approved drug, with a 90% failure rate in clinical trials. India's pharmaceutical sector — the world's 3rd largest by volume — still depends heavily on manual, sequential, and siloed workflows. There is no unified, AI-native platform that orchestrates these stages intelligently, autonomously, and affordably — especially one accessible to Bharat's academic labs, startups, and public health institutions.

---

## 2. Functional Requirements

### 2.1 Multi-Agent Autonomous System
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-01 | The system SHALL deploy 7 specialized autonomous AI agents (Molecular Designer, Docking Specialist, ADMET Predictor, Synthesis Planner, Literature Miner, Validation Critic, Data Scientist) | High |
| FR-02 | Agents SHALL communicate via an asynchronous message bus using a publish-subscribe pattern | High |
| FR-03 | The Validation Critic agent SHALL implement a consensus mechanism to cross-validate results from all other agents | High |
| FR-04 | Each agent SHALL operate independently and be capable of parallel execution | High |

### 2.2 LLM-Orchestrated Research Planning (Gemini 3)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-05 | The Gemini 3 LLM Orchestrator SHALL generate natural language research plans for drug discovery campaigns | High |
| FR-06 | The orchestrator SHALL intelligently sequence agent tasks based on research goals | High |
| FR-07 | The orchestrator SHALL interpret intermediate results and adapt strategy in real-time | High |
| FR-08 | The orchestrator SHALL provide natural language explanations of all results | Medium |

### 2.3 AI Molecular Generation Engine
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-09 | The Molecular Designer agent SHALL generate novel drug-like molecules using Reinforcement Learning (PPO) with multi-objective rewards | High |
| FR-10 | The system SHALL support Variational Autoencoder (VAE) generation for latent space exploration | High |
| FR-11 | The system SHALL support Genetic Algorithm-based generation with custom fitness functions | High |
| FR-12 | The system SHALL support fragment-based generation for scaffold hopping | Medium |
| FR-13 | A pre-trained LSTM model SHALL be available for SMILES sequence generation | High |

### 2.4 Physics-Based Molecular Docking
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-14 | The Docking Specialist agent SHALL integrate AutoDock Vina for physics-based docking | High |
| FR-15 | The system SHALL perform binding site detection and cavity analysis | High |
| FR-16 | The system SHALL predict 3D binding poses and compute energy scores (kcal/mol) | High |

### 2.5 ADMET Prediction
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-17 | The ADMET Predictor agent SHALL use Graph Neural Networks (GNN) for molecular property prediction | High |
| FR-18 | The system SHALL predict Absorption, Distribution, Metabolism, Excretion, and Toxicity properties | High |
| FR-19 | The system SHALL assess hERG cardiac toxicity risk | High |
| FR-20 | The system SHALL predict Blood-Brain Barrier (BBB) permeability | Medium |
| FR-21 | The system SHALL perform hepatotoxicity screening | Medium |

### 2.6 Synthesis Planning
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-22 | The Synthesis Planner agent SHALL perform retrosynthesis route analysis | High |
| FR-23 | The system SHALL support reaction templates: Suzuki coupling, nucleophilic substitution, aldol condensation | Medium |
| FR-24 | The system SHALL estimate synthesis cost per route | Medium |
| FR-25 | The system SHALL compute feasibility scores for each synthesis route | Medium |

### 2.7 Multi-Target Drug Design
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-26 | The system SHALL support simultaneous optimization across 5 targets: EGFR, BACE1, COX2, JAK2, Thrombin | High |
| FR-27 | The system SHALL perform Pareto-optimal multi-objective optimization | High |
| FR-28 | The system SHALL perform cross-target selectivity analysis | Medium |

### 2.8 QSAR Prediction
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-29 | The system SHALL provide Random Forest and Deep Neural Network QSAR regressors | High |
| FR-30 | The system SHALL support molecular fingerprint-based prediction (Morgan, RDKit fingerprints) | High |
| FR-31 | The system SHALL predict pIC50 binding affinity values | High |
| FR-32 | The system SHALL compute drug-likeness scores using Lipinski, Veber, and Egan rules | High |

### 2.9 Interactive Visualization
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-33 | The system SHALL provide real-time 3D molecular viewing using py3Dmol / 3Dmol.js | High |
| FR-34 | The system SHALL visualize protein-ligand complexes | Medium |
| FR-35 | The system SHALL provide chemical space mapping with interactive Plotly charts | Medium |
| FR-36 | The system SHALL provide a web-based Streamlit interface | High |

### 2.10 AI Chatbot Assistant
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-37 | The system SHALL integrate Gemini and Groq LLMs for a chatbot assistant | Medium |
| FR-38 | The chatbot SHALL answer natural language questions about drug discovery processes and results | Medium |
| FR-39 | The chatbot SHALL maintain context-aware conversations with molecular data | Medium |
| FR-40 | The system SHALL persist chat history and support session management | Low |

---

## 3. Non-Functional Requirements

### 3.1 Performance
| ID | Requirement | Target |
|----|-------------|--------|
| NFR-01 | Molecule generation (RL/PPO) SHALL complete a generation batch within 60 seconds on GPU | < 60s |
| NFR-02 | ADMET prediction for a single molecule SHALL complete within 5 seconds | < 5s |
| NFR-03 | Molecular docking (Vina) SHALL complete per molecule within 120 seconds | < 120s |
| NFR-04 | The Streamlit web UI SHALL load the dashboard within 10 seconds | < 10s |

### 3.2 Scalability
| ID | Requirement |
|----|-------------|
| NFR-05 | The platform SHALL support 5+ disease targets concurrently |
| NFR-06 | The message bus SHALL handle 100+ agent messages per minute |
| NFR-07 | The system SHALL scale to 20+ targets in Phase 2 deployment |

### 3.3 Usability
| ID | Requirement |
|----|-------------|
| NFR-08 | The platform SHALL be accessible via a web browser without local installation (Streamlit Cloud) |
| NFR-09 | The LLM interface SHALL allow researchers to interact in natural language without command-line expertise |
| NFR-10 | The system SHALL run on consumer hardware (NVIDIA RTX 4060, Intel i7 14th Gen, 16 GB RAM minimum) |

### 3.4 Reliability
| ID | Requirement |
|----|-------------|
| NFR-11 | Agent failures SHALL NOT crash the overall pipeline; the orchestrator SHALL handle agent errors gracefully |
| NFR-12 | The Validation Critic SHALL flag inconsistent results across agents |

### 3.5 Security & Compliance
| ID | Requirement |
|----|-------------|
| NFR-13 | API keys (Gemini, Groq, OpenAI) SHALL be stored securely using environment variables (python-dotenv) |
| NFR-14 | The system SHALL NOT transmit proprietary molecular structures outside the deployment environment without user consent |

---

## 4. Data Requirements

### 4.1 Input Datasets
| Dataset | Source | Size | Purpose |
|---------|--------|------|---------|
| ChEMBL | EBI | 2M+ molecules | Bioactive molecules with activity data |
| PubChem | NCBI | Subset | Chemical structures + biological assays |
| ZINC | ZINC Database | Subset | Purchasable, 3D-ready compounds |
| BindingDB | BindingDB.org | Subset | Protein-ligand binding affinities |
| RCSB PDB | RCSB | Per-target | 3D protein structures for docking |

### 4.2 Target-Specific Datasets
| Target | Disease Area | File |
|--------|-------------|------|
| EGFR | Cancer (Non-small cell lung) | `data/EGFR_chembl.csv` |
| BACE1 | Alzheimer's Disease | `data/BACE1_chembl.csv` |
| COX2 | Inflammation / Pain | `data/COX2_chembl.csv` |
| JAK2 | Myeloproliferative Neoplasms | `data/JAK2_chembl.csv` |
| Thrombin | Blood Clotting Disorders | `data/THROMBIN_chembl.csv` |

### 4.3 Pre-Trained Models
| Model | File | Purpose |
|-------|------|---------|
| SMILES LSTM | `smiles_lstm_pretrained.pt` | Pre-trained character-level LSTM for SMILES generation |
| Max Accuracy Drug Model | `max_accuracy_drug_model_final/` | Fine-tuned classification model |

---

## 5. Technology Requirements

### 5.1 Programming Language
- Python 3.7+

### 5.2 Core AI/ML Libraries
| Library | Version | Purpose |
|---------|---------|---------|
| PyTorch | ≥ 1.12 | Deep learning (GNNs, RL, VAEs, LSTMs) |
| Scikit-learn | ≥ 1.0 | Random Forest, MLP, preprocessing |
| NumPy | ≥ 1.21 | Numerical computation |
| Pandas | ≥ 1.3 | Data manipulation |

### 5.3 Cheminformatics
| Library | Purpose |
|---------|---------|
| RDKit | Molecular processing, fingerprints, descriptors, 3D conformers |
| AutoDock Vina | Physics-based molecular docking |
| BioPython | Protein structure handling, PDB parsing |

### 5.4 LLM & Generative AI
| API / Library | Purpose |
|---------------|---------|
| Google Gemini API | Orchestration, research planning, result interpretation |
| Groq API | Fast LLM inference for chatbot |
| OpenAI GPT-4 (optional) | Scientific analysis, SAR insights |

### 5.5 Web & Visualization
| Library | Purpose |
|---------|---------|
| Streamlit | Web application framework |
| Plotly | Interactive 3D plots, chemical space visualization |
| py3Dmol / 3Dmol.js | 3D molecular viewing |
| Matplotlib / Seaborn | Statistical plots |

### 5.6 Cloud Infrastructure (AWS)
| Service | Purpose |
|---------|---------|
| AWS EC2 / SageMaker | GPU model training |
| AWS S3 | Dataset storage (10+ GB) |
| AWS Lambda | Serverless API endpoints |
| AWS ECR | Docker container registry |
| AWS CloudWatch | Monitoring and logging |
| Streamlit Cloud | Frontend deployment |

---

## 6. Estimated Cost

| Deployment Tier | Annual Cost |
|----------------|-------------|
| **Minimum Viable** (Free-tier APIs + Spot instances) | ₹1,70,000 (~$2,000) |
| **Production** (Full API access + Reserved instances) | ₹3,50,000 (~$4,200) |
| **Enterprise** (Dedicated GPU + Premium APIs) | ₹8,00,000 (~$9,600) |

> Commercial drug discovery platforms (Schrödinger, MOE) cost ₹40,00,000–₹4,00,00,000/year. MADDIS delivers similar capabilities at **< 2% of the cost**.

---

## 7. Constraints & Assumptions

1. Initial deployment targets 5 therapeutic targets; scalable to 20+ in Phase 2.
2. AutoDock Vina is used for docking; commercial docking engines (Glide, GOLD) are not integrated.
3. Free-tier API limits (Gemini 15 RPM, Groq free tier) are sufficient for research-scale usage.
4. The system assumes availability of NVIDIA GPU for RL training; CPU-only mode is supported with degraded performance.
5. Molecular datasets are pre-curated; real-time database queries to ChEMBL/PubChem require internet access.

---

*Document Version: 1.0 | Date: February 2026 | Team MADDIS*
