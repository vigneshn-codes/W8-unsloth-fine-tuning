# Unsloth Portal Documentation steps

A repository for experimenting with **Unsloth** - a library that provides blazingly fast LLM fine-tuning with minimal memory overhead.

## About Unsloth

Unsloth is an open-source framework that dramatically speeds up LLM fine-tuning while reducing memory consumption. It optimizes popular models like Llama, Mistral, and Phi through:

- **2-5x faster training** compared to standard fine-tuning
- **50% less memory usage** with intelligent attention mechanisms
- **Simple API** - works seamlessly with HuggingFace Transformers
- **Multiple model support** for various open-source LLMs

## Project Structure

```
.
├── startups.py              # Main training script
├── model_training_process.html    # Interactive visualization of training process
├── model_training_detailed_process.svg  # Detailed workflow diagram
├── myenv/                   # Python virtual environment
└── README.md               # This file
```

## Getting Started

### Prerequisites

- Python 3.8+
- PyTorch with CUDA support (for GPU acceleration)
- 8GB+ VRAM (Unsloth works with even less with optimizations)

### Installation

1. **Clone and setup the environment:**

```bash
cd W8-unsloth-fine-tuning
python -m venv myenv
source myenv/bin/activate  # On Windows: myenv\Scripts\activate
```

2. **Install dependencies:**

```bash
pip install unsloth[colab-new]
pip install torch transformers datasets peft bitsandbytes
```

3. **Run the training script:**

```bash
python startups.py
```

## Using Unsloth

### Basic Example

```python
from unsloth import FastLanguageModel
import torch

# Load model 4x faster
model, tokenizer = FastLanguageModel.from_pretrained(
    model_name="unsloth/mistral-7b-bnb-4bit",
    max_seq_length=2048,
    load_in_4bit=True,
)

# Add LoRA adapters for efficient fine-tuning
model = FastLanguageModel.get_peft_model(
    model,
    r=16,
    lora_alpha=16,
    target_modules=["q_proj", "v_proj"],
    lora_dropout=0.05,
    bias="none",
    use_gradient_checkpointing="unsloth",
)

# Train your model...
```

## Key Features

✨ **Memory Efficient** - 4-bit quantization with optimized kernels  
⚡ **Lightning Fast** - Up to 5x faster training speed  
🔧 **LoRA Support** - Parameter-efficient fine-tuning  
🤗 **HuggingFace Compatible** - Works with popular models and datasets  
📊 **Production Ready** - Easy inference export

## Training Process

See `model_training_process.html` for an interactive visualization of the model training workflow, and `model_training_detailed_process.svg` for a detailed technical diagram.

## Resources

- [Unsloth GitHub Repository](https://github.com/unslothai/unsloth)
- [Unsloth Documentation](https://github.com/unslothai/unsloth#readme)
- [HuggingFace Models](https://huggingface.co/unsloth)

## Tips & Best Practices

- Start with a smaller model (7B) before scaling to larger ones
- Use 4-bit quantization for low-memory setups
- Experiment with different LoRA ranks (r=8,16,32) based on your task
- Monitor training with tensorboard or wandb integration
- Always validate on a held-out test set

## License

This project uses Unsloth which is licensed under the Apache License 2.0.

---

**Happy fine-tuning! 🚀**
