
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

# Turn 1: Model A response

## Analysis of Required Functionality

Based on my analysis of the code and tests, here's what needs to be implemented:

### 1. **Fix the immediate bug**
- Line 32 has incorrect validation logic (`vocab_size >= 1` should be `vocab_size <= 1`)

### 2. **Special Token Handling**
The tests expect:
- **SOW (Start-of-Word)**: `<w>` - Should be added at the beginning of each word
- **EOW (End-of-Word)**: `</w>` - Already exists but needs proper integration
- **UNK (Unknown)**: `<unk/>` - For handling unknown characters
- **PAD (Padding)**: `<pad/>` - For fixed-length sequences

### 3. **Key Changes Required**

#### In `__init__`:
- Store the special tokens as instance variables (self.EOW, self.SOW, self.UNK, self.PAD)
- Handle `required_tokens` parameter properly
- Fix the vocab size validation

#### In `subword_tokenize`:
- Add SOW token at the beginning of the word
- Use self.UNK instead of hardcoded '<unk/>'
- Use self.EOW instead of hardcoded '</w>'

#### In `tokenize`:
- No major changes needed, but ensure it uses the updated `subword_tokenize`

#### In `transform`:
- Use self.PAD token for padding when fixed_length is specified
- Use self.UNK for unknown tokens
- Ensure special tokens are properly looked up in vocab

#### In `inverse_transform`:
- Handle SOW tokens properly during reconstruction
- Use self.SOW and self.EOW instead of hardcoded values
- Properly reconstruct words between SOW and EOW markers

#### In `fit`:
- Ensure required_tokens (including special tokens) are added to the vocabulary

#### In `count_tokens`:
- Use self.EOW instead of hardcoded '</w>'

#### In `byte_pair_counts`:
- Use self.EOW instead of hardcoded '</w>'

### 4. **Test Expectations**

From the test file, I can see:
- `test_bpe_encoder_fit`: Expects tokens to include SOW and EOW markers
- `test_single_letter_tokenizing`: Expects untrained encoder to produce SOW + UNK tokens + EOW
- `test_subword_tokenize`: Expects SOW at start and EOW at end
- `test_tokenize`: Expects SOW/EOW markers around each word
- `test_fixed_length_encoding`: Expects PAD token to be used for padding
- `test_required_tokens`: Expects required tokens to be in vocabulary
- `test_eow_accessible_on_encoders`: Expects EOW to be accessible as encoder.EOW
- `test_unknown_char_handling`: Expects UNK to be accessible as encoder.UNK

### 5. **Implementation Strategy**

1. First fix the vocab_size validation bug
2. Add instance variables for all special tokens in `__init__`
3. Update all methods to use instance variables instead of hardcoded tokens
4. Ensure `required_tokens` are properly handled in the `fit` method
5. Update `subword_tokenize` to add SOW at the beginning
6. Ensure all special tokens are added to vocabulary during fitting
7. Update `inverse_transform` to handle SOW/EOW properly

The main challenge will be ensuring backward compatibility while adding these new features, and making sure the token IDs are assigned correctly when special tokens are added to the vocabulary.
