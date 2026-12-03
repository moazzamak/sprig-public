# Priority notice

Dated: 2026-09-20 (updated 2026-12-03, r31)

This repository anchors priority for the geode.network project's
claims.
The claims are stated below in final-system language. They are
bound to sealed evidence by the hash manifest in
`EVIDENCE_MANIFEST.sha256` (manifest hash:
`8fe5817535885a83f26c8b863c4508ad4779778b7da3d807a833384b1738f59c`),
which lists the sha256 of the whitepaper
(`PAPER_ADDITIVE.tex`) and of each sealed evidence file. The
evidence files themselves remain private until the project's own
publication schedule; the hashes bind any later disclosure to
this date.

Amendments are recorded as subsequent commits of this
repository; each commit's SHA is an anchor for the revision it
contains. Revisions: r1 `0b2f2860` (initial claims); r2
`c8ad70b` (audit shadow and serve-refit measured); r3
`6ea5dc4` (the training-side leg measured at small scale - all
three prediction parts carry measurements); r4 `9b84fcd`
(abstract states the port-back to unconverted networks;
span-level r2 and intervention evidence sealed); r5 `d6ad73c`
(the data-starvation sentence measured - starved vs hard
patches separated on the audited network); r6 `bc627ba`
(pre-wormhole measurement marking pass; claims unchanged); r7
`b2c1dbc` (the fifteen-layer wormhole chain's decode battery
and zero-shot gate are measured and pass - the pending marker
becomes a result; RS-5 evidence sealed); r8 `258aa6e` (the
conversion instruments measured on a second modality - a
trained ViT's MLP blocks reproduce at R2 1.0 and substituting
all six leaves CIFAR-10 accuracy exactly the network's own;
GC-V1/GC-V2 evidence sealed); r9 `bf4bb1c` (the vision
key-attribution ladder measured - 0.7722 / 0.7695 / 0.7519 /
0.7235 at 3/4, 1/2, 1/4, 1/8 keys against 0.7732; GC-V3
evidence sealed); r10 (this commit: the closed-form field
classifier bounded - 36.1 percent against the convnet's 56.4
at matched parameters across all four registered levers;
known-limit 12 states the bound; V-E1 series evidence
sealed); r11 (this commit: readability and prior-art delta
pass - integration-back passages restated as measured deltas
over the linear-probe, deep-supervision, dataset-cartography,
and self-distillation lines, twelve citations added; internal
cell codes replaced by descriptive names; claims unchanged);
r12 (this commit: the transfer-back prediction framed as a
registered composition claim over its cited ingredients; the
serve-refit and training-target dose curves stated (2,300 vs
36,500 stream tokens; the target-weight sweep); claims
unchanged). r13 (this commit: the composed conversion
measured - int8-pack stages with the four-layer wormhole chain hold
the battery at 0.5547 against the teacher 0.5938 with perplexity 17.24
against 15.80; the mixed-cache and incremental-carrier serving ladders
measured, flat at 15 tokens per second from 1k to 8k context;
pc_wormhole_pack_battery, pc_speed_mixedcache, and pc_incremental_carrier
evidence sealed; the manifest re-binds lm_d4_gates to its appended
d4_mc_kmap arm, prior content unchanged). r14 (this commit: the cache metric restated in the published
convention of cache bytes per token held - the final form writes
128 KiB of key-value cache per token against the teacher 144, the
four carrier layers instead holding a fixed 0.14 MiB, or 13 MiB
incremental, that summarizes the whole prefix and drops nothing;
the abstract constant-memory wording corrected to scope the carrier
layers; the mixed-cache chain input stream disclosed at 5 KiB per
token; known-limit 8 states the deployment mitigation of routing
mathematics to external primitives, framed as a new formulation
with nothing claimed; claims otherwise unchanged). r15 (this commit: the prior-art pass for the wormhole
carrier and the incremental cache - the compressed-memory family
cited (Compressive Transformers, Infini-attention, Landmark
Attention, LM-Infinite, Dynamic Memory Compression, Mamba, RWKV),
the displacement stated as summarized-not-windowed with nothing
dropped; claims unchanged). r16 (this commit: the wormhole-vs-linear-attention relation
stated - the far field is a linear-attention recurrence with a
frozen hard-assignment kernel, while the retained set stays exact
softmax under one shared normalization (Katharopoulos and random
feature attention cited); claims unchanged). r17 (this commit: the delivered converted network is anchored -
the full Sprig conversion of Qwen3-4B (all thirty-six attention
layers on the wormhole carrier, all thirty-six feed-forwards as
int8-derived additive readouts) is bound by hash through
`SPRIG_ARTIFACT_ANCHOR.md` and through its shipped checksum file,
now listed in the manifest; the current whitepaper marks the
four-chain serving passages pending the full-carrier
re-measurement, presentation only; claims unchanged). r18 (this commit: the converted network made self-contained -
the retained base-model tensors (the token embedding with the
tied head, the norms and the attention projections, 2.5 GiB) now
ship inside the package, so the download is 4.6 GiB with nothing
else fetched and no base-model dependency at runtime; the
parts-loaded and base-loaded serving paths are gated bit-exact
against each other; the artifact digests are re-anchored (package
digest 44a886b9 over 53 files, checksums.json 9e9392de); the
model card gains a start-here section for users new to Hugging
Face; claims unchanged). r19 (this commit: the delivered
conversion restated on the adopted exact-window configuration -
band 512 with the ring grown to match: perplexity 18.56 against
the teacher's 15.80 on the forty-thousand-token slice, inside
the registered +5 flag (the sealed band-64 form read 31.37),
MMLU 0.5391 with boolq improved from 0.500 to 0.625; the exact
recent-window width is measured as the quality dial (64 / 128 /
192 / 256 / 512 rows read 31.37 / 25.29 / 23.17 / 21.12 /
18.56) at a cost of 72 MiB of fixed state, single-stream speed
unchanged at about 16 tokens per second, batched throughput
93.4 (batch 8) and 70.2 (batch 16) tokens per second; a
center-tracking variant measured inert (0.006); the continuation
repetition gate remains the measured limit at 0.04-0.85 against
the 0.21 bar; both papers' bibliographies were verified against
live records and repaired where wrong; artifact re-anchored
(package digest fa78d2bb over 54 files, checksums.json
6a0cd361); the model card and paper restate the numbers above). r20 (this commit: the cross-network map positioned against the nearest
lines - model stitching certified by use, relative representations, and
function-preserving transforms cited, with the instruments that read the
map itself stated against them (a per-layer correspondence census scored
against a shuffled-control floor, a closed-form lens fitted from paired
activations and scored on a held-out grid, an output-preserving
reconditioning under a warp-spectrum monitor with an identity control);
the superposition complexity line cited for the capacity side;  six
references added; claims unchanged). r21 (this commit: the transfer track is measured and stated in the paper - one closed-form read across paired networks: the validation (a real arm of +0.179 nats of the 0.597-nat gap with a rank-flat shuffled floor of +0.073 and +0.106 nats pairing-specific), the rank curve (+0.111 to +0.213 nats; captures 0.186 to 0.386), the coherence profile (no argmax-level steering; no induced repetition), donor economy (quality is not transferability; count is not the lever; a 0.10-nat donor screen), the differential artifact (40 to 77 MB against a 2,944 MB donor; +0.039/+0.045 nats on the coding domain), the mode gate (retention 1.00x; outside-domain change to zero), cluster-routed fits (+0.044 capture over the global fit, a shuffled-assignment control at +0.2345), and the seed special case specified as the production receiver; the abstract, introduction, conclusion and open-measurements list extend to four tracks; seventeen transfer-track evidence files sealed;  the claims list gains the transfer claim). r22 (this commit: the mode gate's mixed-stream measurement stated - gate accuracy 0.983 across eight coding/wiki block alternations; the domain gain retained and larger than on the pure stream (+0.064/+0.087 nats at ranks 128/256); the outside-domain change within 0.006 nats; the hard and soft gates identical under saturated discrimination; the transition band measured at sixteen positions; and the theme-concentration criterion restated at the composition level - a temporary cost at the concentration step is admissible if the seed-with-patches composition recovers it, measured as seed-plus-concentration-plus-patches against seed-plus-patches at a matched budget; claims otherwise unchanged). r23 (this commit: the post-hoc read addition and the long-context carrier read measured - the sharp read column is addable after training through three admitted paths with the tables frozen (a zero-weight column bit-exact against the checkpoint at 117.21; a closed-form fit onto the model's own logits at +0.13 perplexity; a head-only fine-tune improving the checkpoint by one perplexity, 117.21 to 116.21); the long-context carrier read recovers planted facts at full-attention parity at eight thousand tokens (1.000 against 1.000 at matched sharpening; 826 visited keys per query; 1.6 MiB of fixed state), the unit-temperature read finding its planted key at rank zero but diluting it with length (2.1e-2 at two thousand tokens to 4.2e-3 at eight thousand), and the per-cluster-statistics read holding the measured contrast (0.102); the residency open item states the million-token envelope being targeted; three evidence files sealed; claims otherwise unchanged; manifest 780a8fe3). r24 (this commit: the modular delivery direction recorded on the public record (12 Sep 2026) - one language-agnostic core with per-language arms and gated task experts, stated in the paper with its first measured pieces (the concept layer's analogy structure at 0.585 top-1 against a 0.045 shuffled-pair null over 7,753 in-class questions; a cross-lingual concept table of 5,000 English concepts matched to Chinese renderings through a public dictionary, covering half of the corpus's content-word tokens and sixty percent of the Chinese character mass; and the Chinese corpus at 1.05 billion characters over sixty-six shards with fewer than one character in a thousand outside the class list) and three registered predictions, each naming its instrument (differential transfer across languages at no less than half the source-language gain; language selection as an exclusive per-segment gate at the mode gate's measured zero-collateral level; and the tool call as one more output arm with the tool, never the model, holding authoritative state and validation); these are predictions, not results; the deciding cells are registered and being built; three evidence files sealed; claims otherwise unchanged; manifest 168f5ff8). r25 (this commit: the cross-lingual concept-table size restated as a parameter of the measurement, not a limit - five thousand concepts at this iteration, scaled in later iterations as coverage requires; claims unchanged; manifest e9ac227a). r26 (this commit: the vision from-scratch comparison scoped - the CIFAR-10 test measured the construction and a parameter-matched convnet on the same modest corpus; state-of-the-art vision encoders train on corpora orders of magnitude larger, out of reach at this budget, so the choice of the conversion route is a constraint of data and budget at least as much as a property of the construction; the measurement bounds the construction at matched parameters on one corpus and says nothing about it at scales this program cannot reach; claims unchanged; manifest 21b92fdb). r27 (this commit: the cross-lingual and vocabulary line stated - the alignment, shared-vocabulary, token-free, latent-space and localization lines each audited with the object, task and use differences stated (the object is the read states of two independently built, from-scratch word-level models with fully disjoint vocabularies; the task is article retrieval on interlinked pairs against shuffled-pair and no-map nulls, sentence-level translation explicitly out of scope; the use is the carriage that attaches a task lobe in a second language), fifteen references added, the per-language-vocabulary sentence placed in the language track, the attachable skill patch named "lobe" throughout, and one evidence file sealed (the vocabulary/de-localization sweep with its coverage probe); claims unchanged; manifest b7be4498). r28 (this commit: the vocabulary iteration scaled and measured - the current cut keeps twenty-four thousand concept units from the first cut's five thousand: the kept set carries 99.6 percent of the English stream's unit mass and 99.9 percent of the Chinese, with held-out mapped coverage 96.7 and 99.8 percent; the surface binding audited to zero punctuation-glued duplicates, and the traditional/simplified surface variants of one unit unified (one thousand and sixteen pairs merged), regional rendering left to the client by locale; the head read estimated about twice as cheap as at the uncut table; three evidence files sealed (concept-table build report, full-corpus stream statistics, vocabulary-cut sweep); claims unchanged; manifest bc3734a8). r29 (this commit: the compressed-serving law measured and stated - dropping keys within the converted network's stages damages branch selection first (open-ended text loops on damaged variants at mild drops while the short-answer knowledge curve stays monotone), and the damaged variants serve under a decode-time selection control (the published DRY penalty on tokens that would continue an earlier same-context span, at its published defaults) whose envelope is measured: text behavior holds to about 85 percent of the shipped stage counts; the knowledge axis is control-invariant (per-question identical answers with and without the control) and flat to about 87.5 percent of the shipped counts, first degrading below that; below about 80 percent the form enters a degenerate-coherence regime the control does not repair (detected by a distinct-bigram floor); the control's active ingredient is the first-repeat trigger, not its cooldown weighting; long-output drift drops roughly tenfold with the residual citation-style spirals occurring in the uncompressed model itself, so long-form comparisons are read relative to the uncompressed form; thirty-three evidence files sealed (control and plain probes across the keep-fraction curve, the variant ablations, the nine-point MMLU curve with control reads, and the long-form baseline set); the claims list gains the compressed-serving claim). r30 (this commit, 2026-12-01: unified PAPER_ADDITIVE.tex updated across all four verified tracks with standard ML nomenclature crosswalk alongside internal names, explicitly scoping the early-phase 3D SDF, multimodal, conversion, and paired-transfer measurements as non-finalized baselines predating the newer additive language-model mechanisms; adds measured from-scratch language-model breakthroughs through 1 December 2026: four-way comparison against a parameter-matched Qwen3-style Transformer, split MUON-key plus batched GPU Cholesky-value pretraining (-0.07452 bpb solo at 1.008x wall, -0.01965 bpb super-additive synergy with always-active shared expert slice, selective-backward masked Gram accumulation, empirical 0.008 RMS trust region, post-SWA Cholesky re-anchor), tanh-bounded Bilinear GLU slots (-0.0173/-0.0232 bpb), zero-thaw OOD orthogonal birth (0.0 step-0 logit drift, -0.0121 post-growth bpb), width-gated MetricBank plus SubtopicIndex 10x passive scaling (115.32M params in 1.88 GiB VRAM, constant 15 active slots/layer, -0.0593 bpb), placement-invariant dense/host-paged MUON streaming (dense_v1), Cholesky-compatible decoupled-w2 recurrent encoder neck Loop-v2 (12/12 matched leg wins, -0.0133 sealed bpb, 1.487x Proposition-2 4K prefill omission, 16.39x-51.28x exact bounded-halo edit reuse at 0.0 FP32 drift), detached-backbone shift-invariant Shannon-entropy suffix memory across orders 2..8 (eliminating +0.02145 bpb joint copy-shortcut regression by construction while gaining -0.05976 sealed, -1.78366 at 64K, and -1.42899 at 1M reprise), slot-local INT4/INT8 serving (-49.1% resident bytes at <= +0.00016 bpb drift), unified lossless speculative decoding (4.15x-4.39x, 186.9-200.6 tok/s on one RX 9070 XT at 100% greedy parity), and measured negative hardware results; expands Prior Art to attribute FlexOlmo, DEMix, BTM/BTX, DeepSeekMoE, GLU/SwiGLU, RHO-1, U-MoLT, Bounded-Halo, Plato's Key, and Plato's Imprint; excludes unverified exploratory proposals; twenty-seven new canonical JSON receipts sealed (126 files total); manifest 5b1d80ae). r31 (this commit, 2026-12-03: PAPER_ADDITIVE.tex updated with the fractal seed + arms + lobes modular grammar (seed = spine + banks; spine != seed) and December 1-3, 2026 verified measurements: signed-arm 1-Lipschitz Eikonal subspace lobes beating a parameter-matched CNN on raw-pixel CIFAR-10 (73.27% vs 68.47%, +21.56 pp over unsigned patch SDF, 0.0 revocation leakage), frozen-seed RL lobe with Eikonal guardrail achieving 1.000 OOD AUROC and 0.0000 bpb outside-domain drift (0/32 sealed docs routed, 100% target activation), soft-2 local submap routing over 1.05M single-pass tokens (2.09243 vs 2.10033 equal-MAC global GLU), 589.38M-parameter passive topic-page bundle serving at 633.0-634.1 tok/s in 0.216 GiB peak VRAM with 0.0 dense-vs-paged drift, chunked relevance store (3.81x store MAC cut, 4.0x passive pool), EMA core-topic prototype self-routing (-0.0044 sealed bpb, 0.00173 blind-vs-oracle CE gap), exact algebraic 1.97x FP32 RDNA 4 kernel acceleration (591.8 to 300.8 ms at bit-matched loss 3.4848), self-calibrating dynamic growth (SNR / relative deceleration triggers, SVD-rank vertical routing, uncapped width) with full dense-vs-streamed placement parity across Loop-v2, MetricBank, Bilinear GLU, shared spine, and routed Cholesky, and the zero-lattice, zero-ECC / P=BQP cryptographic agility profile (SHA3-384 digests, hash-only XMSS/SLH-DSA, Classic McEliece + HKDF-SHA384 PSK, prime-field MPC, Zero-EOA SHA3-384 commit-reveal withdrawals, and explicit exclusion of elliptic-curve / KZG / Groth16 primitives in favor of hash-only STARKs); paired negative results (passive topic head/bank/embed, hyperbolic head, Pade/wavelet swap, Eikonal LM neck, standalone Eikonal topic router, BF16 bank AMP) reported beside positive results; twenty-nine new canonical receipts and specification anchors sealed (155 files total); manifest 8fe58175; SPRIG_ARTIFACT_ANCHOR.md private receipt path updated to evidence/json/).

## Claims

1. A pretrained transformer's pointwise feed-forward layers can
   be converted, layer by layer, into closed-form frozen-key
   stages - the layer's own gate and up directions as keys, one
   ridge solve as the readout - that reproduce the layer's
   function on held-out rows (R^2 1.0 at full keys), with the
   residual structure, norms, positions, and head kept verbatim.
2. The conversion carries a measured property set: exact
   per-stage attribution, deterministic replay, growth by frozen
   addition, and gated composition - properties a
   gradient-trained network does not have.
3. Mid-model softmax attention can be converted to a
   training-free retrieval carrier (sink, local band, routed
   clusters exact; diffuse mass summarized as a monopole),
   admitted only through exactness, census, perplexity, and
   decode gates, and measured as a chain whose error does not
   compound. Composed with the int8-pack stages over all
   thirty-six layers, the delivered converted network holds the
   binding battery at 0.5391 against the teacher's 0.5938 with
   perplexity 18.56 against 15.80 on the forty-thousand-token
   slice; the four-layer intermediate held 0.5547 and 17.24.
   The width of the exact recent window is the measured quality
   dial (31.37 at 64 rows to 18.56 at 512, at a fixed state size
   per row). The form serves with a fixed 0.19 GiB state at any
   context, and the continuation repetition gate remains its
   measured limit.
4. The epistemic layer is separable from the conversion: the
   per-patch instruments (fit error, coverage, novelty) attach
   to any conventionally trained network without converting it.
   Measured by the audit shadow on a never-converted teacher,
   with per-layer readings matching across devices exactly.
5. One trained network's behavior can be read into another, frozen,
   through one closed-form solve of paired states: the
   pairing-specific transfer is +0.106 nats of a 0.597-nat gap
   (rank-128 real arm +0.179 with a rank-flat shuffled floor of
   +0.073), the read is a distributional recalibration rather than
   an argmax-level steering, donor quality is not transferability
   and donor count is not the lever (a same-family pair overlaps
   about 70 percent), and the transfer ships as a domain
   differential tens of megabytes against a gigabytes-scale donor
   with a mode gate that holds outside-domain behavior fixed. The
   intended production receiver is the project's own from-scratch
   seed.

6. The prediction, stated with its instruments named: the
   serve-refit law detaches from the conversion (a per-layer
   closed-form refit on a network's own served stream is a
   maintenance step for any network), and local least-squares
   targets can be inserted into training itself.

7. The converted network's stages can be compressed further by
   dropping keys; damaged variants serve under a decode-time
   selection control - a penalty on any token that would continue
   a span already present in the same context (the published
   DRY form at its published defaults). Measured with the
   control: text behavior holds to about 85 percent of the
   shipped stage counts; the knowledge axis (MMLU) is unchanged
   by the control (per-question identical answers) and stays
   flat to about 87.5 percent of the shipped counts, first
   degrading below that; under about 80 percent the text enters
   a degenerate-coherence regime the control does not repair,
   detected by a distinct-bigram floor. The control's active
   ingredient is the first-repeat trigger; cooldown weighting
   adds nothing measurable, and on the uncompressed form it
   changes no measured answer. Long outputs: drift drops roughly
   tenfold and the residual citation-style spirals occur in the
   uncompressed model itself; long-form comparisons between a
   variant and the uncompressed form are read relative to the
   uncompressed form.

8. A from-scratch, LayerNorm-free, domain-partitioned additive language
   backbone using tanh-bounded Bilinear GLU expert slots (strictly
   linear in their residual output matrix W2 under relative update norm
   clipping), an always-active shared expert slice, and zero learned
   router matrices can be trained by split block-coordinate optimization
   pairing grouped MUON on nonlinear keys with periodic batched GPU
   Cholesky solves on linear values (masked to nonzero-gradient rows
   under selective backpropagation and bounded by a calibrated 0.008
   per-layer RMS trust region). Measured gains: -0.07452 bpb solo for
   batched GPU Cholesky at 1.008x wall time, -0.01965 bpb super-additive
   interaction with the shared expert slice, -0.0173 / -0.0232 bpb for
   Bilinear GLU slots, 0.0 step-0 logit drift (-0.0121 bpb post-growth)
   for zero-thaw OOD orthogonal birth, and -0.0593 sealed bpb across 1x
   to 10x passive SubtopicIndex bank scaling (115.32M parameters in
   1.88 GiB VRAM at constant 15 active slots per layer) under
   placement-invariant dense/host-paged MUON execution (dense_v1).

9. Naive Mixture-of-Loops recurrence fails on LayerNorm-free Cholesky
   stacks due to operating-point nonlinearity across shared W2 and
   loop blindness across identical lower-layer inputs; placing causal
   cross-loop attention at the neck entry, sharing nonlinear bilinear
   keys, and solving zero-initialized per-loop linear output matrices
   W2^(r) via masked GPU Cholesky (Loop-v2) restores 0.0 birth parity
   and wins 12 of 12 matched continuation cells (-0.0133 sealed bpb,
   -0.0327 1M reprise). Pairing Loop-v2 with cross-only upper sequence
   mixing over neck states yields exact Proposition-2 decoder omission
   across wide topic-dispatched layers (1.487x 4K prefill speedup, 0.0
   FP32 diff) and exact bounded-halo edited-prompt suffix reuse
   (W_eff = 328; 16.39x faster at 16K and 51.28x faster at 64K at
   constant ~28 ms latency and 0.0 FP32 drift).

10. Training a non-parametric suffix cache jointly with a neural
    backbone induces a measurable parametric copy shortcut (+0.02145
    raw held-out bpb regression). Training variable-order (2..8)
    logit-space suffix blend weights and shift-invariant normalized
    Shannon-entropy slopes H(p) strictly on detached backbone logits
    eliminates raw-backbone gradient distortion by construction while
    gaining -0.05976 sealed bpb, -1.78366 bpb at 64K natural context,
    and -1.42899 bpb causal 1M-token exact repeated-passage recall at
    zero GPU VRAM. Reusing the identical O(1) incremental rolling-hash
    state drives 32.4x-55.6x faster bit-exact edit count diffs and
    4.15x-4.39x lossless speculative decoding (186.9-200.6 tok/s on one
    16 GiB RX 9070 XT at 100% greedy parity), alongside slot-local INT4
    bank plus INT8 unembedding residency (-49.1% weight bytes at <=
    +0.00016 bpb drift).

11. Scope boundary across all claims: general language reasoning on
    the from-scratch seed remains unproven (sealed MMLU-256 sits near
    chance at 28%-33% on raw pretrained checkpoints); 1M recall is
    exact repeated-passage recall rather than semantic retrieval;
    supplied document topics remain the primary training baseline while
    open-prompt routing across all 128 topics is under evaluation;
    and early-phase 3D SDF, multimodal, conversion, and transfer
    measurements (Claims 1-7) predate the mechanisms in Claims 8-13
    and remain open to re-measurement rather than finalized ceilings.

12. A modular additive system decomposes fractally as LM = seed + arms
    + lobes (seed = spine + banks; spine != seed), where modality arms
    and attachable skill or domain lobes reuse the same LayerNorm-free
    spine-plus-banks stack with domain-specific heads behind a frozen
    zero-pickle SeedContract and four deterministic composition guards
    (compatibility, 1-Lipschitz Eikonal support containment, signed-
    distance gating, and zero-collateral non-interference). Measured
    Eikonal-lobe outcomes: on raw-pixel CIFAR-10 at a 10K-parameter
    budget, a signed-arm Eikonal subspace lobe achieves 73.27% accuracy
    (12,497 params), beating a parameter-matched CNN control (68.47%,
    +4.80 pp) and jumping +21.56 pp over unsigned patch SDFs (51.71%)
    with exact 0.0 class-revocation leakage; on a frozen language seed,
    a 184.8k-parameter RL-trained lobe guarded by a 1-Lipschitz Eikonal
    subspace achieves 1.000 OOD AUROC and 0.0000 bpb outside-domain
    drift on sealed general text (0/32 documents routed) while
    activating 100% on target tasks (+1.56 pp GSM-mini); and over 1.05M
    single-pass tokens, soft-2 local submap routing beats equal-MAC
    global Bilinear GLU (2.09243 vs 2.10033 sealed bpb). Matched
    controls falsified hyperbolic heads, Pade/wavelet atom swaps,
    Eikonal language necks, and standalone Eikonal topic routers.

13. Host-paged passive topic bundles, self-routing alignment, exact
    algebraic kernels, and self-calibrating dynamic growth extend the
    single-card language stack without altering its linear-in-W2
    invariant: a 589.38M-parameter 64-topic passive bundle stored in
    579.9 MiB host RAM serves sustained decode at 633.0-634.1 tok/s
    across 256 to 4,096 tokens inside 0.216 GiB peak GPU VRAM (18.39
    MiB active page) with exact 0.0 dense-versus-paged drift; a chunked
    relevance store cuts store active forward MACs 3.81x (10.82% total
    model MAC cut) with 4.0x passive pool expansion; EMA core-topic
    prototype alignment with expanded mid-context windows (64, 192)
    improves sealed bpb by -0.0044 (-0.0059 raw) and narrows blind-vs-
    oracle cross-entropy to 0.00173 nats; exact algebraic RDNA 4 kernel
    optimizations cut FP32 step time 1.97x (591.8 to 300.8 ms at
    bit-matched loss 3.4848, 1.89x over 256 unprofiled steps, VRAM 5.13
    to 4.27 GiB) while BF16 bank AMP and naive passive topic heads,
    banks, and embeddings were rejected; and a self-calibrating dynamic
    growth controller (SNR < 1.0 and relative deceleration triggers,
    active-per-token thaw exposure, SVD effective-rank vertical routing,
    and uncapped horizontal sizing) pairs with verified end-to-end
    dense-versus-streamed placement parity across Loop-v2, MetricBank,
    Bilinear GLU, shared spine, and routed batched GPU Cholesky.

14. Distributed modular serving and settlement over frozen additive
    seeds and attachable lobes can operate under a zero-lattice,
    zero-elliptic-curve cryptographic agility profile resilient to
    classical curve breaks (including auxiliary-input/SqDH attacks on
    curve structured reference strings) and P = BQP: SHA3-384 integrity
    and constitutional weight-binding digests, hash-only XMSS/SLH-DSA
    authentication, Classic McEliece plus HKDF-SHA384 PSK ratcheting
    for transport, information-theoretic prime-field multi-party
    computation over Z_{2^127 - 1} for private linear readout
    inference, two-step SHA3-384 commit-reveal settlement withdrawals
    behind hash-authenticated smart wallets (zero bare EOAs),
    continuous off-chain-versus-on-chain solvency circuit breaking, and
    explicit exclusion of elliptic-curve and curve-SRS proofs (KZG,
    Groth16) in favor of hash-only STARKs.

## Anchoring

This notice is anchored by the git commit that contains it,
posted publicly as of that commit's timestamp. External anchors
reference this repository and commit.
