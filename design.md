# MADDIS — System Design Document

## Multi-Agent Drug Discovery Intelligence System

---

## 1. System Overview

MADDIS is built on a **layered multi-agent architecture** where 7 specialized AI agents collaborate through an asynchronous message bus, orchestrated by a Gemini 3 LLM. The system replaces the traditional sequential drug discovery pipeline with parallel, autonomous, AI-driven workflows.

---

## 2. High-Level Architecture

```
╔═══════════════════════════════════════════════════════════════════════╗
║                    MADDIS SYSTEM ARCHITECTURE                        ║
╠═══════════════════════════════════════════════════════════════════════╣
║                                                                       ║
║  ┌──────────────────── PRESENTATION LAYER ────────────────────┐      ║
║  │  Streamlit Web App ──── 3D Viewer (py3Dmol) ──── Plotly   │      ║
║  │  Chat UI (Gemini/Groq) ── Agent Dashboard ── Reports      │      ║
║  └────────────────────────────┬───────────────────────────────┘      ║
║                               │                                       ║
║  ┌──────────────── ORCHESTRATION LAYER ───────────────────────┐      ║
║  │  Gemini 3 LLM Orchestrator                                 │      ║
║  │  Asynchronous Message Bus (Pub/Sub)                        │      ║
║  └───────────────────────────┼────────────────────────────────┘      ║
║                              │                                        ║
║  ┌──────────────── AGENT LAYER ───────────────────────────────┐      ║
║  │  Molecular Designer │ Docking Specialist │ ADMET Predictor │      ║
║  │  Synthesis Planner  │ Literature Miner   │ Validation      │      ║
║  │  Data Scientist                           │ Critic          │      ║
║  └───────────────────────────┼────────────────────────────────┘      ║
║                              │                                        ║
║  ┌──────────────── AI/ML ENGINE LAYER ────────────────────────┐      ║
║  │  GNN (GCN/GAT) │ LSTM SMILES │ Random Forest │ DNN        │      ║
║  │  PPO RL Trainer │ VAE Latent  │ Genetic Algorithm          │      ║
║  └───────────────────────────┼────────────────────────────────┘      ║
║                              │                                        ║
║  ┌──────────────── DATA LAYER ────────────────────────────────┐      ║
║  │  ChEMBL │ PubChem │ ZINC │ BindingDB │ RCSB PDB           │      ║
║  │  Target Datasets: EGFR, BACE1, COX2, JAK2, Thrombin       │      ║
║  └────────────────────────────────────────────────────────────┘      ║
║                                                                       ║
║  ┌──────────────── AWS CLOUD LAYER ───────────────────────────┐      ║
║  │  EC2/SageMaker │ S3 │ Lambda │ ECR │ CloudWatch            │      ║
║  └────────────────────────────────────────────────────────────┘      ║
╚═══════════════════════════════════════════════════════════════════════╝
```

The architecture follows a **5-layer design**:

| Layer | Responsibility |
|-------|---------------|
| **Presentation** | Web UI (Streamlit), 3D visualization (py3Dmol, Plotly), chatbot interface |
| **Orchestration** | Gemini 3 LLM coordination, message bus routing, task scheduling |
| **Agent** | 7 autonomous agents executing specialized drug discovery tasks |
| **AI/ML Engine** | Core models — GNN, LSTM, PPO, VAE, Random Forest, DNN |
| **Data** | Molecular databases, target datasets, pre-trained model artifacts |

---

## 3. Agent Design

### 3.1 Agent Overview

Each agent follows a common base pattern with specialized capabilities:

```
┌─────────────────────────────────────────┐
│              BaseAgent                   │
│  ─────────────────────────────────────  │
│  + agent_id: str                        │
│  + capabilities: List[str]              │
│  + message_bus: MessageBus              │
│  ─────────────────────────────────────  │
│  + process_task(task) → result          │
│  + publish(topic, message)              │
│  + subscribe(topic, callback)           │
│  + validate_input(data) → bool          │
└─────────────────────────────────────────┘
          ▲                  ▲
          │                  │
    ┌─────┴─────┐    ┌──────┴──────┐    ...
    │ Molecular │    │   Docking   │
    │ Designer  │    │ Specialist  │
    └───────────┘    └─────────────┘
```

