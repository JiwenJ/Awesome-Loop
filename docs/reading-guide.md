# Awesome Loop: reading guide

[← Back to the paper list](../README.md#papers-20252026)

## Suggested reading order

These papers follow the [full timeline](../README.md#papers-20252026), newest first. Use the questions to find a starting point or [browse by topic](../README.md#browse-by-topic) for more papers.

| Date | Topic | Paper | Reading question |
| :---: | :--- | :--- | :--- |
| 2026-09-15 | Serving | [LoopSpec](https://arxiv.org/abs/2609.17184) | How do early loops draft tokens while deeper loops verify them? |
| 2026-09-01 | Scaling | [SMELT](https://arxiv.org/abs/2609.01343) | How does a looped MoE compare with an unlooped MoE at matched FLOPs, non-embedding parameters and KV cache size? |
| 2026-07-17 | Scaling | [Loop the Loopies!](https://arxiv.org/abs/2607.16051) | Which architecture and post-training choices matter when training compute is fixed? |
| 2026-07-16 | Memory | [Looped Latent Attention](https://arxiv.org/abs/2607.15456) | How can a model compress the sequence of KV states and reconstruct the cache for each pass? |
| 2026-06-16 | Training | [Loop-μP](https://arxiv.org/abs/2606.18524) | How should residuals scale with unique depth and loop count for learning rates to transfer? |
| 2026-05-08 | Memory | [MELT](https://arxiv.org/abs/2605.07721) | How does one gated cache per physical layer change memory use as the loop count grows? |
| 2026-04-22 | Scaling | [Iso-Depth Scaling Laws](https://arxiv.org/abs/2604.21106) | How much is a shared pass worth at fixed executed depth, and how does truncation change the estimate? |
| 2026-04-14 | Training | [Parcae](https://arxiv.org/abs/2604.12946) | How does input injection affect stability during training and at greater inference depth? |
| 2026-04-13 | Mechanisms | [Mechanistic Analysis](https://arxiv.org/abs/2604.11791) | What do fixed points and repeated stages reveal about a model's reasoning process? |
| 2026-02-11 | Adaptive depth | [LoopFormer](https://arxiv.org/abs/2602.11451) | How can a single model support multiple inference budgets? |
| 2025-10-29 | Pretraining | [Ouro](https://arxiv.org/abs/2510.25741) | How does Ouro learn to allocate depth during large-scale language modeling? |
| 2025-10-28 | Serving | [Parallel Loop Transformer](https://arxiv.org/abs/2510.24824) | Which steps can overlap when different tokens use the same recurrent block? |
| 2025-10-06 | Reasoning | [TRM](https://arxiv.org/abs/2510.04871) | How can one small network alternate between revising a latent state and updating an answer? |
| 2025-07-14 | Adaptive depth | [Mixture-of-Recursions](https://arxiv.org/abs/2507.10524) | Which tokens get another pass, and how does routing affect their KV cache? |
| 2025-07-02 | Mechanisms | [Latent Chain-of-Thought?](https://arxiv.org/abs/2507.02199) | How much of Huginn's arithmetic can we read from its intermediate states? |
| 2025-06-26 | Reasoning | [HRM](https://arxiv.org/abs/2506.21734) | How do two recurrent modules exchange information at different timescales? |
| 2025-05-25 | Theory | [A Formal Comparison Between Chain of Thought and Latent Thought](https://arxiv.org/abs/2509.25239) | Which computations can latent loops and explicit chains of thought express? |
| 2025-02-24 | Theory | [Reasoning with Latent Thoughts](https://arxiv.org/abs/2502.17416) | When can shared layers simulate a chain of reasoning? |
| 2025-02-07 | Pretraining | [Huginn](https://arxiv.org/abs/2502.05171) | How does Huginn spend more inference compute without generating extra tokens? |

## Scope and inclusion policy

**Core** papers repeatedly apply a learned Transformer layer, block, or stack along computational depth, or substantively analyze, train, stabilize, retrofit, route, or accelerate that mechanism. Both fixed and adaptive loop counts qualify. Explicitly looping pretrained layers, partially looped attention, and looped diffusion Transformers are included when recurrence is part of the architecture or inference method.

**Related** marks selected HRM/TRM-family recursive reasoners, equilibrium/feedback reasoning, partial expert sharing, and depth-looped hybrid/SSM language models. These provide useful comparisons but need not implement the same within-token Transformer-depth recurrence. Their summaries state what is actually repeated. **Survey** marks reviews and substantive position/taxonomy papers rather than new architecture results.

Ordinary autoregressive decoding, chain-of-thought generation, agent/tool feedback loops, diffusion denoising schedules alone, and recurrence over sequence time alone do not qualify as core Loop research. A paper that merely mentions a looped model is insufficient. Compare parameter count, training FLOPs, inference FLOPs, cache memory, data, and tuning separately: parameter efficiency alone does not establish compute efficiency.

**Code** links are author- or paper-linked implementations. **Project** and **Model** links are labeled separately. A missing Code link means no public author implementation is listed; it does not establish that none exists. Community implementations are not relabeled as official code.

## Date conventions and ordering

- Use the arXiv **v1 submission date in UTC**. Keep the documented original date when arXiv explicitly identifies two records as versions of the same work. Link both versions in one row.
- For other papers, use the earliest verified public version. On OpenReview, check the [first public date](https://docs.openreview.net/getting-started/frequently-asked-questions/how-do-i-locate-the-date-a-submission-is-made-public) (`odate`, UTC). A private submission or a decision can precede public access. Keep links to later proceedings in the same row.
- Preserve month-only dates as `YYYY-MM` and place them after all exact dates for that month. Label journal issue dates when the first online date is unknown.
- If the only reliable date is when IEEE Xplore added the paper, link that record and label it **Indexed by IEEE Xplore**. Keep works with no verifiable date in a separate table until a source is available.
- Sort the timeline, earlier preprints, reading guide and each topic's links from newest to oldest. Sort same-day papers alphabetically by full title, ignoring case. Order topic rows by the first paper in each row. Use the same date for a paper wherever it appears.
- Date resources by the release, presentation or article itself. A later announcement leaves the paper's position unchanged.

## Contributing

Issues and PRs are welcome. Include the primary paper URL, date source, a brief explanation of what is looped, the Core, Related or Survey label, and any author-linked implementation. Check earlier titles and versions, insert the work in its original month and update the counts and badges. Check the two neighboring rows and any links to the paper in the topic index or reading guide.
