# Hugging Face & LLM Interview Notebook

> **From tokenization and Transformers to fine-tuning, evaluation and production.**

[![PDF](https://img.shields.io/badge/Notebook-25%20pages-1F6FEB)](Hugging-Face-Interview-Notebook.pdf) [![Hugging Face](https://img.shields.io/badge/Hugging%20Face-Transformers-FFD21E)](https://huggingface.co/docs)

**[Open the illustrated 25-page PDF](Hugging-Face-Interview-Notebook.pdf)** · [Download PDF](https://raw.githubusercontent.com/Nob1taaaa/hugging-face-llm-interview-notes/main/Hugging-Face-Interview-Notebook.pdf)

Handwritten-style interview notes with visual explanations, memory cues, examples, reference code, and worked evaluation metrics.

## Study map

```mermaid
flowchart LR
  A[Model discovery] --> B[Tokenizer + Transformer]
  B --> C[Inference + embeddings]
  C --> D[Training + fine-tuning]
  D --> E[Evaluation]
  E --> F[Deployment]
```

| Chapter | Focus |
|---|---|
| Model foundations | Hub, model cards, checkpoints, tokenization, attention |
| Inference | Pipelines, logits, text generation, embeddings and RAG |
| Adaptation | Datasets, training loops, Trainer, PEFT, LoRA, QLoRA |
| Post-training | SFT, DPO, RLHF, GRPO, GPU training |
| Engineering | Metrics, quantization, model serving, production trade-offs |

## Official documentation

- [Hugging Face LLM Course](https://huggingface.co/learn/llm-course/)
- [Transformers](https://huggingface.co/docs/transformers)
- [Datasets](https://huggingface.co/docs/datasets)
- [PEFT](https://huggingface.co/docs/peft)
- [TRL](https://huggingface.co/docs/trl)
- [Accelerate](https://huggingface.co/docs/accelerate)

The sentiment inference core was verified in Colab; the remaining reference recipes may require appropriate packages, models and hardware. For choosing and building projects, see the [AI Engineering Toolkit](https://github.com/Nob1taaaa/ai-engineering-toolkit).

Feedback and focused corrections are welcome. Original personal study notes by Harshit Shah.
