---
type: paper
tags:
  - research/paper
  - research/llm
  - research/interpretability
year: 2026
status: read
---

# Can Dialects Be Steered Like Languages? Sparse Neurons and Distributed Directions in Arabic LLMs

**Authors:** Kareem Elozeiri, Mervat Abassy, Omar Kallas, Fahim Dalvi, Preslav Nakov, Kentaro Inui, and Nadir Durrani
**Year:** 2026
**Arxiv / Link:** https://arxiv.org/abs/2607.03936
**Area:** LLMs, Mechanistic Interpretability, Arabic NLP

---

## Problem
Arabic is not one language but a family of varieties: Modern Standard Arabic (MSA), the formal written language, and many spoken dialects such as Egyptian, Moroccan, Levantine and Gulf. Most Arabic training data is MSA, while dialectal text is scarce. As a result, Arabic LLMs tend to answer in MSA, or in a mix of MSA and dialect, even when the user writes in dialect. This makes them less useful for conversational agents and cultural content, where natural dialect matters.

Fine-tuning on dialect data is the obvious fix, but that data is limited. The paper asks a different question: **where and how is dialect encoded inside the model, and can we use those internal representations to steer generation toward a dialect at inference time, without changing any weights?**

---

## Challenges
- Previous work showed that *languages* can be controlled through language-specific neurons and steering directions. But dialects are not separate languages. They share vocabulary, morphology and script with MSA and with each other, so their boundaries are fuzzy.
- Because of this overlap, it is not obvious whether dialect information is **localized** in a few neurons or **distributed** across the whole representation.
- Evaluating dialect generation is hard. An automatic dialect classifier can say an answer is "very Egyptian" even if it is nonsense, so quality and authenticity must be measured together.
- Parallel dialect data is limited and uneven across dialects.

---

## Proposed Solution
The authors compare two inference-time interventions on a frozen model. One is **sparse** (neuron steering) and one is **distributed** (vector steering). Both act as control mechanisms and, at the same time, as causal probes of how dialects are represented. ![image](images/method_overview.png)

### 1. Neuron-based steering
**Finding the dialect neurons (LAPE).** Following the LAPE framework (Tang et al., 2024), they feed the model text in each variety (MSA, Cairo, Rabat, Doha, Riyadh, Aleppo, Beirut) and measure, for every MLP neuron, how often it is active for each dialect. These activation probabilities are normalized into a distribution, and its **entropy** is the LAPE score. Low entropy means the neuron fires mostly for one or a few dialects. A neuron is selected as dialect-associated if:
- it is in the **top 5%** of activation probability for at least one dialect (it actually fires), and
- it is in the **bottom 1%** of LAPE scores (it is highly selective).

**Steering.** During decoding, the activations of the selected neurons are rescaled: target-dialect neurons are multiplied by α > 1, and MSA and competitor-dialect neurons can be multiplied by γ, γ_comp < 1. The ablations showed that **only α matters**. Suppressing MSA or other dialects did not help consistently and sometimes hurt fluency, so the final setup only amplifies the target dialect (α = 2 for ALLaM, α = 4 for Fanar).

### 2. Vector steering
**Extracting the direction.** Using parallel MSA–dialect sentence pairs from the MADAR corpus, each sentence is passed through the model, and the mean hidden state at layer ℓ is recorded. The steering vector is the average difference between the dialect and MSA activations:

$$
v_\ell^k = \frac{1}{N}\sum_{i=1}^{N}\left(h^\ell(s_i^k) - h^\ell(s_i^{\text{MSA}})\right)
$$

Because both sentences in a pair have the same meaning, the content cancels out and what remains is the "MSA → dialect" direction. A clever detail: the sentences are placed in the **assistant turn** of the chat template, so the vector captures how the model *generates* dialect, not how it *reads* it.

**Injection.** A forward hook adds the scaled vector to the residual stream at every generation step: h_new = h + α·v. No retraining or weight updates are needed.

**Is there really a dialect direction?** Before steering, they project the mean hidden states of ten Arabic cities onto their principal components (PCA) for three models (ALLaM, Fanar and Jais-2). Dialects do not collapse to one point. They form clusters that roughly follow **real-world geography**: Rabat and Tunis on one side, the Gulf cities on the other, and the Levantine cities in between. The model learned a "map" of Arabic varieties without ever being told about dialects. ![image](images/dialect_pca.png)

---

