---
type: paper
tags:
  - research/paper
  - research/speach-recognition
year: 2020
status: read
---

# Conformer: Convolution-augmented Transformer for Speech Recognition

**Authors:** Anmol Gulati, James Qin, Chung-Cheng Chiu, Niki Parmar, Yu Zhang, Jiahui Yu, Wei Han, Shibo Wang, Zhengdong Zhang, Yonghui Wu, and Ruoming Pang  
**Year:** 2020
**Arxiv / Link:** [arXiv:2005.08100](https://arxiv.org/abs/2005.08100)  
**Area:** Automatic Speech Recognition (ASR), End-to-End Speech Recognition

---

## Problem

Speech contains dependencies at different scales:

- **Local patterns:** phonemes and acoustic transitions are formed from nearby frames.
- **Global context:** identifying an ambiguous sound may require information from a distant part of the utterance.

The common architectures at the time handled only one side efficiently. Transformers use self-attention to model long-range, content-dependent interactions, but are not naturally biased toward fine-grained local patterns. CNNs efficiently learn local, translation-equivariant patterns, but need many layers or large receptive fields to represent global context. The paper asks whether both can be combined in one parameter-efficient end-to-end ASR encoder.

---

## Challenges

- Audio sequences are long. Full self-attention captures global information but has quadratic time and memory complexity in sequence length.
- Local acoustic patterns and long-range linguistic context must be represented together, rather than choosing a purely convolutional or purely attention-based encoder.
- The ordering and interaction of the convolution, attention, and feed-forward modules are not obvious. Parallel branches, convolution before attention, or attention before convolution are all reasonable choices.
- Better accuracy should not come only from making the model larger. The comparison therefore needs to cover small, medium, and large parameter budgets.
- Speech utterances have different lengths, so the positional representation should generalize beyond the lengths observed during training.

---

## Proposed Solution

The paper introduces the **Conformer**, an encoder that augments the Transformer with a convolution module. The intuition is:

> Self-attention learns global, content-based interactions, while convolution learns local, relative-offset-based correlations.

Before the Conformer blocks, two stride-2 convolution layers reduce the temporal resolution by a factor of 4 (from 10 ms input frames to 40 ms). The encoder then applies a stack of Conformer blocks.

### Conformer Block

Each block has the following order:

1. Feed-forward module (half-step residual)
2. Multi-head self-attention module
3. Convolution module
4. Feed-forward module (half-step residual)
5. Final layer normalization

For an input $x_i$, the block can be summarized as:

$$
\tilde{x}_i=x_i+\frac{1}{2}\operatorname{FFN}(x_i)
$$

$$
x'_i=\tilde{x}_i+\operatorname{MHSA}(\tilde{x}_i)
$$

$$
x''_i=x'_i+\operatorname{Conv}(x'_i)
$$

$$
y_i=\operatorname{LayerNorm}\left(x''_i+\frac{1}{2}\operatorname{FFN}(x''_i)\right)
$$

This **Macaron-style** arrangement sandwiches attention and convolution between two FFNs. Each FFN contributes only half of its output to the residual stream, instead of using one full-step FFN as in a standard Transformer block.

### Multi-Head Self-Attention Module

- Uses Transformer-XL relative sinusoidal positional encoding instead of absolute positional encoding.
- Relative position is a better match for speech because the relation between frames is more important than an absolute frame index.
- Uses pre-normalization, residual connection, and dropout to make deep models easier to train.

### Convolution Module

The module is:

`LayerNorm -> pointwise convolution -> GLU -> 1-D depthwise convolution -> BatchNorm -> Swish -> pointwise convolution -> dropout -> residual addition`

- The first pointwise convolution expands the channels by 2.
- The GLU gates half of those channels.
- The depthwise convolution captures local temporal structure cheaply because each channel is convolved independently.
- The second pointwise convolution mixes/projects the channels back to the model dimension.

### Feed-Forward Module

The FFN uses pre-normalization, two linear layers with an expansion factor of 4, Swish activation, and dropout. Compared with ReLU, Swish gave faster convergence in the authors' experiments.

### Decoder

The complete system is a **transducer model**, not only a Conformer encoder. All three configurations use a single-layer LSTM decoder. Therefore, the main architectural contribution is the encoder, while the reported WER measures the full Conformer-Transducer system.

---

## Contributions

- Proposes a single encoder block that models local acoustic features with convolution and global context with self-attention.
- Introduces the now characteristic ordering: `FFN -> MHSA -> Conv -> FFN`, with Macaron half-step residuals.
- Shows that the design is parameter-efficient across three budgets: 10.3M, 30.7M, and 118.8M parameters.
- Performs ablations on the convolution module, module ordering, Macaron FFNs, relative positional encoding, activation function, attention-head count, and convolution kernel size.
- Achieves state-of-the-art LibriSpeech results at the time: 1.9% WER on `test-clean` and 3.9% on `test-other` when using an external language model.

---

## Experimental Results

### Setup

- **Dataset:** LibriSpeech, approximately 970 hours of labeled speech, plus the provided 800M-word text corpus for the external language model.
- **Features:** 80-dimensional filterbanks from 25 ms windows with a 10 ms stride.
- **Augmentation:** SpecAugment with frequency-mask parameter $F=27$ and 10 time masks.
- **Tokenizer:** 1,000 word pieces.
- **Training:** Adam, Transformer learning-rate schedule, 10K warm-up steps, dropout of 0.1, variational noise, and $L_2$ regularization.
- **Implementation:** Lingvo.
- **External LM:** 3-layer LSTM with width 4,096, combined through shallow fusion. Its weight is selected on the development set.

