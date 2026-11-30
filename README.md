# GENESIS v0.1

GENESIS is a small AI language model I built and trained from scratch. It generates text in a story format by predicting one token at a time.

I started this project because I wanted to understand how language models work, so I decided to try building one myself.

## About

GENESIS uses a Transformer architecture and was trained using PyTorch on a Google Colab Tesla T4 GPU.

The model was trained on stories, so it's mainly designed to generate story-style text from a prompt. I also built a website where you can enter a starting sentence and see what GENESIS comes up with.

## Model specifications

| Specification | Details |
|---|---|
| Parameters | ~4.3 million |
| Architecture | Transformer |
| Layers | 6 |
| Attention heads | 6 |
| Embedding size | 192 |
| Context length | 512 tokens |
| Vocabulary size | 4,000 tokens |
| Tokenizer | Byte-level BPE |
| Training framework | PyTorch |
| Training hardware | NVIDIA Tesla T4 |
| Model format | ONNX |

## How the model works

GENESIS takes the input text and converts it into tokens using its BPE tokenizer.

These tokens are passed through the Transformer, which uses six layers of masked self-attention and feed-forward networks to process the text.

The model then predicts probabilities for the next token. It chooses one and adds it to the output. This process repeats to generate a story.

## Training

GENESIS was trained on the [TinyStories dataset](https://huggingface.co/datasets/roneneldan/TinyStories).

It started with randomly initialised weights and learned by predicting the next token in a sequence of text.

It wasn't made by taking an existing pretrained model and modifying it.

## Running GENESIS

To run GENESIS locally:

1. Download or clone this repository.
2. Make sure these files are in the same folder:
   - `index.html`
   - `GENESIS-v3-browser.onnx`
   - `GENESIS-v3-tokenizer.json`
3. Open a terminal in the project folder.
4. Run:

   ```bash
   py -m http.server 8000
   ```

5. Open http://localhost:8000 in your browser.

Enter a story starter and see what GENESIS generates.

An internet connection is needed to load ONNX Runtime Web.

## Temperature and Top-K

GENESIS has two settings that control how it chooses the next token when generating text.

![GENESIS Generation Settings](images/genesis-generation-settings.png)

### Temperature

Temperature controls how predictable or random the generated text is.

- **Low (0.1–0.5):** More predictable text.
- **Medium (0.6–1.0):** A balance between predictability and randomness.
- **High (1.1–2.0):** More random and less predictable text.

A higher temperature doesn't make GENESIS smarter. It changes how it chooses between possible next tokens.

### Top-K

Top-K controls how many of the most likely next tokens the model can choose from.

- **Top-K 10:** Only considers the 10 most likely tokens.
- **Top-K 40:** Considers the 40 most likely tokens.
- **Top-K 100:** Gives the model more options.
- **Top-K 0:** Disables Top-K filtering, allowing the full vocabulary to be considered.

**Tip:** Try setting Top-K to `0` and experimenting with different temperatures to see how the generated stories change.

## Limitations

GENESIS is still a small experimental model. Its stories won't always make sense, and it can sometimes repeat itself or produce strange sentences.

It isn't designed to work like ChatGPT. Its main purpose is generating story-style text.

## Credits

- **Training data:** [TinyStories](https://huggingface.co/datasets/roneneldan/TinyStories)
- **Training framework:** PyTorch
- **Browser inference:** ONNX Runtime Web
- **Tokenizer:** Hugging Face Tokenizers

## Licence

The project's code is licensed under the MIT License. See the `LICENSE` file for details.

The training dataset and model weights may have separate licensing terms.