### 3.2 Agent Specifications

| Agent | Input | Output | Core Models |
|-------|-------|--------|-------------|
| **Molecular Designer** | Target protein, constraints | Novel SMILES molecules | PPO, VAE, GA, LSTM |
| **Docking Specialist** | SMILES + PDB structure | Binding affinity (kcal/mol), poses | AutoDock Vina |
| **ADMET Predictor** | SMILES molecules | ADMET property scores | GNN (GCN, GAT, MPNN) |
| **Synthesis Planner** | SMILES molecules | Retrosynthesis routes, cost | Template matching |
| **Literature Miner** | Target name, keywords | Published evidence, SAR data | NLP / API queries |
| **Validation Critic** | All agent results | Consensus score, flags | Cross-validation logic |
| **Data Scientist** | Multi-agent results | Pareto front, statistics | Multi-objective optimization |

### 3.3 Agent Communication — Message Bus

```
┌──────────────────────────────────────────────────────────┐
│               ASYNCHRONOUS MESSAGE BUS                    │
│                                                           │
│  Topics:                                                  │
│  ├── task_request        → Agent receives work            │
│  ├── task_response       → Agent returns results          │
│  ├── validation_request  → Critic checks results          │
│  ├── collaboration       → Agent-to-agent proposals       │
│  └── consensus           → Final validated output         │
│                                                           │
│  Pattern: Publish-Subscribe (Pub/Sub)                     │
│  Delivery: Async (asyncio-based)                          │
│  Ordering: FIFO per topic                                 │
└──────────────────────────────────────────────────────────┘
```

**Message Schema:**
```json
{
  "message_id": "uuid",
  "source_agent": "molecular_designer",
  "target_agent": "docking_specialist | broadcast",
  "topic": "task_request",
  "timestamp": "ISO-8601",
  "payload": {
    "task_type": "dock_molecule",
    "data": { "smiles": "CCO", "target_pdb": "1M17" }
  },
  "priority": "high | medium | low"
}
```

---

## 4. Orchestration Layer — Gemini 3 LLM

The Gemini 3 Orchestrator acts as the "Chief Scientist" of the platform:

```
┌─────────────────────────────────────────────────────────────┐
│                  GEMINI 3 ORCHESTRATOR                        │
│                                                               │
│  ┌─────────────┐  ┌──────────────┐  ┌────────────────────┐  │
│  │  Research    │  │    Agent     │  │     Result         │  │
│  │  Planner    │──│  Coordinator │──│   Interpreter      │  │
│  │             │  │              │  │                    │  │
│  │ • Analyze   │  │ • Sequence   │  │ • Summarize in    │  │
│  │   target    │  │   tasks      │  │   natural language │  │
│  │ • Define    │  │ • Handle     │  │ • Detect           │  │
│  │   strategy  │  │   failures   │  │   convergence     │  │
│  │ • Set goals │  │ • Parallelize│  │ • Recommend next  │  │
│  └─────────────┘  └──────────────┘  └────────────────────┘  │
│                           │                                   │
│                    ┌──────┴───────┐                           │
│                    │   Strategy   │                           │
│                    │  Adaptation  │                           │
│                    │              │                           │
│                    │ • Adjust RL  │                           │
│                    │   rewards    │                           │
│                    │ • Re-weight  │                           │
│                    │   objectives │                           │
│                    │ • Iterate    │                           │
│                    └──────────────┘                           │
└─────────────────────────────────────────────────────────────┘
```

**Orchestration Workflow:**
1. User provides target (e.g., "Find novel EGFR inhibitors")
2. Gemini generates a multi-step research plan
3. Orchestrator dispatches tasks to agents via message bus
4. Agents execute in parallel; results flow back
5. Gemini interprets results, identifies gaps
6. Iterative refinement until convergence criteria met
7. Final report generated in natural language