### Main Results

![[images/results_libre.png]]

| Model | Parameters | No LM: test-clean / test-other | With LM: test-clean / test-other |
|---|---:|---:|---:|
| Conformer Small | 10.3M | 2.7 / 6.3 | 2.1 / 5.0 |
| Conformer Medium | 30.7M | 2.3 / 5.0 | 2.0 / 4.3 |
| Conformer Large | 118.8M | **2.1 / 4.3** | **1.9 / 3.9** |

The medium Conformer (30.7M) outperforms the 139M-parameter Transformer Transducer, which reports 2.4/5.6 without an LM and 2.0/4.6 with an LM. The large Conformer also improves over the similarly sized ContextNet-L, especially on the harder `test-other` split (4.3 vs. 4.6 without an LM and 3.9 vs. 4.1 with an LM).

The improvement is consistently larger on `test-other` than on `test-clean`. This suggests that combining local and global modeling is especially useful for more difficult acoustic conditions, although the paper does not isolate which conditions cause this gain.

### Important Ablations

- Removing the convolution sub-block increases `test-other` WER from 4.3 to 4.9. This is the strongest direct evidence that convolution is not an ornamental addition.
- Replacing the two Macaron FFNs with one FFN increases `test-other` WER from 4.3 to 4.5. Full-step residuals also give 4.5.
- Putting convolution **before** attention gives 4.5 dev-other WER; running convolution and attention in parallel gives 4.9; the proposed attention-then-convolution arrangement gives 4.4.
- Replacing depthwise convolution with lightweight convolution worsens dev-other WER from 4.4 to 4.8.
- Kernel sizes from 7 to 32 perform similarly; kernel 32 is best on dev WER at the second decimal place, while kernel 65 is worse. The method is therefore not extremely sensitive to one exact moderate kernel size.
- Varying the number of heads from 4 to 32 produces small and non-monotonic differences. More heads do not automatically improve test WER.

One caution: Table 3 applies several changes cumulatively while moving from Conformer toward a vanilla Transformer. The final degradation cannot be cleanly attributed to relative positional encoding alone.

---

## Strengths

- **Clear architectural motivation:** convolution and self-attention have complementary inductive biases that correspond well to the local and global structure of speech.
- **Strong parameter efficiency:** the 30.7M model beats a 139M Transformer Transducer, making the result more convincing than a comparison based only on the largest model.
- **Useful ablations:** the paper tests not only whether convolution helps, but also its position, type, kernel size, and interaction with the FFNs.
- **Consistent gains:** improvements appear across small, medium, and large configurations and both clean and other test sets.
- **Modular design:** the Conformer block can replace a Transformer encoder block without requiring an entirely new end-to-end framework.
- **Strong practical impact:** the combination became a general-purpose speech encoder design, not merely a LibriSpeech-specific scoring trick.

---

## Weaknesses / Limitations

- Evaluation is limited to **English LibriSpeech**, which is mostly read audiobooks. The paper does not establish robustness to conversational speech, accents, multilingual speech, far-field audio, or severe real-world noise.
- There is no streaming or latency evaluation. Unrestricted self-attention uses the full utterance, so the reported architecture is not directly suitable for low-latency online recognition without modifying attention or adding chunking.
- Self-attention remains quadratic in sequence length. The 4x convolutional subsampling reduces the cost but does not remove this scaling problem for very long recordings.
- The paper reports parameter counts but not FLOPs, memory use, training time, decoding speed, or real-time factor. Fewer parameters do not necessarily mean a cheaper production model.
- Some comparisons are not perfectly controlled: systems use different objectives, decoders, data processing, and external language models. The table demonstrates competitive end-to-end performance, but does not isolate encoder quality in every comparison.
- The best models were selected through hyperparameter sweeps under parameter limits, yet the search space, compute budget, number of runs, and variance across random seeds are not reported.
- Some ablations are cumulative rather than one-variable-at-a-time, which makes individual effects harder to interpret.
- The external LM is very large (three LSTM layers of width 4,096), but its parameter count and inference cost are not included in the Conformer parameter totals.
- There is no error analysis by utterance length, speaker, noise level, or linguistic category. WER alone does not explain *why* the model improves.

---

## Personal Notes

The main idea is simple but well matched to speech: **attention first builds a globally informed representation, then convolution refines local patterns inside that context**. The ablation where convolution before attention is worse supports this ordering, although the difference is small.

The paper's most persuasive result is not the absolute 1.9/3.9 WER. It is that the medium 30.7M model outperforms a 139M Transformer Transducer. That result supports the central claim of parameter efficiency.

The convolution block also contains GLU, BatchNorm, Swish, and two pointwise convolutions. So “convolution improves the Transformer” is slightly too broad: the reported gain belongs to this complete designed module. A finer ablation would be needed to identify which internal components matter.

---

## Reproducibility

The paper provides the core equations, model dimensions, number of layers and heads, kernel size, feature extraction, augmentation, optimizer, warm-up, regularization, decoder, and LM description. It also states that the models were implemented in Lingvo.