## Contributions
- The first study showing that Arabic dialects are **causally steerable** inside LLMs, through both sparse neurons and distributed activation directions.
- A neuron-level map of where dialect lives in Arabic LLMs (late layers) and how dialects share neurons with each other and with MSA.
- A direct comparison of neuron steering, vector steering and explicit prompting, evaluated with an automatic dialect metric (AL-QASIDA ADI2), an LLM judge, and 7,200 blind human ratings.
- A residual-subspace coverage analysis that **explains** why neuron steering is weaker: the selected neurons cover only a small part of the dialect direction.
- Released code and artifacts ([mbzuai-nlp/arabic-dialect-steering](https://github.com/mbzuai-nlp/arabic-dialect-steering)).

---

## Experimental Results

### Setup
- **Models:** ALLaM-7B-Instruct (32 layers) and Fanar-1-9B-Instruct (42 layers), two Arabic-centric models trained on different data.
- **Data:** MADAR parallel sentences (12k pairs for Cairo, Rabat, Beirut and Doha; 2k for Riyadh and Aleppo). Ablations use Egyptian and Moroccan; the final evaluation covers Egyptian, Moroccan, Saudi and Syrian.
- **Evaluation:** ADI2 = P(dialectal) × P(correct dialect) and its regional version macro-ADI2; Gemini 2.5 Flash as a judge (dialect authenticity, coherence, fluency, MSA formality, scored 1–5); and 8 native annotators scoring 7,200 outputs blind.

### Where do dialect neurons live? (interpretability findings)
These two figures were for me the most interesting part of the paper, because they show **how the model internally organizes Arabic varieties**.

**Dialect neurons are concentrated in the last layers.** In ALLaM, layers 29–31 hold 69.5% of all dialect neurons, with a peak at layer 30. Fanar shows the same pattern over a wider band (layers 37–41 hold 50.6%), plus a small tail in the middle layers. The early layers have almost none. This suggests that dialect is not mainly encoded as early surface cues (spelling, local word forms). It emerges near the **output**, where the model decides which word to write next ("فين" or "أين"?). That makes these layers natural control points for dialectal style. ![image](images/neuron_layer_distribution.png)

**MSA is separate, and dialects share neurons by region.** The Jaccard overlap between neuron sets shows that MSA shares very few neurons with any dialect (average 0.09 in ALLaM, 0.14 in Fanar), while dialects share much more with each other (0.40 and 0.55). The highest overlaps are between geographic neighbours, such as Aleppo–Beirut (Levantine) and Doha–Riyadh (Gulf). This tells us three things:
1. These are not generic "Arabic detector" neurons. If they were, MSA would share them too.
2. Dialects are not isolated modules either. The model seems to have **reusable regional sub-circuits**.
3. MSA-based neuron interventions are unlikely to transfer to dialects, because the boundary between MSA and dialect is sharp.

![image](images/neuron_overlap.png)

### Tuning vector steering
With α = 2, every layer was tested as the injection point. In **Fanar**, all metrics peak in the middle layers (19–24) and MSA formality falls exactly where dialect quality rises, which confirms the vector really moves the model from MSA toward dialect. In **ALLaM**, ADI2 keeps rising toward the final layers while the judge score stays flat, a first sign that **ADI2 alone can be misleading**. Layers were therefore chosen by judge score. The coefficient ablation showed that Moroccan is more fragile than Egyptian: pushing harder raises ADI2 but lowers quality. Steering only the first **30 generated tokens** was enough. ALLaM keeps the dialect on its own after 10–20 tokens, while Fanar needs sustained injection. The vector direction is also stable: from about 4k pairs on, it barely changes. ![image](images/vector_layer_ablation.png)

### Mono-dialect prompts (user writes in dialect)
Vector steering gives the best or near-best judge scores in every case. For Fanar it even **beats explicitly asking for the dialect** in all four dialects. For ALLaM it is on par with explicit prompting. Neuron steering raises ADI2 for Egyptian and Moroccan, but its judge scores are often **below the unsteered baseline**. Explicit prompting leads on raw ADI2, yet vector steering matches or beats it on the judge, another case where ADI2 does not capture output quality. ![image](images/mono_dialect_results.png)

Human evaluation confirms these trends: vector steering gives the most authentic dialect and the lowest MSA formality in all eight model–dialect groups. The one exception is **Fanar on Moroccan**, where annotators rated the steered output less fluent and less coherent than the baseline, a trade-off that the LLM judge did not catch. ![image](images/human_evaluation.png)

Statistical tests (Wilcoxon with Holm–Bonferroni correction) show that 96 of 120 judge comparisons are significant. Vector steering beats neuron steering in 38 of 40 tests, while only 7 of the 27 significant neuron vs. unsteered differences favour neuron steering. The conclusions also hold after removing the MADAR portion of the evaluation set, which rules out overlap between the steering data and the test data.

The qualitative examples make the difference easy to see: the unsteered answer drifts to MSA, neuron steering gives a partial shift, and vector steering produces natural dialect. ![image](images/qualitative_examples_allam.png)

### MSA prompts (user writes in MSA, model must answer in dialect)
This is the hardest test, because the model has no dialect in the prompt to "reinforce". **Neuron steering failed completely**: dialect authenticity dropped to the minimum and ADI2 to zero. Vector steering still produced dialectal output, clearly in ALLaM for all six targets (judge scores 3.7–4.5), but only weakly in Fanar, whose ADI2 stays close to zero for most dialects. In both models the scores are lower than in the mono-dialect setting. So sparse neurons can **reinforce** a dialect that is already present but cannot **induce** one, while the distributed direction can override the prompt's register. ![image](images/msa_to_dialect_results.png)

### Why does vector steering win? (residual-subspace coverage)
To explain the gap, the authors measure how much of each dialect steering vector lies inside the subspace spanned by the selected neurons' output directions. Although the LAPE neurons are less than 1% of the MLP dimensions, they cover a **meaningful but small** part of the dialect direction: up to about 21% in ALLaM (Cairo) and only 5–10% in Fanar. The rest of the direction is outside the reach of these neurons. ![image](images/residual_coverage.png)

A comparison with random neuron sets of the same size and layer distribution shows that the selected neurons are **better than random** for most dialects, especially Cairo, and for every dialect in Fanar. But some of ALLaM's coverage (e.g. Rabat) is barely above random. ![image](images/coverage_vs_random.png)

This closes the story nicely: **dialect information is both sparse and distributed**. The neurons are real and interpretable, but they hold only a slice of the dialect signal, so turning them up can only partly move the model, while the vector moves the whole thing.

### Cost
Both methods add almost no inference cost. Vector steering has no significant per-token overhead (raw latency rises about 17% only because its answers are longer), and neuron steering adds about 1.35% per token.

---

## Strengths
- **It answers a real interpretability question with causal evidence**, not just correlation. The neurons and directions are not only found but also intervened on, and the effect on the output is measured.
- **The interpretability figures are very informative.** The layer distribution, the neuron overlap heatmap and the PCA map together give a clear picture of how an Arabic LLM organizes MSA and dialects: dialect emerges in late layers, MSA is separated from spoken dialects, and dialects are arranged by geography.
- **The two methods are not only compared but the gap is explained** through the residual-subspace coverage analysis, with a random-neuron baseline to check that the coverage is meaningful.
- **Very careful evaluation:** three kinds of metrics, 7,200 blind human ratings, judge–human agreement, inter-annotator agreement, significance tests, a contamination check and latency measurements.
- **Honest about metric failures.** The paper repeatedly shows where ADI2 or the LLM judge disagree with humans, instead of reporting only the best-looking metric.
- **Practical:** no retraining, negligible cost, and only a few thousand parallel pairs are needed for a stable direction.
- Very relevant for Arabic NLP, where dialect support is a real problem for users.

---

## Weaknesses / Limitations
- Only two Arabic-centric models of 7–9B parameters. It is not clear whether the findings hold for larger or multilingual models (the authors also mention this).
- Dialect coverage is limited, and the mapping between MADAR cities and benchmark dialects is approximate and hard to extend.
- The LAPE thresholds (top 5%, bottom 1%) are fixed, so it is possible that a different neuron selection would cover more of the dialect direction.

---

## Personal Notes
I really liked this paper. It turns a real problem for Arabic users, LLMs defaulting to MSA, into a clean interpretability study.
- **Main takeaway:** dialect information is both sparse and distributed. Neurons help explain and reinforce a dialect, but reliable control needs the distributed direction.
- **Most valuable part:** the interpretability figures. Together they show how the model organizes Arabic varieties: dialect neurons sit in the last layers, MSA is separated from the spoken dialects, and neighbouring dialects share neurons and sit close in representation space.
- **Open questions:** do steering vectors transfer between neighbouring dialects, and can directions be built for low-resource dialects without large parallel corpora?

---

## Reproducibility
The paper is highly reproducible. Code and artifacts are released on GitHub, both models are publicly available, and the data (MADAR, AL-QASIDA) is public. All selection thresholds, layers, coefficients, token budgets, the judge prompt, the explicit-prompt baseline and the significance analysis are described in the appendices.
