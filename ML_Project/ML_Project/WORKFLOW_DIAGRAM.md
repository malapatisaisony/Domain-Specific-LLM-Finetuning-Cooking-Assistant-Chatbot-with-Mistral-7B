# Project Workflow Overview

## 📋 Complete Pipeline Visualization

```
┌─────────────────────────────────────────────────────────────┐
│                    ML PROJECT WORKFLOW                       │
└─────────────────────────────────────────────────────────────┘

                    ┌──────────────────┐
                    │  1. DATA SETUP   │
                    └────────┬─────────┘
                             │
                             ▼
                ┌────────────────────────┐
                │  cooking_qa.json       │
                │  - 50 Q&A pairs        │
                │  - Domain: Cooking     │
                │  - Format: JSON        │
                └────────┬───────────────┘
                         │
                         ▼
            ┌────────────────────────────┐
            │  2. DATA PROCESSING        │
            └────────┬───────────────────┘
                     │
                     ├─► Format for Mistral: <s>[INST]...[/INST]...
                     ├─► Split: 85% train, 15% val
                     └─► Create HuggingFace Dataset
                     │
                     ▼
        ┌────────────────────────────────┐
        │  3. MODEL CONFIGURATION        │
        └────────┬───────────────────────┘
                 │
                 ├─► Load Mistral-7B-Instruct-v0.2
                 ├─► Apply 4-bit Quantization (28GB→7GB)
                 └─► Add LoRA Adapters (r=16, alpha=32)
                 │
                 ▼
    ┌────────────────────────────────────────┐
    │  4. BASELINE EVALUATION                │
    └────────┬───────────────────────────────┘
             │
             ├─► Calculate Perplexity on Validation
             └─► Store Baseline Metrics
             │
             ▼
┌──────────────────────────────────────────────────┐
│  5. TRAINING (2-3 hours)                         │
├──────────────────────────────────────────────────┤
│  Config:                                         │
│  • Epochs: 3                                     │
│  • Batch Size: 4 × 2 (grad accum) = 8 effective │
│  • Learning Rate: 2e-4 (cosine schedule)         │
│  • Optimizer: Paged AdamW 8-bit                  │
│  • Target: Minimize NLL Loss                     │
└────────┬─────────────────────────────────────────┘
         │
         ├─► Checkpoint every 100 steps
         ├─► Evaluate every 50 steps
         └─► Log every 10 steps
         │
         ▼
┌────────────────────────────────────────┐
│  6. POST-TRAINING EVALUATION           │
└────────┬───────────────────────────────┘
         │
         ├─► Calculate Final Perplexity
         ├─► Generate Training Curves
         └─► Measure Improvement %
         │
         ▼
┌────────────────────────────────────────┐
│  7. HUMAN EVALUATION                   │
└────────┬───────────────────────────────┘
         │
         ├─► Test on Sample Questions
         ├─► Interactive Chat Mode
         └─► Compare Base vs Finetuned
         │
         ▼
┌────────────────────────────────────────┐
│  8. SAVE & EXPORT                      │
└────────┬───────────────────────────────┘
         │
         ├─► LoRA Adapter Weights
         ├─► Tokenizer Config
         ├─► Evaluation Metrics (JSON)
         └─► Visualizations (PNG)
         │
         ▼
┌────────────────────────────────────────┐
│  9. REPORT & SUBMISSION                │
└────────────────────────────────────────┘
         │
         ├─► Compile LaTeX Report (PDF)
         ├─► Package All Files
         └─► Submit to Gradescope
```

---

## 🔄 Data Flow Diagram

```
    Raw Q&A Pairs                Formatted Text              Model Input
         │                             │                          │
         │                             │                          │
         ▼                             ▼                          ▼
┌─────────────────┐        ┌──────────────────┐      ┌─────────────────┐
│ {               │        │ <s>[INST] How    │      │ Token IDs:      │
│  "question":    │───────▶│ do I make        │─────▶│ [1, 733, 16289, │
│  "How...",      │        │ risotto?         │      │  1128, ...]     │
│  "answer":      │        │ [/INST]          │      │                 │
│  "To make..."   │        │ To make risotto: │      │ Attention Mask: │
│ }               │        │ ...</s>          │      │ [1, 1, 1, ...]  │
└─────────────────┘        └──────────────────┘      └─────────────────┘
```

---

## 🏗️ Model Architecture

