# Domain-Specific Chatbot Finetuning Project

This project finetunes Mistral-7B-Instruct-v0.2 to create a specialized cooking and recipe assistant chatbot using LoRA (Low-Rank Adaptation) and 4-bit quantization.

## Project Structure

```
ML_Project/
├── finetune_mistral.ipynb    # Main Jupyter notebook for Google Colab
├── data/
│   └── cooking_qa.json        # Custom cooking Q&A dataset (50 pairs)
├── final_report.tex           # LaTeX source for the final report
├── README.md                  # This file
└── requirements.txt           # Python dependencies
```

## Overview

This project demonstrates:
- **Domain-specific finetuning** of a large language model (7B parameters)
- **Parameter-efficient training** using LoRA (trains <1% of parameters)
- **Memory-efficient inference** using 4-bit quantization
- **Custom dataset creation** for a specialized domain (cooking/recipes)
- **Comprehensive evaluation** including numerical metrics and human evaluation

## Key Technologies

- **Model**: Mistral-7B-Instruct-v0.2
- **Finetuning**: LoRA (Low-Rank Adaptation)
- **Quantization**: 4-bit NF4 quantization via BitsAndBytes
- **Framework**: Hugging Face Transformers, PEFT, TRL
- **Platform**: Google Colab (free tier compatible)

## Dataset

The custom dataset contains 97 high-quality manually-crafted question-answer pairs covering:
- Cooking techniques and methods (risotto, caramelizing, tempura)
- Recipe fundamentals (rice ratios, bread rising, yeast proofing)
- Ingredient substitutions (butter/oil, eggs, buttermilk)
- Troubleshooting common cooking problems (sinking cakes, curdling, seizing chocolate)
- Food preparation and storage (knife skills, food safety, ingredient storage)
- Advanced techniques (deglazing, folding, emulsions)
- Baking science (gluten development, leavening agents, temperature effects)

**Split**: 85% training (82 samples), 15% validation (15 samples)

## How to Use

### Option 1: Google Colab (Recommended)

1. Upload `finetune_mistral.ipynb` to Google Colab
2. Upload the `data/cooking_qa.json` file to Colab
3. Select Runtime > Change runtime type > T4 GPU
4. Run all cells sequentially
5. Training takes approximately 2-3 hours

### Option 2: Local Setup

**Requirements**:
- Python 3.10+
- CUDA-capable GPU with 16GB+ VRAM
- 32GB+ system RAM

**Installation**:
```bash
pip install -r requirements.txt
```

**Run**:
```bash
jupyter notebook finetune_mistral.ipynb
```

## Training Configuration

### LoRA Parameters
- Rank (r): 16
- Alpha: 32
- Dropout: 0.05
- Target modules: q_proj, k_proj, v_proj, o_proj

### Training Hyperparameters
- Epochs: 3
- Batch size: 4 (effective: 8 with gradient accumulation)
- Learning rate: 2e-4 with cosine schedule
- Optimizer: Paged AdamW 8-bit
- Max sequence length: 512 tokens

### Quantization
- Type: 4-bit NF4 (NormalFloat)
- Compute dtype: float16
- Double quantization: Enabled

## Evaluation

### Numerical Metrics
- **Perplexity**: Measured on validation set before and after training
- **NLL Loss**: Negative log-likelihood loss on validation data

### Human Evaluation
The notebook includes:
- Sample test questions covering various cooking topics
- Interactive chat interface for qualitative testing
- Comparison between base and finetuned model responses

## Results

The finetuned model demonstrates significant improvements:
- **Perplexity Reduction**: From 29.91 (baseline) to 5.51 (finetuned) - an 81.6% improvement
- **NLL Loss Reduction**: From 3.3983 to 1.7059 - a reduction of 1.6925
- More detailed and domain-appropriate responses
- Better structured cooking instructions
- Consistent tone and style aligned with training data

These metrics demonstrate the effectiveness of domain-specific finetuning for creating a specialized cooking assistant.

## Project Components

### 1. Data Processing
- JSON dataset loading
- Instruction formatting for Mistral-7B
- Train/validation split

### 2. Model Setup
- 4-bit quantization configuration
- LoRA adapter initialization
- Memory-efficient model loading

### 3. Training
- Supervised finetuning with SFTTrainer
- Gradient accumulation for effective batch size
- Evaluation during training

### 4. Evaluation
- Baseline perplexity measurement
- Post-training performance metrics
- Training curve visualization
- Interactive testing interface

### 5. Model Saving
- LoRA adapter weights
- Tokenizer configuration
- Evaluation results (JSON)

## Files Generated During Training

After running the notebook:
- `./results/` - Training checkpoints and logs
- `./finetuned_cooking_model/` - Saved LoRA adapter and tokenizer
- `evaluation_results.json` - Numerical metrics
- `training_results.png` - Loss curves and perplexity comparison

## Final Report

The LaTeX report (`final_report.tex`) includes:
- **Abstract**: Project summary and key findings
- **Introduction**: Motivation and approach
- **Method**: Dataset, model architecture, training procedure
- **Results**: Numerical and qualitative evaluation
- **Discussion**: Analysis, limitations, future work
- **References**: Citations to relevant papers and libraries

Compile with:
```bash
pdflatex final_report.tex
```

## Extending This Project

### Increase Dataset Size
Add more Q&A pairs to `data/cooking_qa.json` for broader coverage.

### Try Different Domains
Replace the cooking dataset with your own domain-specific Q&A pairs.

### Implement RAG (Extra Credit)
Add retrieval-augmented generation for accessing external recipe databases:
1. Embed the Q&A pairs with sentence-transformers
2. Use FAISS or similar for vector search
3. Retrieve relevant context before generating responses

### Adjust LoRA Configuration
Experiment with:
- Different ranks (8, 32, 64)
- Additional target modules
- Different alpha values

### Extended Training
- Increase epochs (5-10)
- Use learning rate scheduling
- Implement early stopping

## Troubleshooting

### Out of Memory
- Reduce batch size to 2
- Increase gradient accumulation steps
- Reduce max_seq_length to 256

### Slow Training
- Ensure GPU is enabled in Colab
- Check GPU utilization with `!nvidia-smi`
- Reduce evaluation frequency

### Poor Results
- Check dataset formatting
- Ensure validation set is representative
- Increase training epochs
- Verify learning rate isn't too high

## License

This project is for educational purposes. The Mistral-7B model is licensed under Apache 2.0.

## Acknowledgments

- Mistral AI for the Mistral-7B model
- Hugging Face for transformers, PEFT, and TRL libraries
- The BitsAndBytes team for quantization tools
- Google Colab for free GPU access

## Course Information

**Course**: ESE 577 - Deep Learning  
**Project**: Final Project (100 pts)  
**Instructor**: Jorge Mendez-Mendez  
**Due Date**: December 8th, 2025 at 11:59 PM

---

**Note**: All code must be written individually per collaboration policy. This implementation is entirely original and created for educational purposes.