---

## 5. 9-Phase Pipeline Design

```
Phase 1          Phase 2          Phase 3          Phase 4
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│  TARGET   │───│   DATA   │───│ FEATURE   │───│ ML MODEL │
│SELECTION  │   │COLLECTION│   │ENGINEERING│   │ TRAINING │
│           │   │ ChEMBL,  │   │ Morgan FP │   │ GNN, RF, │
│ PDB ID,   │   │ PubChem, │   │ RDKit Desc│   │ DNN, QSAR│
│ Disease   │   │ ZINC     │   │ Graphs    │   │          │
└──────────┘    └──────────┘    └──────────┘    └──────────┘
                                                      │
     ┌────────────────────────────────────────────────┘
     ▼
Phase 5          Phase 6          Phase 7
┌──────────┐    ┌──────────┐    ┌──────────┐
│ MOLECULE │───│ MOLECULAR│───│   LLM    │
│GENERATION│   │ DOCKING  │   │ ANALYSIS │
│ RL (PPO) │   │ AutoDock │   │ Gemini 3 │
│ VAE, GA  │   │ Vina     │   │ + Critic │
│ Fragment │   │ Energy   │   │ Consensus│
└──────────┘    └──────────┘    └──────────┘
                                      │
     ┌────────────────────────────────┘
     ▼
Phase 8          Phase 9
┌──────────┐    ┌──────────┐
│   3D     │◄──│  MULTI-  │◄──┐
│ VISUAL-  │   │OBJECTIVE │   │
│ IZATION  │   │OPTIM.    │   │ Iterate
│ py3Dmol  │   │ Pareto   │───┘
│ Plotly   │   │ Front    │
└──────────┘    └──────────┘
```

| Phase | Description | Key Modules |
|-------|-------------|-------------|
| 1 | Target Selection | User selects disease target and PDB structure |
| 2 | Data Collection | Fetch from ChEMBL, PubChem, ZINC, BindingDB |
| 3 | Feature Engineering | Morgan fingerprints, RDKit descriptors, molecular graphs |
| 4 | ML Model Training | GNN, Random Forest, DNN for QSAR/ADMET |
| 5 | Molecule Generation | RL (PPO), VAE, Genetic Algorithm, Fragment-based |
| 6 | Molecular Docking | AutoDock Vina binding affinity scoring |
| 7 | LLM Analysis & Validation | Gemini interpretation + Critic consensus |
| 8 | 3D Visualization | py3Dmol, Plotly, Streamlit dashboards |
| 9 | Multi-Objective Optimization | Pareto front across binding, ADMET, synthesizability |

---

## 6. AI/ML Model Design

### 6.1 Graph Neural Network (ADMET Prediction)

```
    Molecular Graph (Atoms = Nodes, Bonds = Edges)
                    │
                    ▼
    ┌───────────────────────────────┐
    │   Graph Convolution Layers    │
    │   (GCN / GAT / MPNN)         │
    │   • Node features: atom type, │
    │     charge, hybridization     │
    │   • Edge features: bond type,  │
    │     aromaticity               │
    └───────────────┬───────────────┘
                    │
                    ▼
    ┌───────────────────────────────┐
    │   Global Pooling (mean/sum)   │
    └───────────────┬───────────────┘
                    │
                    ▼
    ┌───────────────────────────────┐
    │   Multi-Task Prediction Head  │
    │   ├── Absorption              │
    │   ├── Distribution            │
    │   ├── Metabolism              │
    │   ├── Excretion               │
    │   ├── Toxicity (hERG)         │
    │   ├── BBB Permeability        │
    │   └── Hepatotoxicity          │
    └───────────────────────────────┘
```

### 6.2 Reinforcement Learning — PPO Molecular Generator

