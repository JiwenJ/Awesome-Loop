# Awesome Loop: reading guide

[← Back to papers and resources](../README.md#papers-and-resources)

## Suggested reading order

These selections follow the [full timeline](../README.md#papers-and-resources), newest first. Use the questions to find a starting point or [browse by topic](../README.md#browse-by-topic) for more papers and resources.

| Date | Topic | Title | Reading question |
| :---: | :--- | :--- | :--- |
| 2026-12-11 | Architecture · Resource | [Inkling 2 Mini Base](https://thinkingmachines.ai/news/inkling-2-mini-base/) | Which parts of the looped model can we study before assistant post-training? |
| 2026-12-10 | Mechanisms | [Depth Without Composition](https://arxiv.org/abs/2612.17704) | If an intermediate fact becomes easier to decode, does the next pass use it to retrieve a second fact? |
| 2026-12-07 | Training · Resource | [Dory in NeMo](https://github.com/NVIDIA-NeMo/Automodel/pull/5032) | How are the pass schedule, backward horizon and post-update normalization controlled separately? |
| 2026-12-07 | Optimization · Resource | [Looped MoE and Muon](https://zaychikliu.github.io/blog/2026/loop-optimizer-codesign-stage0-protocol/) | How would you test whether unequal gradient contributions across passes matter after orthogonalization? |
| 2026-12-05 | Adaptation · Resource | [Controlled adapter tests](https://01.me/en/2026/12/looped-adapter-qwen-think-less/) | How much of a reduction in generated tokens survives a single-pass control trained on the same examples? |
| 2026-11-23 | Scaling · Resource | [GLM-5.4](https://z.ai/blog/glm-5.4?lang=en) | How does scaling the number of shared passes compare with adding parameters? |
| 2026-11-20 | Mechanisms · Resource | [Interpreting Inkling 2 Mini](https://www.goodfire.com/research/interpreting-inkling-2-mini) | How can a shared layer read an earlier pass through a deeper layer? |
| 2026-11-20 | Architecture · Resource | [Inkling 2 Mini](https://thinkingmachines.ai/news/inkling-2-mini/) | How do three passes through the middle layers affect generated token counts and reasoning traces? |
| 2026-11-10 | Adaptation · Resource | [Recurrent GLiDE](https://fastino.ai/blog/recurrent-looped-transformers-glide) | How do the choice of repeated layers and the size of each update affect a frozen decision model? |
| 2026-10-05 | Evaluation | [Revision risk](https://www.mdpi.com/2076-3417/16/19/9857) | When measuring early exits, what changes if we hold the answer scoring rule fixed? |
| 2026-09-15 | Serving | [LoopSpec](https://arxiv.org/abs/2609.17184) | How do early loops draft tokens while deeper loops verify them? |
| 2026-09-08 | Vision · Resource | [Looped MMDiT](https://www.sensetime.com/cn/news/looped-mm-di-t-scaling) | How do intermediate supervision and self-modulation change the value of later passes in image generation? |
| 2026-09-01 | Scaling | [SMELT](https://arxiv.org/abs/2609.01343) | How does a looped MoE compare with an unlooped MoE at matched FLOPs, non-embedding parameters and KV cache size? |
| 2026-08-01 | Training · Resource | [Nanbeige4.2-3B](https://hub.baai.ac.cn/view/56807) | What changes when a team introduces recurrence from the start of training or retrofits an existing checkpoint? |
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

**Related** marks selected HRM/TRM-family recursive reasoners, equilibrium/feedback reasoning, partial expert sharing, depth-looped hybrid/SSM models and selected comparisons with latent feedback or other forms of iterative computation. These provide useful comparisons but need not implement the same within-token Transformer-depth recurrence. Their summaries state what is actually repeated. **Survey** marks reviews and substantive position/taxonomy papers rather than new architecture results.

Ordinary autoregressive decoding, chain-of-thought generation, agent/tool feedback loops, diffusion denoising schedules alone, and recurrence over sequence time alone do not qualify as core Loop research. A paper that merely mentions a looped model is insufficient. Compare parameter count, training FLOPs, inference FLOPs, cache memory, data, and tuning separately: parameter efficiency alone does not establish compute efficiency.

**Resource** marks an article, tutorial, experiment, model release, poster or software change that documents a looped model or method. The track also identifies the resource type. Study notes synthesize earlier work. An experiment design describes a proposed test, and an implementation entry records a software change.

**Code** links point to implementations provided or linked by the authors. **Project** and **Model** links are labeled separately. A missing Code link means no public author implementation is listed; it does not establish that none exists. Community implementations are not relabeled as official code.

## Date conventions and ordering

- Use the arXiv **v1 submission date in UTC**. Keep the documented original date when arXiv explicitly identifies two records as versions of the same work. Link both versions in one row.
- Papers first posted before 2025 and published at a 2025 venue appear in their original year and month. The track lists the venue, and each paper counts once.
- For other papers, use the earliest verified public version. On OpenReview, check the [first public date](https://docs.openreview.net/getting-started/frequently-asked-questions/how-do-i-locate-the-date-a-submission-is-made-public) (`odate`, UTC). A private submission or a decision can precede public access. Keep links to later proceedings in the same row.
- Preserve month-only dates as `YYYY-MM` and place them after all exact dates for that month. Label journal issue dates when the first online date is unknown.
- If the only reliable date is when IEEE Xplore added the paper, link that record and label it **Indexed by IEEE Xplore**. Keep works with no verifiable date in a separate table until a source is available.
- Date each resource by its own publication, release, presentation or merge. If a paper has a later tutorial or model release, keep the paper at its original date and place the resource at its own date.
- List papers and resources together in the same monthly table, newest first. Sort all entries from the same day alphabetically by full title, ignoring case and type.
- Use the same order for the reading guide and each topic's links. Order topics by their newest entry. Use each entry's date consistently across the repository.

## Contributing

Issues and PRs are welcome. Include the primary URL, a date source, a brief explanation of the loop mechanism or resource, and any author-linked implementation. Choose Core, Related or Survey for papers first posted in 2025 or 2026. For earlier papers, use Paper followed by the 2025 venue. For a resource, use Resource followed by its type. Check earlier titles and versions, insert the entry in its original month and update the counts and badges. Check the two neighboring rows and any links in the topic index or reading guide.
