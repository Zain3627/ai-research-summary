# Research Notes: Understanding AI One Paper at a Time

This repository is my growing collection of notes on the research that shaped modern artificial intelligence.

## Why I Built This

I am passionate about understanding how influential AI systems work—not just knowing their names or headline results. Reading the original papers helps me connect the ideas behind today's models, question the authors' choices, and develop the research skills needed to build better systems in the future.

My goal is to turn each paper into a clear, structured explanation that I can revisit and that may help other learners approach the field with confidence. This is a long-term learning project, so the collection will continue to evolve as I study new topics, improve earlier notes, and move from understanding results toward reproducing selected experiments.

## What I Contribute

For each completed paper, I aim to provide more than a short abstract. My notes break down:

- The problem and challenges addressed by the paper
- The proposed architecture or method
- The paper's main contributions and experimental results
- Strengths, limitations, and reproducibility considerations
- My personal interpretation of why the work matters
- Diagrams or figures that support the explanation

These notes are written in my own words as a learning resource. They are not substitutes for the original papers, which are included or linked for reference.

## Current Paper Notes

| Paper | Year | Main idea |
| --- | ---: | --- |
| [Distributed Representations of Words and Phrases and their Compositionality](papers/NLP/Word2Vec/Word2Vec.md) | 2013 | Efficient word and phrase embeddings with negative sampling and subsampling |
| [Attention Is All You Need](papers/LLM/attention%20is%20all%20you%20need/attention_is_all_you_need.md) | 2017 | The Transformer architecture and multi-head self-attention |
| [Outrageously Large Neural Networks: The Sparsely-Gated Mixture-of-Experts Layer](papers/LLM/MoE/MoE.md) | 2017 | Scaling model capacity through sparse conditional computation |
| [BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding](papers/LLM/BERT/BERT.md) | 2018 | Deep bidirectional pre-training with masked language modeling |

See the [reading list](reading_list.md) for completed papers and topics I plan to study next.

## Repository Structure

```text
.
├── README.md          # Project purpose and overview
├── reading_list.md    # Reading progress and planned papers
├── template.md        # Structure used for new paper notes
└── papers/
    ├── LLM/           # Notes on language-model architectures
    └── NLP/           # Notes on foundational NLP methods
```

Each paper directory generally contains the original paper as a PDF, my Markdown analysis, and an `images/` directory when the notes use supporting figures.

## Direction

The next stages of this project are to expand the collection across language modeling, retrieval, generative models, and computer vision; revisit older notes as my understanding deepens; and add reproducibility work for selected papers when implementations are available.

## Contributing

Thoughtful corrections, reading suggestions, and discussions are welcome. If you find an inaccurate explanation or want to recommend an important paper, please open an issue or submit a focused pull request. Any contribution should preserve the repository's emphasis on clear explanations, critical reading, and links to primary sources.

## A Note on the Work

This repository documents an ongoing learning journey. Some planned papers and experiments are not yet complete, and the notes reflect my understanding at the time they were written. I value accuracy and will continue refining the material as I learn.