```
    ┌─────────────┐         ┌──────────────┐
    │   Policy    │────────▶│  Environment │
    │  Network    │  action │  (SMILES     │
    │  (Actor)    │  (token)│   Builder)   │
    └──────┬──────┘         └──────┬───────┘
           │                       │
           │  ┌────────────────────┘
           │  │  reward
           ▼  ▼
    ┌─────────────────────────────────────┐
    │         Multi-Objective Reward       │
    │  ┌──────────┬──────────┬──────────┐ │
    │  │ Binding  │  ADMET   │ Drug-    │ │
    │  │ Affinity │  Score   │ likeness │ │
    │  │ (Vina)   │  (GNN)   │ (RDKit)  │ │
    │  └──────────┴──────────┴──────────┘ │
    │  ┌──────────┬──────────┐            │
    │  │Synthesis │ Novelty  │            │
    │  │Feasibility│ Bonus   │            │
    │  └──────────┴──────────┘            │
    └─────────────────────────────────────┘

    PPO Update:
    L(θ) = E[ min(r(θ)·A, clip(r(θ), 1-ε, 1+ε)·A) ]
```

### 6.3 SMILES LSTM Generator

```
    Character Vocabulary: { C, N, O, S, F, Cl, Br, (, ), =, #, @, ... }
                    │
                    ▼
    ┌───────────────────────────────┐
    │   Embedding Layer (64-dim)    │
    └───────────────┬───────────────┘
                    │
                    ▼
    ┌───────────────────────────────┐
    │   LSTM Layers (2-3 layers,    │
    │   256-512 hidden units)       │
    └───────────────┬───────────────┘
                    │
                    ▼
    ┌───────────────────────────────┐
    │   Softmax → Next Token Pred   │
    │   Temperature-controlled      │
    │   sampling                    │
    └───────────────────────────────┘
    
    Pre-trained on: ChEMBL SMILES (smiles_lstm_pretrained.pt)
```

### 6.4 QSAR Models

```
    SMILES Input
        │
        ▼
    ┌──────────────────┐
    │ Fingerprint Gen  │
    │ • Morgan (2048)  │
    │ • RDKit (2048)   │
    └────────┬─────────┘
             │
      ┌──────┴──────┐
      ▼             ▼
  ┌────────┐   ┌────────┐
  │ Random │   │  DNN   │
  │ Forest │   │(MLP)   │
  │ (500   │   │3 layers│
  │ trees) │   │ 512-256│
  └───┬────┘   └───┬────┘
      │            │
      ▼            ▼
  ┌──────────────────┐
  │  Ensemble / Avg  │
  │  pIC50 Prediction│
  └──────────────────┘
```

---

## 7. Data Flow Design

### 7.1 End-to-End Data Flow

```
User Input (Target: EGFR)
        │
        ▼
┌─────────────────────────────────────────────────┐
│ Gemini Orchestrator creates Research Plan        │
│ → "Generate 100 EGFR inhibitors, dock top 20,   │
│    predict ADMET, optimize Pareto front"         │
└───────────────────────┬─────────────────────────┘
                        │
        ┌───────────────┼───────────────┐
        ▼               ▼               ▼
   ┌─────────┐   ┌──────────┐   ┌──────────┐
   │ Load    │   │ Load PDB │   │ Load     │
   │ ChEMBL  │   │ Structure│   │ Known    │
   │ EGFR    │   │ (1M17)   │   │ Actives  │
   │ Dataset │   │          │   │          │
   └────┬────┘   └────┬─────┘   └────┬─────┘
        │              │              │
        └──────┬───────┴──────────────┘
               ▼
        ┌──────────────┐
        │ Train QSAR   │
        │ Models (GNN, │
        │ RF, DNN)     │
        └──────┬───────┘
               │
               ▼
        ┌──────────────┐     ┌────────────────┐
        │ Generate     │────▶│ Filter:        │
        │ Molecules    │     │ • Valid SMILES  │
        │ (PPO/VAE/GA) │     │ • Drug-likeness│
        └──────────────┘     │ • Novelty      │
                             └───────┬────────┘
                                     │
                              ┌──────┴──────┐
                              ▼             ▼
                       ┌──────────┐  ┌──────────┐
                       │  Dock    │  │  ADMET   │
                       │  (Vina)  │  │  (GNN)   │
                       └────┬─────┘  └────┬─────┘
                            │             │
                            └──────┬──────┘
                                   ▼
                         ┌──────────────────┐
                         │ Validation Critic │
                         │ Consensus Check   │
                         └────────┬─────────┘
                                  │
                                  ▼
                         ┌──────────────────┐
                         │ Pareto Optim.    │
                         │ Multi-Objective  │
                         └────────┬─────────┘
                                  │
                                  ▼
                         ┌──────────────────┐
                         │ Gemini Report +  │
                         │ 3D Visualization │
                         └──────────────────┘
```

