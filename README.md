# GENESIS v3

GENESIS is a language model I built myself. It was trained from scratch and generates text by predicting what comes next.

I started this project because I wanted to understand how AI language models work, so I decided to try building one of my own.

## About

GENESIS uses a Transformer architecture and was trained using PyTorch on a Google Colab Tesla T4 GPU.

I also built a simple website where you can enter a prompt and see what the model generates. The model runs in your browser using ONNX Runtime Web.

## Model specs

- **Parameters:** ~4.3 million
- **Layers:** 6
- **Attention heads:** 6
- **Embedding size:** 192
- **Context length:** 512 tokens
- **Vocabulary:** 4,000 tokens
- **Tokenizer:** Byte-level BPE
- **Architecture:** Transformer

## Training

GENESIS was trained on the [TinyStories dataset](https://huggingface.co/datasets/roneneldan/TinyStories).

It started with randomly initialised weights and learned by predicting the next token in a sequence of text.

It wasn't built by taking an existing pretrained model and changing it.

## Running it

1. Download the repository.
2. Open the project folder.
3. Open a terminal in that folder.
4. Run:

   ```bash
   py -m http.server 8000
   ```

5. Go to http://localhost:8000.

That's it. You can start entering prompts and generating text.

## A few things to know

GENESIS is still a small experimental model. It doesn't always produce sensible text and it isn't designed to work like ChatGPT.

I'm continuing to experiment with it and hopefully improve it in future versions.

## Credits

- Training data: TinyStories (CDLA-Sharing-1.0)
- Training: PyTorch
- Browser inference: ONNX Runtime Web

## Licence

The project's code is licensed under the MIT License. See the `LICENSE` file for details.

The dataset and model weights may have separate licensing terms.
