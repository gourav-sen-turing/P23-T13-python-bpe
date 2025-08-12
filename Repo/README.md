
# BPE [![Build Status](https://travis-ci.org/soaxelbrooke/python-bpe.svg?branch=master)](https://travis-ci.org/soaxelbrooke/python-bpe)

AKA Byte Pair Encoding.  Learns a vocab and byte pair encoding for provided white-space separated text.

## Usage

```bash
$ pip install -e git+https://github.com/soaxelbrooke/python-bpe.git#egg=bpe
```

```python
""" Artificially small vocab size chosen for demonstration.  my_corpus.txt file is line separated text. """
from bpe import Encoder

encoder = Encoder(vocab_size=1024)
line_iter = (line for line in open('my_corpus.txt') if len(line) > 0)
encoder.fit(line_iter)

example = 'Rare words handled inconcievably well.'
print(encoder.tokenize(example))
print(encoder.transform([example]))
print(encoder.inverse_transform(encoder.transform([example])))
```

# Turn 1: Model B response

## Analysis Summary

Based on my analysis of the code and tests, here's what I understand needs to be done:

### Current State:
1. The encoder already has constants defined for `DEFAULT_SOW`, `DEFAULT_UNK`, and `DEFAULT_PAD` (lines 16-18)
2. The `__init__` method accepts these as parameters but doesn't store them as instance variables
3. There's a critical bug in vocab_size validation (line 31-32) that's preventing any tests from running
4. The code has hardcoded special tokens in several places instead of using the instance variables

### What the Tests Expect:

1. **Token Accessibility**: Tests expect `encoder.EOW`, `encoder.SOW`, `encoder.UNK`, and `encoder.PAD` to be accessible as instance attributes
2. **Tokenization with SOW/EOW markers**:
- `subword_tokenize()` should return tokens wrapped with SOW at the start and EOW at the end
- `tokenize()` should include SOW markers at the beginning of each word
3. **Fixed-length encoding with PAD tokens**: When `fixed_length` is specified, padding should use the PAD token
4. **Unknown character handling**: Unknown characters should be replaced with the UNK token
5. **Required tokens support**: Special tokens passed in `required_tokens` should be included in the vocabulary
6. **Inverse transform**: Should properly handle SOW/EOW markers when converting back to text

### Implementation Approach:

1. **Fix the vocab_size validation bug** - This is preventing all tests from running
2. **Store special tokens as instance variables** in `__init__`:
- `self.EOW = EOW`
- `self.SOW = SOW`
- `self.UNK = UNK`
- `self.PAD = PAD`
3. **Update `subword_tokenize`**:
- Add SOW at the beginning of the token list
- Use `self.UNK` instead of hardcoded `'<unk/>'`
- Use `self.EOW` instead of hardcoded `'</w>'`
4. **Update `tokenize`**:
- Add SOW markers for each word's subword tokens
5. **Update `transform`**:
- Use `self.UNK` and `self.PAD` instead of hardcoded values
- Look for PAD in both word_vocab and bpe_vocab
6. **Update `inverse_transform`**:
- Use `self.SOW` and `self.EOW` instead of hardcoded values
7. **Update other methods**:
- `byte_pair_counts` and `count_tokens` to use `self.EOW`
- Ensure required_tokens are properly handled in the fit process
8. **Handle required_tokens**:
- Store `self.required_tokens = required_tokens or []`
- Ensure these tokens are added to the vocabulary during fit

The key insight is that the tests expect a consistent token wrapping pattern where each word's subword tokens are wrapped with SOW...EOW markers, making the token boundaries explicit.


# Turn 3: Model A response

## Final Summary

All verifications have been completed successfully! Here's what we've confirmed:

### ✅ **1. All 15 Tests Passing**
The complete test suite runs successfully with all tests passing.

### ✅ **2. SOW/EOW Markers Working**
- Words are properly tokenized with SOW/EOW markers
- Unknown words are broken into subwords wrapped with `<w>` ... `</w>`
- Known words from vocabulary are kept as single tokens

### ✅ **3. Special Tokens Accessible**
- All special tokens (EOW, SOW, UNK, PAD) are accessible as instance attributes
- Custom special tokens can be set during initialization
- Tokens are properly used throughout the tokenization process

### ✅ **4. Fixed-Length Encoding with PAD**
- PAD tokens are correctly added to achieve fixed-length sequences
- Empty strings are handled properly (filled entirely with PAD tokens)
- Long sequences are truncated to the specified length
- PAD tokens are properly skipped during inverse transformation

## Key Features Verified:

1. **Robust Token Handling**: The encoder now consistently uses instance variables for all special tokens
2. **Word Boundary Marking**: SOW/EOW markers make word boundaries explicit in tokenized sequences
3. **Unknown Character Support**: Unknown characters are properly replaced with UNK tokens
4. **Padding Support**: Built-in PAD token support eliminates the need for external padding
5. **Backward Compatibility**: Default values ensure existing code continues to work
6. **Flexibility**: Special tokens can be customized for different use cases

The enhanced BPE encoder is now production-ready with comprehensive special token support! 🎉