---

## 8. Module Structure

### 8.1 Core Modules

```
Multi-Agent-Drug-Discovery/
│
├── gemini3_orchestrator.py          # Gemini 3 LLM orchestration engine
├── integrated_multiagent_platform.py # Main multi-agent platform
├── specialized_agents.py            # 7 specialized agent definitions
├── demo_multiagent_platform.py      # Demo runner
│
├── # ── Molecular Generation ──
├── rl_molecular_generator.py        # Base RL generator
├── improved_rl_generator.py         # Enhanced RL with PPO
├── multi_target_rl_generator.py     # Multi-target RL
├── neural_smiles_generator.py       # LSTM SMILES generator
├── enhanced_multi_target_generator.py
├── enhanced_multi_target_trainer.py
│
├── # ── Prediction & Analysis ──
├── admet_predictor.py               # GNN-based ADMET prediction
├── qsar_predictor.py                # QSAR models (RF + DNN)
├── property_prediction_agent.py     # Property prediction agent
├── real_docking_agent.py            # AutoDock Vina docking
│
├── # ── Safety & Validation ──
├── chemical_safety_filter.py        # Chemical safety screening
├── molecular_compatibility_checker.py
├── ai_drug_compatibility_checker.py
├── advanced_stability_analyzer.py
│
├── # ── Training ──
├── train_smiles_lstm.py             # LSTM pre-training
├── train_qsar_models.py             # QSAR model training
├── real_rl_trainer.py               # RL training loop
├── advanced_ai_trainer.py           # Advanced training utilities
├── max_accuracy_trainer.py          # High-accuracy model training
│
├── # ── Chatbot ──
├── chatbot/
│   ├── chatbot_core.py              # Core chatbot logic
│   ├── gemini_client.py             # Gemini API client
│   ├── groq_provider.py             # Groq API client
│   ├── streamlit_ui.py              # Chat UI
│   ├── context_manager.py           # Conversation context
│   ├── prompts.py                   # System prompts
│   └── config.py                    # Chatbot configuration
│
├── # ── Web Interface ──
├── web/                             # Streamlit web application
│
├── # ── Data ──
├── data/                            # Target-specific CSV datasets
├── drug_dataset/                    # Curated drug dataset
├── drug_dataset_massive/            # Large-scale dataset
├── configs/config.yaml              # Pipeline configuration
│
├── # ── Models ──
├── models/                          # Saved model checkpoints
├── smiles_lstm_pretrained.pt        # Pre-trained LSTM
└── max_accuracy_drug_model_final/   # Fine-tuned model
```

---

## 9. Presentation Layer — Streamlit UI

### 9.1 Screen Layout

