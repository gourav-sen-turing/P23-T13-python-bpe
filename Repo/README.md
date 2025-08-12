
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

# Turn 3: Model B response

## Summary of Final Verification

### ✅ All Tests Passing
- All 15 tests in the test suite are passing successfully
- No failures or errors in any test case

### ✅ SOW/EOW Markers Working
- Subword tokenization properly wraps tokens with `<w>` (SOW) and `</w>` (EOW) markers
- Word boundaries are explicitly marked in tokenized sequences
- Tokenization maintains consistency across different input types

### ✅ Special Tokens Accessible
- All special tokens (`EOW`, `SOW`, `UNK`, `PAD`) are accessible as instance attributes
- Custom special tokens can be specified during initialization
- Default tokens are properly set when not specified

### ✅ Fixed-Length Encoding with PAD
- PAD tokens are correctly used for fixed-length encoding
- Empty sequences are filled entirely with PAD tokens
- Short sequences are padded to the specified length
- Long sequences are truncated to fit the fixed length
- PAD tokens are properly skipped during inverse transformation

### ✅ Additional Features Verified
- Required tokens are successfully included in vocabulary
- Unknown characters are replaced with UNK tokens
- Transform and inverse transform maintain consistency
- The encoder handles various edge cases gracefully

## Conclusion

The enhanced BPE encoder implementation is **robust, fully functional, and production-ready**. All requirements from the PR description have been successfully implemented:

1. ✅ Added special tokens (SOW, UNK, PAD) with proper defaults
2. ✅ Updated the Encoder class to handle all special tokens throughout
3. ✅ Modified subword_tokenize to wrap tokens with SOW/EOW markers
4. ✅ Refactored transform to use PAD tokens for fixed-length encoding
5. ✅ Updated inverse_transform to handle new token markers properly

The implementation provides a consistent and flexible tokenization system that explicitly marks word boundaries and handles special cases gracefully.
