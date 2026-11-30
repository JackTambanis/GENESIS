# GENESIS v3

GENESIS is a small AI language model I built and trained from scratch. It generates text in a story format by predicting one token at a time.

I originally started this project because I wanted to understand how language models work, so I decided to try building one myself.

## About

GENESIS uses a Transformer architecture and was trained using PyTorch on a Google Colab Tesla T4 GPU.

The model was trained on stories, so it's mainly designed to generate story-style text from a prompt. I also built a simple website where you can enter a starting sentence and see what GENESIS comes up with.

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

It wasn't made by taking an existing pretrained model and modifying it.

## Running it

1. Download the repository.
2. Open the project folder.
3. Open a terminal in that folder.
4. Run:

   ```bash
   py -m http.server 8000
   ```

5. Go to http://localhost:8000.

Enter a story starter and see what GENESIS generates.

## Limitations

GENESIS is still a small experimental model. Its stories won't always make sense, and it can sometimes repeat itself or produce strange sentences.

## Credits

- Training data: TinyStories (CDLA-Sharing-1.0)
- Training: PyTorch
- Browser inference: ONNX Runtime Web

## Licence

The project's code is licensed under the MIT License. See the `LICENSE` file for details.

The dataset and model weights may have separate licensing terms.