```
┌─────────────────────────────────────────────────────────────┐
│  MADDIS — Multi-Agent Drug Discovery Platform     [?] [⚙]  │
├──────────────┬──────────────────────────────────────────────┤
│              │                                              │
│  SIDEBAR     │              MAIN PANEL                      │
│              │                                              │
│  ┌────────┐  │  ┌─────────────────────────────────────┐    │
│  │ Target │  │  │  3D Molecular Viewer (py3Dmol)      │    │
│  │ Select │  │  │                                     │    │
│  │ ──────│  │  │    [Rotate] [Zoom] [Style]          │    │
│  │ EGFR  │  │  └─────────────────────────────────────┘    │
│  │ BACE1 │  │                                              │
│  │ COX2  │  │  ┌─────────────────────────────────────┐    │
│  │ JAK2  │  │  │  Results Table                       │    │
│  │Thromb.│  │  │  SMILES | Affinity | ADMET | Synth. │    │
│  └────────┘  │  │  ─────────────────────────────────  │    │
│              │  │  CCO.. | -8.2     | Pass  | 0.85   │    │
│  ┌────────┐  │  │  CC1.. | -7.9     | Pass  | 0.72   │    │
│  │ Gen.   │  │  └─────────────────────────────────────┘    │
│  │ Method │  │                                              │
│  │ ──────│  │  ┌─────────────────────────────────────┐    │
│  │ RL/PPO│  │  │  Agent Status Monitor                │    │
│  │ VAE   │  │  │  ■ Designer: Running                 │    │
│  │ GA    │  │  │  ■ Docking:  Idle                    │    │
│  └────────┘  │  │  ■ ADMET:   Complete                │    │
│              │  │  ■ Critic:  Validating               │    │
│  [Run Pipeline]│  └─────────────────────────────────────┘    │
│              │                                              │
│  ┌────────┐  │  ┌─────────────────────────────────────┐    │
│  │ Chat   │  │  │  AI Chatbot                          │    │
│  │ Panel  │  │  │  "Explain the top EGFR candidate"   │    │
│  └────────┘  │  │  > The top molecule shows strong...  │    │
│              │  └─────────────────────────────────────┘    │
└──────────────┴──────────────────────────────────────────────┘
```

### 9.2 Key Screens

| Screen | Purpose | Components |
|--------|---------|------------|
| **Dashboard** | Campaign overview | Target selector, agent status, key metrics |
| **Molecule Generator** | AI-powered generation | Method selector, RL reward charts, generation output |
| **Docking Studio** | Molecular docking | PDB upload, docking results, binding pose 3D viewer |
| **ADMET Profiler** | Toxicity/safety | SMILES input, radar chart of ADMET properties |
| **Multi-Target Optimizer** | Pareto optimization | Pareto front scatter plot, trade-off analysis |
| **Agent Monitor** | Real-time agent view | Message log, agent states, task queue |
| **AI Chatbot** | Natural language Q&A | Chat interface, context panel, history |

---

## 10. Consensus & Validation Design

```
                Agent Results Flow Into Critic
                
  Designer ──┐
  Docking  ──┤
  ADMET    ──┼──▶  ┌──────────────────────────┐
  Synthesis──┤     │   VALIDATION CRITIC       │
  Literature─┘     │                           │
                   │  1. Cross-check scores    │
                   │  2. Flag inconsistencies   │
                   │  3. Compute confidence     │
                   │  4. Apply consensus rule:  │
                   │     ≥ 4/5 agents agree     │
                   │     → APPROVED             │
                   │     < 4/5 agree            │
                   │     → FLAG for review      │
                   └─────────────┬──────────────┘
                                 │
                                 ▼
                   ┌──────────────────────────┐
                   │   DATA SCIENTIST          │
                   │                           │
                   │  • Pareto ranking          │
                   │  • Statistical validation  │
                   │  • Confidence intervals    │
                   │  • Final lead compound     │
                   │    recommendation          │
                   └──────────────────────────┘
```

**Consensus Rules:**
- A candidate molecule must pass ≥ 4 out of 5 agent evaluations
- Binding affinity < -6.0 kcal/mol (strong binding)
- ADMET: no critical toxicity flags
- Drug-likeness: Lipinski Rule of 5 compliant
- Synthesis feasibility score > 0.5

---

## 11. Multi-Objective Optimization

The Data Scientist agent performs Pareto optimization across competing objectives:

**Objectives (minimize/maximize):**

| Objective | Direction | Weight |
|-----------|-----------|--------|
| Binding Affinity (kcal/mol) | Minimize (more negative = better) | 0.30 |
| ADMET Safety Score | Maximize | 0.25 |
| Drug-likeness (QED) | Maximize | 0.20 |
| Synthesis Feasibility | Maximize | 0.15 |
| Novelty (vs. known drugs) | Maximize | 0.10 |

