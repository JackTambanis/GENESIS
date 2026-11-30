# GENESIS v3

GENESIS is a small AI language model I built and trained from scratch. It generates text in a story format by predicting one token at a time.

I started this project because I wanted to understand how language models work, so I decided to try building one myself.

## About

GENESIS uses a Transformer architecture and was trained using PyTorch on a Google Colab Tesla T4 GPU.

The model was trained on stories, so it's mainly designed to generate story-style text from a prompt. I also built a website where you can enter a starting sentence and see what GENESIS comes up with.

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

## Generation settings

GENESIS has two settings that change how it generates stories.

### Temperature

Temperature controls how predictable or random the generated text is.

- **Low temperature (0.1–0.5):** More predictable and consistent text.
- **Medium temperature (0.6–1.0):** A balance between predictability and randomness.
- **High temperature (1.1–2.0):** More random and less predictable text.

A higher temperature doesn't make the model smarter. It just changes how it chooses the next token.

### Top-K

Top-K controls how many possible next tokens the model can choose from.

- **Top-K 10:** Only considers the 10 most likely next tokens.
- **Top-K 40:** Considers the 40 most likely next tokens.
- **Top-K 100:** Gives the model more possible choices.
- **Top-K 0:** Turns off Top-K filtering, allowing the model to consider the full vocabulary.

**Tip:** Try setting Top-K to `0` and experimenting with different temperatures to see how the generated stories change.

## Limitations

GENESIS is still a small experimental model. Its stories won't always make sense, and it can sometimes repeat itself or produce strange sentences.

It isn't designed to work like ChatGPT. Its main purpose is generating story-style text.

## Credits

- **Training data:** [TinyStories](https://huggingface.co/datasets/roneneldan/TinyStories) (CDLA-Sharing-1.0)
- **Training framework:** PyTorch
- **Browser inference:** ONNX Runtime Web
- **Tokenizer:** Hugging Face Tokenizers

## Licence

The project's code is licensed under the MIT License. See the `LICENSE` file for details.

The training dataset and model weights may have separate licensing terms.
