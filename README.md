Tokenizer — From-Scratch Implementation of BPE

A from-scratch implementation of a Byte Pair Encoding (BPE) tokenizer, built by following Andrej Karpathy's "Let's build the GPT Tokenizer" video. I built this to understand how tokenization works under the hood, and how small changes in tokenization can affect an LLM's output.

Overview:

The tokenizer is trained on raw text data, learning merge rules by repeatedly combining the most frequent adjacent pairs of tokens. These merges are then used to encode new text into tokens and decode tokens back into text.

Features:
Trains a vocabulary from raw text using iterative pair merging
Encodes text into token IDs
Decodes token IDs back into text
Shared merging/pair-counting logic reused across both encoding and decoding
Regex-based pre-tokenization, splitting text into chunks before applying BPE
How It Works
Training —> Raw text is fed into the tokenizer, and the most frequent pairs of adjacent tokens are repeatedly merged to build up a vocabulary of merge rules.
Encoding —> New text is broken down and the learned merges are applied in order to convert it into token IDs.
Decoding —> Token IDs are mapped back to their original text using the same merge/pair logic in reverse.
Regex pre-tokenization — Before BPE is applied, text is split into larger chunks using a regex pattern, which helps prevent merges across unrelated character types (e.g. letters and punctuation).

Usage

git clone <https://github.com/VareshAnand/tokenizer>
cd <tokenizer>
jupyter notebook tokenizer.ipynb

What I Learned

Understanding the core logic behind encoding and decoding merged pairs took a fair amount of work to properly wrap my head around, especially getting the merge and pair-counting functions to work consistently for both encoding and decoding.

Credits

Built by following Andrej Karpathy's Let's build the GPT Tokenizer video.