```
  Binding Affinity
  (kcal/mol)
       │
  -10 ─┤           ★ ★        ← Pareto Front
       │         ★     ★
   -8 ─┤       ★   · ·   ★
       │     ·  ·  · ·  ·
   -6 ─┤    ·  ·  ·  ·
       │   ·  ·  ·
   -4 ─┤  ·  ·
       │
       └──┬──┬──┬──┬──┬──┬──▶  Drug-likeness (QED)
         0.2 0.4 0.6 0.8 1.0

  ★ = Pareto-optimal candidates
  · = Dominated candidates
```

---

## 12. Deployment Architecture (AWS)

```
┌─────────────────────────────────────────────────────────────┐
│                     AWS CLOUD                                │
│                                                              │
│  ┌──────────┐    ┌──────────┐    ┌──────────────────────┐   │
│  │ Streamlit│    │  Lambda  │    │    EC2 / SageMaker   │   │
│  │  Cloud   │◄──▶│  API GW  │◄──▶│  GPU Training        │   │
│  │(Frontend)│    │          │    │  (g4dn.xlarge)       │   │
│  └──────────┘    └──────────┘    └──────────────────────┘   │
│       │                                    │                 │
│       │          ┌──────────┐              │                 │
│       └─────────▶│    S3    │◄─────────────┘                │
│                  │ Datasets │                                │
│                  │ Models   │                                │
│                  └──────────┘                                │
│                       │                                      │
│                  ┌──────────┐    ┌──────────┐               │
│                  │   ECR    │    │CloudWatch│               │
│                  │ Docker   │    │Monitoring│               │
│                  │ Images   │    │ Logging  │               │
│                  └──────────┘    └──────────┘               │
└─────────────────────────────────────────────────────────────┘
```

---

## 13. Use Case Diagram

```
                    ┌───────────────────────┐
                    │      Researcher       │
                    └───────────┬───────────┘
                                │
         ┌──────────────────────┼──────────────────────┐
         ▼                      ▼                      ▼
   ┌──────────┐         ┌──────────────┐        ┌───────────┐
   │  Select  │         │  Generate    │        │  Analyze  │
   │  Target  │         │  Molecules   │        │  Results  │
   │  (PDB)   │         │  (RL/VAE/GA) │        │  (LLM)    │
   └────┬─────┘         └──────┬───────┘        └─────┬─────┘
        │                      │                      │
        ▼                      ▼                      ▼
   ┌──────────┐         ┌──────────────┐        ┌───────────┐
   │  Collect │         │    Dock &    │        │ Visualize │
   │  Data    │         │    Score     │        │    3D     │
   │(ChEMBL)  │         │  (Vina)     │        │ (py3Dmol) │
   └────┬─────┘         └──────┬───────┘        └─────┬─────┘
        │                      │                      │
        └──────────────────────┼──────────────────────┘
                               ▼
                    ┌───────────────────────┐
                    │  Optimized Lead       │
                    │  Compounds + Report   │
                    └───────────────────────┘
```

---

## 14. Security Design

| Concern | Mitigation |
|---------|-----------|
| API Key Exposure | All keys stored in `.env` via `python-dotenv`; `.env` in `.gitignore` |
| Data Privacy | Molecular data processed locally; cloud upload is opt-in |
| Model Integrity | Pre-trained model checksums verified on load |
| Input Validation | SMILES validated via RDKit before any computation |
| Agent Isolation | Each agent runs in its own async context; failures are contained |

---

## 15. Scalability Design

| Phase | Targets | Infrastructure | User Scale |
|-------|---------|---------------|------------|
| **Phase 1** (Current) | 5 | Single machine (RTX 4060) | 1–5 researchers |
| **Phase 2** (3 months) | 20+ | AWS multi-node | 50+ researchers |
| **Phase 3** (6 months) | 50+ | Federated learning | Multi-institution |
| **Phase 4** (12 months) | 100+ | India Drug Discovery Cloud (SaaS) | National ecosystem |

---

*Document Version: 1.0 | Date: February 2026 | Team MADDIS*
