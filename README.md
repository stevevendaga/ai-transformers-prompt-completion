# AI text completion with Transformers

A generation pipeline continues a sentence and exposes the generated text field.

[Read the notebook](main.ipynb)

## Try it

Run a short prompt twice and distinguish the supplied prefix from the generated continuation.

## Setup

Open [main.ipynb](https://colab.research.google.com/github/stevevendaga/ai-transformers-prompt-completion/blob/main/main.ipynb) in Colab with a GPU. Add `HF_TOKEN` to Colab Secrets and grant this notebook access. Install the packages below in a new first cell, then run the notebook in order.

```python
%pip install -q "python-dotenv" "torch" "transformers>=4.53,<5" "huggingface-hub" "sentencepiece" "sacremoses" "protobuf"
```