```
┌───────────────────────────────────────────────────────────────┐
│                    MISTRAL-7B-INSTRUCT-V0.2                   │
│                      (7 Billion Parameters)                    │
├───────────────────────────────────────────────────────────────┤
│                                                                │
│  ┌──────────────────────────────────────────────────────┐    │
│  │              FROZEN BASE MODEL                        │    │
│  │  • 32 Transformer Layers                             │    │
│  │  • Hidden Size: 4096                                 │    │
│  │  • Attention Heads: 32                               │    │
│  │  • Vocabulary: 32,000 tokens                         │    │
│  │  • Context Length: 32K tokens                        │    │
│  │                                                       │    │
│  │  ⚠️ NOT TRAINABLE (99.5% of params)                 │    │
│  └──────────────────────────────────────────────────────┘    │
│                                                                │
│  ┌──────────────────────────────────────────────────────┐    │
│  │              LORA ADAPTERS (Trainable)                │    │
│  │                                                       │    │
│  │  For each attention layer:                           │    │
│  │  ┌──────────┐                                        │    │
│  │  │ W_frozen │ + LoRA(r=16, α=32)                    │    │
│  │  └──────────┘                                        │    │
│  │                                                       │    │
│  │  Target Modules:                                     │    │
│  │  • q_proj (Query)    ← LoRA applied                 │    │
│  │  • k_proj (Key)      ← LoRA applied                 │    │
│  │  • v_proj (Value)    ← LoRA applied                 │    │
│  │  • o_proj (Output)   ← LoRA applied                 │    │
│  │                                                       │    │
│  │  ✅ TRAINABLE (~35M params, 0.5%)                   │    │
│  └──────────────────────────────────────────────────────┘    │
│                                                                │
│  ┌──────────────────────────────────────────────────────┐    │
│  │              QUANTIZATION (4-bit NF4)                 │    │
│  │  • Weights: 32-bit → 4-bit                           │    │
│  │  • Compute: float16                                  │    │
│  │  • Memory: 28GB → 7GB                                │    │
│  └──────────────────────────────────────────────────────┘    │
└───────────────────────────────────────────────────────────────┘
```

---

## 📊 Training Process Detail

```
Epoch 1              Epoch 2              Epoch 3
   │                    │                    │
   ├──────────┐         ├──────────┐         ├──────────┐
   │          │         │          │         │          │
   ▼          ▼         ▼          ▼         ▼          ▼
┌─────┐   ┌─────┐   ┌─────┐   ┌─────┐   ┌─────┐   ┌─────┐
│Step │   │Step │   │Step │   │Step │   │Step │   │Step │
│  1  │──▶│  2  │──▶│  3  │──▶│  4  │──▶│  5  │──▶│ ... │
└──┬──┘   └──┬──┘   └──┬──┘   └──┬──┘   └──┬──┘   └─────┘
   │         │         │         │         │
   │         │         │         │         │
   ├─ Log ──┤         │         │         │
   │         │         │         │         │
   └─────────┴─── Eval ─────────┘         │
                 │                         │
                 │                         └─── Save Checkpoint
                 │
                 └─ Calculate Validation Loss
                 └─ Update Best Model if Improved
```

### Per Training Step:
```
1. Load Batch (4 samples)
2. Forward Pass → Calculate Loss
3. Backward Pass → Calculate Gradients
4. Accumulate Gradients (2 steps)
5. Update LoRA Weights
6. Log Metrics (every 10 steps)
7. Evaluate (every 50 steps)
8. Save Checkpoint (every 100 steps)
```

---

## 💾 Memory Breakdown

```
┌─────────────────────────────────────────┐
│          GPU MEMORY (16GB T4)           │
├─────────────────────────────────────────┤
│                                         │
│  Model (Quantized)          7.0 GB  ▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░░░
│  LoRA Adapters              0.5 GB  ▓░░░░░░░░░░░░░░░░░░░░
│  Optimizer States           4.0 GB  ▓▓▓▓▓▓▓▓░░░░░░░░░░░░░
│  Gradients                  1.5 GB  ▓▓▓░░░░░░░░░░░░░░░░░░
│  Activations                2.0 GB  ▓▓▓▓░░░░░░░░░░░░░░░░░
│  Reserved/Fragmentation     1.0 GB  ▓▓░░░░░░░░░░░░░░░░░░░
│                                         │
│  TOTAL:                    16.0 GB  ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓
│                                         │
└─────────────────────────────────────────┘
                                  ▲
                            Fits perfectly!
```

---

## 📈 Performance Metrics Timeline

```
                 Training Progress
                 
Loss   │
       │  Baseline (no training)
  4.5  │  ●
       │   ╲
  4.0  │    ●╲
       │      ╲●
  3.5  │        ●╲
       │          ╲●
  3.0  │            ●╲        ← Training loss
       │              ╲●
  2.5  │                ●╲
       │                  ╲●
  2.0  │      ◆            ●╲
       │       ╲◆            ●
  1.5  │         ╲◆            ● ← Final
       │           ╲◆
  1.0  │             ╲◆
       │               ◆ ← Validation loss
  0.5  │
       └────────────────────────────────────
         0   50  100 150 200 250 300  Steps

Perplexity   Baseline: ~90
Comparison   Finetuned: ~45  ← 50% reduction!
```

---

## 🎯 File Organization After Training

```
ML_Project/
│
├── 📓 finetune_mistral.ipynb      ← Main notebook
│
├── 📁 data/
│   └── 📄 cooking_qa.json         ← Your dataset
│
├── 📁 results/                     ← Created during training
│   ├── checkpoint-50/
│   ├── checkpoint-100/
│   ├── checkpoint-150/            ← Intermediate saves
│   └── ...
│
├── 📁 finetuned_cooking_model/    ← Final model
│   ├── adapter_config.json        ← LoRA configuration
│   ├── adapter_model.bin          ← LoRA weights
│   ├── tokenizer_config.json      ← Tokenizer settings
│   ├── tokenizer.json
│   └── special_tokens_map.json
│
├── 📊 evaluation_results.json     ← Metrics
├── 📊 training_results.png        ← Visualizations
│
├── 📝 final_report.tex            ← Your report (source)
├── 📝 final_report.pdf            ← Compiled report
│
└── 📚 Documentation files...
```

