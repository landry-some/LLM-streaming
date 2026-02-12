# llm-streaming

Efficient streaming inference for large language models (LLMs).  
This project demonstrates how to enable real-time token streaming while reducing memory overhead and improving latency for long-context generation.

---

## Overview

`streaming-llm` provides techniques and reference implementations for:

- Real-time token streaming during inference
- Optimized KV-cache handling
- Long-context generation support
- Memory-efficient decoding
- Example chatbot demos (e.g., LLaMA-based)

The repository includes core streaming logic, evaluation scripts, and demonstration examples.

---

## Repository Structure

```
assets/        # Presentation materials and slides
data/          # Evaluation datasets and demo inputs
examples/      # Usage examples and demo scripts
figures/       # Documentation images and diagrams
streaming_llm/ # Core streaming implementation
setup.py       # Package installation script
```

---

## Installation

### 1. Clone Repository

```bash
git clone https://github.com/<your-username>/streaming-llm.git
cd streaming-llm
```

### 2. Install Dependencies

```bash
pip install -e .
```

Or manually:

```bash
pip install -r requirements.txt
```

> GPU with CUDA support is recommended for large models.

---

## Usage

### Basic Streaming Example

```python
from streaming_llm import StreamingLLM

model = StreamingLLM(model_name="your-model")

for token in model.generate_stream("Hello, world!"):
    print(token, end="", flush=True)
```

---

## Examples

The `examples/` directory contains:

- LLaMA chatbot demo
- Perplexity evaluation scripts
- Streaming generation comparisons

Run a demo:

```bash
python examples/chatbot_demo.py
```

---

## Key Concepts

- **Streaming Decoding**: Emit tokens as soon as they are generated.
- **KV Cache Optimization**: Reduce memory footprint for long sequences.
- **Chunked Processing**: Handle extended context without quadratic scaling costs.

---

## Performance Considerations

- Best used with transformer-based decoder models.
- GPU acceleration significantly improves throughput.
- Long-context scenarios benefit most from streaming optimization.

---
