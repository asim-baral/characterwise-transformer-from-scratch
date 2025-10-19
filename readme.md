# Character-wise Transformer from Scratch

A PyTorch implementation of a character-level Transformer model for text generation. This project implements a transformer architecture that learns to generate text character by character, trained on a **8million characters of Reverend Insanity** (which I am currently reading).

## Model Training

The model is trained the novel with the following specifications:
- Training data size: 8M characters (out of ~20M total)
- Number of epochs: 8
- Learning rate: 5e-3 to 5e-4
- Loss function: Cross-entropy loss
- Optimizer: Adam
- Training is done with model saved after each epoch found in models folder.

## Inspired From
- [Andrej Karpathy - Let’s Build GPT: From Scratch](https://www.youtube.com/watch?v=kCc8FmEb1nY)
- [Natural Language Processing with Transformers - O’Reilly](https://www.oreilly.com/library/view/natural-language-processing/9781098136789/)