---

## 🎓 Learning Path

```
                    PROJECT LEARNING JOURNEY
                    
┌────────────┐      ┌────────────┐      ┌────────────┐
│  WEEK 1    │      │  WEEK 2    │      │  WEEK 3    │
├────────────┤      ├────────────┤      ├────────────┤
│ • Setup    │      │ • Training │      │ • Report   │
│ • Data     │──────▶ • Debug    │──────▶ • Polish   │
│ • Config   │      │ • Evaluate │      │ • Submit   │
└────────────┘      └────────────┘      └────────────┘
     │                    │                    │
     ▼                    ▼                    ▼
  1-2 hrs              2-4 hrs              2-3 hrs
  hands-on             GPU time           writing time
```

---

## 🚀 From Start to Finish

```
Day 1: Setup & Understanding
├─ Read project spec (30 min)
├─ Review QUICKSTART.md (15 min)
├─ Test Colab setup (15 min)
└─ Understand dataset format (15 min)

Day 2-3: Data & Code
├─ Create/curate dataset (2-3 hrs)
├─ Format data correctly (30 min)
├─ Review notebook code (1 hr)
└─ Test small training run (30 min)

Day 4: Full Training
├─ Run complete training (3 hrs)
├─ Monitor progress (ongoing)
├─ Save results (15 min)
└─ Test outputs (30 min)

Day 5-6: Report Writing
├─ Draft sections (3-4 hrs)
├─ Add figures/tables (1 hr)
├─ Write analysis (1-2 hrs)
└─ Proofread (30 min)

Day 7: Final Review
├─ Test code again (30 min)
├─ Compile report (15 min)
├─ Check submission (15 min)
└─ Submit! (5 min)

Total time: ~15-20 hours spread over a week
```

---

## 💡 Key Concepts Map

```
                    CORE CONCEPTS
                         │
          ┌──────────────┼──────────────┐
          │              │              │
          ▼              ▼              ▼
    ┌──────────┐   ┌──────────┐   ┌──────────┐
    │   LoRA   │   │Quantize  │   │Fine-tune │
    └────┬─────┘   └────┬─────┘   └────┬─────┘
         │              │              │
         ▼              ▼              ▼
    Low-rank      4-bit NF4      Supervised
    adaptation    compression    learning
         │              │              │
         └──────┬───────┴──────┬───────┘
                │              │
                ▼              ▼
          ┌─────────────────────────┐
          │  EFFICIENT FINETUNING   │
          │                         │
          │  Train on:              │
          │  • Limited GPU          │
          │  • Small dataset        │
          │  • Few hours            │
          │                         │
          │  Achieve:               │
          │  • Domain expertise     │
          │  • Fast responses       │
          │  • Low cost             │
          └─────────────────────────┘
```

---

## 🎉 Success Checklist Visualization

```
BEFORE TRAINING              DURING TRAINING           AFTER TRAINING
       ▲                            ▲                        ▲
       │                            │                        │
       │                            │                        │
   ┌───┴───┐                  ┌────┴────┐              ┌────┴────┐
   │ Setup │                  │ Monitor │              │ Verify  │
   └───┬───┘                  └────┬────┘              └────┬────┘
       │                            │                        │
       ├─ ✓ GPU enabled            ├─ ✓ Loss decreasing    ├─ ✓ Model saved
       ├─ ✓ Data uploaded          ├─ ✓ No errors          ├─ ✓ Metrics saved
       ├─ ✓ Packages installed     ├─ ✓ Checkpoints saved  ├─ ✓ Tests passed
       └─ ✓ Config verified         └─ ✓ Time estimate OK   └─ ✓ Ready to report
```

---

## 🏁 Final Deliverables Checklist

```
┌─────────────────────────────────────────────┐
│         SUBMISSION PACKAGE                  │
├─────────────────────────────────────────────┤
│                                             │
│  [✓] finetune_mistral.ipynb                │
│       • All cells run successfully         │
│       • Outputs visible                    │
│       • Comments included                  │
│                                             │
│  [✓] data/cooking_qa.json                  │
│       • 50 Q&A pairs                       │
│       • Valid JSON format                  │
│       • Domain-appropriate                 │
│                                             │
│  [✓] final_report.pdf                      │
│       • 4-8 pages                          │
│       • All sections complete              │
│       • Figures included                   │
│       • References cited                   │
│                                             │
│  [✓] README.md (optional)                  │
│       • Instructions clear                 │
│       • Results documented                 │
│                                             │
└─────────────────────────────────────────────┘
                     │
                     ▼
              ZIP AND SUBMIT!
```

---

**Remember**: This diagram is a guide. Your actual results may vary, but the process remains the same!

Good luck! 🚀✨
