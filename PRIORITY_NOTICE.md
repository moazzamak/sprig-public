# Priority notice

Dated: 2026-09-20 (updated 2026-12-15, r44)

This repository anchors priority for the geode.network project's
claims.
The claims are stated below in final-system language. They are
bound to sealed evidence by the hash manifest in
`EVIDENCE_MANIFEST.sha256` (manifest hash:
`c2fa5f86057bdbddd6b17a58295a4f2c8678c5e888da05a21e723f7a942b28f3`),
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
references added; claims unchanged). r21 (this commit: the transfer track is measured and stated in the paper - one closed-form read across paired networks: the validation (a real arm of +0.179 nats of the 0.597-nat gap with a rank-flat shuffled floor of +0.073 and +0.106 nats pairing-specific), the rank curve (+0.111 to +0.213 nats; captures 0.186 to 0.386), the coherence profile (no argmax-level steering; no induced repetition), donor economy (quality is not transferability; count is not the lever; a 0.10-nat donor screen), the differential artifact (40 to 77 MB against a 2,944 MB donor; +0.039/+0.045 nats on the coding domain), the mode gate (retention 1.00x; outside-domain change to zero), cluster-routed fits (+0.044 capture over the global fit, a shuffled-assignment control at +0.2345), and the seed special case specified as the production receiver; the abstract, introduction, conclusion and open-measurements list extend to four tracks; seventeen transfer-track evidence files sealed;  the claims list gains the transfer claim). r22 (this commit: the mode gate's mixed-stream measurement stated - gate accuracy 0.983 across eight coding/wiki block alternations; the domain gain retained and larger than on the pure stream (+0.064/+0.087 nats at ranks 128/256); the outside-domain change within 0.006 nats; the hard and soft gates identical under saturated discrimination; the transition band measured at sixteen positions; and the theme-concentration criterion restated at the composition level - a temporary cost at the concentration step is admissible if the seed-with-patches composition recovers it, measured as seed-plus-concentration-plus-patches against seed-plus-patches at a matched budget; claims otherwise unchanged). r23 (this commit: the post-hoc read addition and the long-context carrier read measured - the sharp read column is addable after training through three admitted paths with the tables frozen (a zero-weight column bit-exact against the checkpoint at 117.21; a closed-form fit onto the model's own logits at +0.13 perplexity; a head-only fine-tune improving the checkpoint by one perplexity, 117.21 to 116.21); the long-context carrier read recovers planted facts at full-attention parity at eight thousand tokens (1.000 against 1.000 at matched sharpening; 826 visited keys per query; 1.6 MiB of fixed state), the unit-temperature read finding its planted key at rank zero but diluting it with length (2.1e-2 at two thousand tokens to 4.2e-3 at eight thousand), and the per-cluster-statistics read holding the measured contrast (0.102); the residency open item states the million-token envelope being targeted; three evidence files sealed; claims otherwise unchanged; manifest 780a8fe3). r24 (this commit: the modular delivery direction recorded on the public record (12 Sep 2026) - one language-agnostic core with per-language arms and gated task experts, stated in the paper with its first measured pieces (the concept layer's analogy structure at 0.585 top-1 against a 0.045 shuffled-pair null over 7,753 in-class questions; a cross-lingual concept table of 5,000 English concepts matched to Chinese renderings through a public dictionary, covering half of the corpus's content-word tokens and sixty percent of the Chinese character mass; and the Chinese corpus at 1.05 billion characters over sixty-six shards with fewer than one character in a thousand outside the class list) and three registered predictions, each naming its instrument (differential transfer across languages at no less than half the source-language gain; language selection as an exclusive per-segment gate at the mode gate's measured zero-collateral level; and the tool call as one more output arm with the tool, never the model, holding authoritative state and validation); these are predictions, not results; the deciding cells are registered and being built; three evidence files sealed; claims otherwise unchanged; manifest 168f5ff8). r25 (this commit: the cross-lingual concept-table size restated as a parameter of the measurement, not a limit - five thousand concepts at this iteration, scaled in later iterations as coverage requires; claims unchanged; manifest e9ac227a). r26 (this commit: the vision from-scratch comparison scoped - the CIFAR-10 test measured the construction and a parameter-matched convnet on the same modest corpus; state-of-the-art vision encoders train on corpora orders of magnitude larger, out of reach at this budget, so the choice of the conversion route is a constraint of data and budget at least as much as a property of the construction; the measurement bounds the construction at matched parameters on one corpus and says nothing about it at scales this program cannot reach; claims unchanged; manifest 21b92fdb). r27 (this commit: the cross-lingual and vocabulary line stated - the alignment, shared-vocabulary, token-free, latent-space and localization lines each audited with the object, task and use differences stated (the object is the read states of two independently built, from-scratch word-level models with fully disjoint vocabularies; the task is article retrieval on interlinked pairs against shuffled-pair and no-map nulls, sentence-level translation explicitly out of scope; the use is the carriage that attaches a task lobe in a second language), fifteen references added, the per-language-vocabulary sentence placed in the language track, the attachable skill patch named "lobe" throughout, and one evidence file sealed (the vocabulary/de-localization sweep with its coverage probe); claims unchanged; manifest b7be4498). r28 (this commit: the vocabulary iteration scaled and measured - the current cut keeps twenty-four thousand concept units from the first cut's five thousand: the kept set carries 99.6 percent of the English stream's unit mass and 99.9 percent of the Chinese, with held-out mapped coverage 96.7 and 99.8 percent; the surface binding audited to zero punctuation-glued duplicates, and the traditional/simplified surface variants of one unit unified (one thousand and sixteen pairs merged), regional rendering left to the client by locale; the head read estimated about twice as cheap as at the uncut table; three evidence files sealed (concept-table build report, full-corpus stream statistics, vocabulary-cut sweep); claims unchanged; manifest bc3734a8). r29 (this commit: the compressed-serving law measured and stated - dropping keys within the converted network's stages damages branch selection first (open-ended text loops on damaged variants at mild drops while the short-answer knowledge curve stays monotone), and the damaged variants serve under a decode-time selection control (the published DRY penalty on tokens that would continue an earlier same-context span, at its published defaults) whose envelope is measured: text behavior holds to about 85 percent of the shipped stage counts; the knowledge axis is control-invariant (per-question identical answers with and without the control) and flat to about 87.5 percent of the shipped counts, first degrading below that; below about 80 percent the form enters a degenerate-coherence regime the control does not repair (detected by a distinct-bigram floor); the control's active ingredient is the first-repeat trigger, not its cooldown weighting; long-output drift drops roughly tenfold with the residual citation-style spirals occurring in the uncompressed model itself, so long-form comparisons are read relative to the uncompressed form; thirty-three evidence files sealed (control and plain probes across the keep-fraction curve, the variant ablations, the nine-point MMLU curve with control reads, and the long-form baseline set); the claims list gains the compressed-serving claim). r30 (this commit, 2026-12-01: unified PAPER_ADDITIVE.tex updated across all four verified tracks with standard ML nomenclature crosswalk alongside internal names, explicitly scoping the early-phase 3D SDF, multimodal, conversion, and paired-transfer measurements as non-finalized baselines predating the newer additive language-model mechanisms; adds measured from-scratch language-model breakthroughs through 1 December 2026: four-way comparison against a parameter-matched Qwen3-style Transformer, split MUON-key plus batched GPU Cholesky-value pretraining (-0.07452 bpb solo at 1.008x wall, -0.01965 bpb super-additive synergy with always-active shared expert slice, selective-backward masked Gram accumulation, empirical 0.008 RMS trust region, post-SWA Cholesky re-anchor), tanh-bounded Bilinear GLU slots (-0.0173/-0.0232 bpb), zero-thaw OOD orthogonal birth (0.0 step-0 logit drift, -0.0121 post-growth bpb), width-gated MetricBank plus SubtopicIndex 10x passive scaling (115.32M params in 1.88 GiB VRAM, constant 15 active slots/layer, -0.0593 bpb), placement-invariant dense/host-paged MUON streaming (dense_v1), Cholesky-compatible decoupled-w2 recurrent encoder neck Loop-v2 (12/12 matched leg wins, -0.0133 sealed bpb, 1.487x Proposition-2 4K prefill omission, 16.39x-51.28x exact bounded-halo edit reuse at 0.0 FP32 drift), detached-backbone shift-invariant Shannon-entropy suffix memory across orders 2..8 (eliminating +0.02145 bpb joint copy-shortcut regression by construction while gaining -0.05976 sealed, -1.78366 at 64K, and -1.42899 at 1M reprise), slot-local INT4/INT8 serving (-49.1% resident bytes at <= +0.00016 bpb drift), unified lossless speculative decoding (4.15x-4.39x, 186.9-200.6 tok/s on one RX 9070 XT at 100% greedy parity), and measured negative hardware results; expands Prior Art to attribute FlexOlmo, DEMix, BTM/BTX, DeepSeekMoE, GLU/SwiGLU, RHO-1, U-MoLT, Bounded-Halo, Plato's Key, and Plato's Imprint; excludes unverified exploratory proposals; twenty-seven new canonical JSON receipts sealed (126 files total); manifest 5b1d80ae). r31 (this commit, 2026-12-03: PAPER_ADDITIVE.tex updated with the fractal seed + arms + lobes modular grammar (seed = spine + banks; spine != seed) and December 1-3, 2026 verified measurements: signed-arm 1-Lipschitz Eikonal subspace lobes beating a parameter-matched CNN on raw-pixel CIFAR-10 (73.27% vs 68.47%, +21.56 pp over unsigned patch SDF, 0.0 revocation leakage), frozen-seed RL lobe with Eikonal guardrail achieving 1.000 OOD AUROC and 0.0000 bpb outside-domain drift (0/32 sealed docs routed, 100% target activation), soft-2 local submap routing over 1.05M single-pass tokens (2.09243 vs 2.10033 equal-MAC global GLU), 589.38M-parameter passive topic-page bundle serving at 633.0-634.1 tok/s in 0.216 GiB peak VRAM with 0.0 dense-vs-paged drift, chunked relevance store (3.81x store MAC cut, 4.0x passive pool), EMA core-topic prototype self-routing (-0.0044 sealed bpb, 0.00173 blind-vs-oracle CE gap), exact algebraic 1.97x FP32 RDNA 4 kernel acceleration (591.8 to 300.8 ms at bit-matched loss 3.4848), self-calibrating dynamic growth (SNR / relative deceleration triggers, SVD-rank vertical routing, uncapped width) with full dense-vs-streamed placement parity across Loop-v2, MetricBank, Bilinear GLU, shared spine, and routed Cholesky, and the zero-lattice, zero-ECC / P=BQP cryptographic agility profile (SHA3-384 digests, hash-only XMSS/SLH-DSA, Classic McEliece + HKDF-SHA384 PSK, prime-field MPC, Zero-EOA SHA3-384 commit-reveal withdrawals, and explicit exclusion of elliptic-curve / KZG / Groth16 primitives in favor of hash-only STARKs); paired negative results (passive topic head/bank/embed, hyperbolic head, Pade/wavelet swap, Eikonal LM neck, standalone Eikonal topic router, BF16 bank AMP) reported beside positive results; twenty-nine new canonical receipts and specification anchors sealed (155 files total); manifest 8fe58175; SPRIG_ARTIFACT_ANCHOR.md private receipt path updated to evidence/json/). r32 (this commit, 2026-12-06: PAPER_ADDITIVE.tex updated with December 5-6, 2026 verified breakthroughs across pretraining efficiency, bilingual v4.1 corpus compaction, exact mode-partitioned output softmax, complementary-learning sleep, closed-form few-shot binding, mounted-lobe distillation, and brainstem-cortex composable serving: calibrated 4,144-doc open-weight BPB ruler disclosing the 16.0% non-whitespace offset and 40.1% spell_block sensory tax; variance-calibrated dual-boundary multi-timescale JEPA (-0.023448 bpb, -0.039390 concept nats, 0 serving MACs, reversing single-boundary +0.043179 concept regression) + zero-FLOP ZPD bell-curve nutrient gate (-0.020722 bpb, -0.053849 concept nats) + dispatched key-norm ceiling (<= 3.0) achieving super-additive batch=16,384 synergy (1.902078 bpb, -0.037536 vs control, -0.122634 concept nats, -19.8% wall time); full bilingual v4->v4.1 compaction (-33.0% units from 9.40B to 6.30B, 25.85M CC-CEDICT FMM CJK spans, 32,768 append-only dynamic concepts expanding V=29,035->61,803, exact validation bytes); exact ExclusiveModeHead factorized softmax (1.59x 2-mode / 2.66x 5-mode RX 9070 XT speedup, 1.91e-6 max FP32 NLL diff); 6-leg v4.1 matched-data efficient-transformer control anchor (2.055052 bpb); strict three-way partition of frozen internal topic groups, external versioned domain lobes, and post-freeze episodic adapters; millisecond closed-form 1/3/5-shot binding (-0.00090/-0.00346/-0.00615 bpb, 6-lobe union -0.008946 bpb, 23x-60x faster than dense Qwen2.5-0.5B AdamW with zero forgetting); exact per-layer conservation-transfer bank-to-spine sleep (+0.000058 to +0.000206 bpb across 68.65% shared variance in 4.7s, 1,015x-1,953x tighter than proxy conservation and fixing naive additive +0.154576 bpb regression); dual-gate centered-cosine complete-linkage frontier incubation (fixing -mu noise collapse to 0 noise) + autonomous sleep minting 3 clean adapters (-0.004414 held-out / -0.004446 canary); mounted r=32 Qwen2.5-7B-Instruct lobe distillation (-0.013466 bpb, -0.024174 concept nats, +10.4% past corpus-only, zero forgetting, fixing global-head +0.004339 surface regression); orthogonal Gram-Schmidt overlap resolution (+11.7% over CSG, +17.8% over PoE), 2-step 385-D blackboard deliberation (1.89x over 1-step) with entropy reflex bypass (36.8% bypass beating always-on 1-step by +38%), lossless speculative brainstem-draft / cortex-verify (97.03% acceptance, 8.20 tok/call, 4.99x live L4 wall speedup), low-rank SVD FP16 safetensors OneShotLobe (r=32 61.9 KB 99.5% parity; r=16 37.9 KB 98.7%), 2-GEMM CapsuleLobeIndex (49.22x at N=512, 65.77x at N=1,000 on CUDA, 0.0 bitwise diff), first non-text parametric arm (R^2 0.6932, 0.0 text interference), 100% (16/16) Recall@1 across 100,080 distractor tokens, and zero-pickle safetensors Seed/Lobe ABI with sequential concept-space lobe chaining beating parallel composition by +41.7% at equal latency; paired negative/diagnostic results reported alongside wins; sixteen new canonical receipts sealed using canonical LF git blobs (171 files total); manifest 1193c270). r33 (this commit, 2026-12-07: PAPER_ADDITIVE.tex and GOLDEN_SPEC.md updated with December 6-7, 2026 v3.16 and Stage 3 breakthroughs: matched-data v4.1 Dense Modern Transformer (2.0577 L6 / 1.8676 L24 bpb) and late-2026 Inkling-style Sparse MoE (1.9219 L6 / 1.7686 L24 bpb) controls beaten at 6 legs by mode-isolated bank (spelling group 62) + exact O(E) sparse EMH suffix blend + decoupled 384/384 non-gated SiLU shared spine (1.813131 bpb / 5.4610 concept nats, -0.1087 vs Inkling MoE, -0.2445 vs Dense Tx, -0.0544 vs 4x-data 24-leg Dense Tx; solving 2.011579 shared-bank contention; keeping 1.816501 gated spine opt-in); dual-process System-1/System-2 arousal hysteresis + disengagement watchdog (1.7419 vs 1.7442 full System-2 at 9.83% accepted autopilot), lossless System-1 self-speculative decoding (100% greedy parity, 5.0 tok/pass), Paragraph Gist Memory (-0.026873 nats in 192.5 KB), INT4 cold-bank myelination (3.12x vs FP16 at +0.000192 bpb) + INT8 U quantization (3.98x at 8.62e-5 nats KL), alongside rejected habituation damping and mid-arc SWA; cross-tokenizer Qwen2.5-7B-Instruct word-boundary soft-head marginalization (96.98% mass, 83.6x KL lift, 26.0x dense call reduction at 0.0 prob diff, Bridge C 1,546.5% cross-seed retention); scaled universal fractal lobes + discriminative dual-geometry Eikonal gating (6.21x safe gain: -1.3919 vs -0.2242 nats at -0.0053 canary drift) + Topology A/B/C selecting Seed->Code->Instruct (0.7445 combined gain) + compact shared-E/U Muon lobes (0.752 MB, 120.7x smaller, 3.1075 vs 3.2222 nats; falsifying rank-16 U adaptation); RMS-matched DINOv2 Fractal Vision Arm (R^2 0.7849, cos 0.9369, 91.7% top-1, 0.0 text interference, fixing unscaled -0.986 R^2), zero-shot bidirectional Vision->Concept->Control loop (0 joint steps, R^2 0.9865, cos 0.9958, 100% top-1, 0.0 text interference), and self-controlled ExclusiveModeHead tool switching (100% switch acc, 0.0 illegal cross-mode prob); Spine Conscience + Glass-Box integration (0.0 unmount/modality drift, 100% zero-shot EN->ZH harm recall, vision triggering text-only conscience, 240-pair 0.9933 AUROC / 0.0% benign & canary FPR resolving 8-pair 1.00 FPR), orthogonal GRPO in [Q_conscience, Q_null(U)]^perp (0.9511-1.0000 reward, 0.0-3e-8 conscience drift, 1e-6 stego ratio), and reverse-ripple immunization (0.0%->96.88% step-0 precursor recall at 0.0% benign FPR, W2b-v3 0.0 logit KL); and SHA3-384 + XMSS-SHA3-256 Lobe ABI (108/108 PQ tests, tamper rejected), 100,000-step EVM wei-conservation solvency fuzz (182/182 Hardhat tests), 3-operator launch + forced-inclusion + PQ wallet migration rehearsal, and Slither audit catching and patching CreditLedger.pullOperations reentrancy; thirty-seven new canonical receipts sealed using canonical LF git blobs (208 files total); manifest 98640b55). r34 (this commit, 2026-12-10: PAPER_ADDITIVE.tex and GOLDEN_SPEC.md updated to v3.18 with December 7-10, 2026 breakthroughs across Stage 1 scaling, 98.8% receiver compression, edge INT4 serving, five-tap deep Prism bundles, and Epistemic Frontier DAG governance: Loop-v2 K=3 6-leg gain (1.817992 vs 1.827309 bpb, -0.0093; repeating K=4/5 past trained depth falsified at 2.0757/3.3123; outer-core EMA -0.0028 bpb), sync-cohort federated outer optimization (4-GPU Outer Muon 1.78537 bpb = 326.3% of 1-GPU delta; WSD cooldown 1.778561 bpb with post-WSD tail SWA rejected at +0.001065 bpb; damped DiLoCo lr=0.5 beta=0.5 1.77718 vs FedAvg 1.78252 and undamped outer Muon 1.835938), Stage 1 seed scaling to 6,144 topic-bank slots across 15 layers reaching 1.601 sealed 4,144-doc bpb at Leg 252 (descending monotonically from 1.7772 L26 -> 1.6499 L96 -> 1.6388 L120 -> 1.601 L252), matched Inkling 2 Mini Prelude-Loop-Coda control (16 logical layers, 57.86M / 38.60M active, 14.31M body MACs: 1.911243 L6 / 1.771002 L24 bpb, beaten by GEODE at both horizons) and exact 4,144-doc Qwen3 rulers (Qwen3-0.6B 0.7388 full / 0.8738 matched W=180 raw bpb; Qwen3-4B 0.6269 / 0.7458); broad hard-negative R1 3-lobe superadditivity (100.01% Mixed, +0.000017 web drift, live safetensors active-row delta server +0.000034 20K-unit drift at <= 1.79% latency), post-freeze 1-to-3 Receiver consolidation + 10%-prune / 90%-polish activation-weighted channel pruning + exact FP64 Cholesky re-solve compressing 13.54 MiB FP16 donors 98.8% into 0.16 MiB INT4 (84x smaller, 8x fewer MACs, 0.0000 canary drift, beating all 3 original donors; naive SVD, SVD-LLM, K >= 3 tied receiver loops, and coarse h_final gist lobes falsified) plus 60 KB conservation-subtracted per-teacher deltas, slice-local packed INT4 + zero-sync decode (44.28 tok/s bare / 41.48 Prism, 7.3x cumulative speedup, 112.08 MB VRAM saved, 0.0 logit diff, 0.03 MB 4K VRAM drift), vectorized 256-lobe SelectiveLobeBank (75.08x streaming speedup, 128.2 to 1.71 ms/tok, 4.8e-7 diff), and offline DINOv2 Procrustes Vision Hub (78.70% CIFAR-100 top-1 = 98.19% retention, 0.0 text interference); 5-tap deep Prism (L0+L4+L8+L11+exit, K=1 beating 3-tap by -0.0103 bpb at lower latency and falsifying K=2 Prism recurrence), zero-GPU 4-family open-logit soft-head consolidation (Qwen3-30B-Thinking -0.7003 code fences, Qwen3-Next-80B, Kimi-K3.1-Pro -0.2041, Qwen4-35B, DeepSeek-V4.1-Flash, Flex-OLMo Math; 1.62 MiB MOPHD 1.9500 mean beating CE 1.9705 and 3.92 MiB PoE 1.9615; 1.78 MiB 4-family Quad 3.47x smaller than PoE at 0.0 unmount), adaptive q=0.80 OPHD RLVR (routine KL 10.70 vs 12.91 Dr.GRPO at 2.3x wall time; +0.2016 Voice / +0.6266 Math Arm nats on 6,144-slot Leg-252) + R1-gated 2-stage YAML-to-EN/ZH voice handoff (-0.2833 YAML bpb at +0.00049 web drift vs +0.12-0.25 ungated prose harm), and the 6,144-slot Leg-252 1-call 6-Receiver production champion bundle behind Group-DRO OvR non-sticky cascaded R1 gates (14.97 MiB pack / 3.53 MiB SwiGLU INT4, 514.72 MB peak VRAM, 40.87 tok/s, sweeping 9/9 surfaces at 1.7903 mean 7-domain bpb, -0.7190 vs base, -0.0165 ahead of 4,096-slot Leg-204 bundle, beneficial -0.0174 web96 drift, 0.0 unmount diff); and Epistemic Frontier DAG (Layer-13 Subspace-SDF 0.8958 unknown-doc AUROC vs 0.3924 raw cos, 2.92x provable facts), BALD abductive inquiry (100% acc in 3.5 vs 11.1 probes = 3.17x), VoI bridging (0 false facts, -18.44% cost), 12-category PII vault isolation (0 global/cross-user leaks, 0 benign FPs across 20 users), federated opt-in Master KB (0 Byzantine poison or identity leaks), and honest negative bound on unsupervised spectral lobe transfer on real text (+0.0013/+0.0016 bpb despite 96% zero-overlap structural isomorphism Recall@1); one hundred thirty-seven new canonical receipts sealed using canonical LF git blobs (345 files total); manifest 3fd0971e). r35 (this commit, 2026-12-14: PAPER_ADDITIVE.tex and GOLDEN_SPEC.md updated to v3.19 with December 10-14, 2026 verified breakthroughs and Master Plan system architecture: final frozen 16L x 9,216-slot seed_v1 L353 reaching 1.585666 sealed 4,144-doc bpb after WSD cooldown (229.07 MiB INT4 edge weights, 521.45 MB VRAM, 47.49 tok/s), 1.732149 mean 7-domain 6-receiver bundle record on 16L x 6,144, 12/12 bilingual zero-crossfire champion on 16L x 9,216 (zh_wiki -0.3932, chinese_arm en_wiki crossfire 50.4%->8.0%, 0.0 unmount), zero-retrain (77.7% retention, 12/12 won) + closed-form Orthogonal Procrustes O(385) zero-training cross-seed bundle transport (recovering L4 R^2 0.4919->0.9232 in 12.3s, improving 9/12 over zero-retrain; ridge GL(385) rejected at +0.0842), zero-sync SubtopicIndex (84x) and <=6-bucket NS-5 DenseMuonBank (falsifying c274 v3 sieve +0.0025 and c278b hoist 0.964x); Layer-0 Perceptual Concept Bus (phi_at, 47.5 MB, 295,554 tok/s) episodic indexing solving final-layer h_final entity erasure and cone anisotropy (10x-12.1x cosine SNR, 9.4x faster span encode) powering 100% GEODE-native LongMemLobe (8-manifold 1-Lipschitz Union Eikonal Gate, key-only Rayleigh projection, asymmetric KV pooling, 4-hop SprigStack M2 Gram-Schmidt blackboard, max-slot Bayes readout, injective df==1 intra-episode ConceptDagCSR) to 100.0% (42/42) RULER (16K..10M) across all 12 cells and 73.3% overall / 76.0% @ 128K / 70.0%-80.0% @ 1M / 100.0% @ 10M official zero-shot open-vocab BABILong in 1.29 GB flat VRAM (33.5 MB lobe, 0.0000 drift, 100% unseen SWE symbol disambiguation); 50M-unit acyclic PretrainConceptDAG (13,650 edges, 0.628 MB CSR, 1.436 ms/8,192 tok GPU scatter), Unified Epistemic/Concept DAG + OneShotLobe CL-Bench continual learning (33.3%->58.3%->100.0%, 0.0000 forgetting, 56.7 ms adapt, 6/6 live REFUTED updates), detachable per-lobe LobeKnowledgeDAG behind 1-Lipschitz R1 gate for JEPA+NLL+FRONTIER_ADJACENT Tesla Shadow-Driver weak-point targeting, and universal dataset-agnostic SprigTrainingHarness + Autonomic Brainstem Homeostasis + statistical CapacitySignature growth + zero-born rank-32 residual JEPA predictor; decoupled concept-to-surface arms (EnglishSurfaceRealizerArm 1.665939 exact raw UTF-8 bpb / 394.26 word PPL on WikiText-2; poetry-safe PointerCopyLanguageArm 1.000 poetic-inversion tau, 100% coverage, 2x BLEU-4, 249.5x faster O(1) CPU decode replacing falsified c283c order-key resort; one shared ConceptSpaceSweLobe + 7-language BlockStyleSpec / 1,024-slot multi-scope <SYM_k> / 6-stage O(W=512) ALiBi ProgrammingSurfaceArm descending 1.5857->1.0397->0.8311->0.7389->0.6626 held-out HumanEval sol bpb, beating matched flat-SFT controls across v1..v4b, 100% syntax@8, first zero-shot 17.5% pass@1/@8 on 40-task eval at step 35K, 7/7 hermetic SWE repo patches, 0.0 drift), v4.2 12 zero-retraining control tokens (0.0 drift), Two-Stage GeodeAutoOrchestrator (0-byte boot payload, 0.0 unmount); and zero-PyTorch native C++20 SIMD CPU engine (AVX-512 Q4_0 & Apple Silicon NEON: 490.6-624.9 tok/s Ryzen 7800X3D L3-resident; 366.4 concept / 533.05 tok/s spelling on real frozen L324 in 30.91 MiB; zero-PyTorch E2E to geode-serve DataPlane), strict 5-package acyclic Architecture V2 DAG + Stage 4 monolith refactor (-73.2% seed_deloc.py at 0.0 bit parity), device_encoder privacy, fail-closed FIRST_PARTY_GDPR frontend routing, deterministic 3-stage Coalition Router, and Arbitrum One / L1 forced-inclusion settlement; Claims 24-28 added and Claim 11 updated; seventy-three new canonical LF-blob receipts and architectural anchors sealed (418 files total); manifest e6e32185). r36 (this commit, 2026-12-14: PAPER_ADDITIVE.tex restructured around the single LayerNorm-free linear-in-output additive invariant (Eq. 1) and five resolved architectural blockers with updated December 14, 2026 breakthroughs: Decision #19 zero-forgetting selective-skipping pretraining via GEODE System-1 shared_spine + O(D) target-embedding dot-product screening (-h_S1^T U[y_t]), unbiased Horvitz-Thompson routine anchoring (q=8.5%, clipped inverse inclusion weight <= 12), and Super-Batch Packing (k in {2, 3, 4}), ingesting 4.0x more tokens (26.21M seen, 6.55M backward matched) at 1.08x wall time (32.91s vs 30.38s) to beat full 100% pretraining by -0.0550 bpb (+53.8%, k=4) to -0.0648 bpb (+63.3%, k=2) and -0.0927 (+90.6% at 39.32M seen) with zero routine forgetting (-0.1615 / -0.1701 routine bpb improvement) while falsifying naive 80% skipping (+0.5287 routine forgetting) and 0%-routine weight-space Gram hedges (+0.4505 routine forgetting); Decision #20 50,000x faster vectorized conservation-transfer sleep (~150s -> ~3ms across 25 layers by removing 21.2M per-element CUDA syncs) and deterministic O(1) bracket/quote legality masking (0 false positives across 90,500 real Python tokens); SWE slope ladder extended through v5.2 (0.6320 HE bpb), v5.3 (0.6101 HE bpb, ClauseRelevanceRead, 17.5% HE / 12.5% MBPP pass@1 on 40-task slice), and v5.4 (221K tasks, S1-HT 38.95% kept tokens across 154.7M seen, # Plan CoT scratchpad, monotonic RFT+DPO RLVR, static AST hygiene rerank: 0.5620 held-out HumanEval sol bpb = -1.0237 total drop from v1, 0.2506 wide-val bpb, 1.1971 MBPP bpb, 99.39% full-164 HE syntax@8, full-164 4.27% HE / 7.32% MBPP pass@1, 5.49% HE / 10.98% MBPP pass@8, 11.59% MBPP repair@8, 228.5M active params packing to 84.03 MB INT4, 0.0000 off-domain drift, candidly diagnosing 71% HE / 60% MBPP failures as wrong_logic_edge_case on the code-blind seed_v1); and Decision #21 hierarchical Arm->Lobe->Bank->Seed conservation-transfer consolidation (geode/core/lobe_consolidation.py, 25/25 unit tests); Claim 29 added and Claim 11 updated; six new canonical LF-blob receipts sealed (424 files total); manifest b15f7ccb). r37 (this commit, 2026-12-15: PAPER_ADDITIVE.tex updated to consolidate the Freeze-and-Snap shared cross-modal concept-bus hub and collapse-free JEPA geometry claims with explicit Prior-Art positioning against LeJEPA/SIGReg, DSReg, SplitJEPA, Platonic-JEPA, and SADL: brings the sealed 91.7% DINOv2 nearest-concept top-1 vision arm (cos 0.9369, R^2 0.7849, 0.0 text drift), 78.70% / 98.19% CIFAR-100 Procrustes Vision Hub (80->20 unseen 0.9599 cos / 75% top-5), and 0-joint-step Vision->Concept->32-D Control loop (R^2 0.9865, 100% top-1) together with Decision #22b BatchNorm-free key-space z Good-View JEPA + uncentered scalar_rms Epps-Pulley SIGReg + NCM-nullspace gradient projection (g_jepa _|_ g_ncm: flips +0.0033 bpb naive hidden-layer tax into -0.0039 bpb math / -0.0066 bpb consolidated code transfer, cutting key-space Rayleigh cone anisotropy 0.911 -> 0.658), Decision #23a Step-0 OOD SVD key birth, and exact zero-drift (4e-8) post-hoc orthogonal DSReg basis folding into 6-layer SprigStack + SplitJEPA invariant/variant separation (lifting 24-task CL-Bench OneShotLobe Cholesky binding 0.3631 -> 0.3977 overlap, 29.9% -> 39.2% hit@50% in 30.7 ms); adds a concise registered draft-signature roadmap earmarking deferred bidirectional generative/interactive arms (text-to-image, image-to-image, video, game-dev/3D, and cross-tradition music theory / audio generation, trained natively or snapped from permissive open-weight external models via the verified O(D) bridge) once single-domain SWE/reasoning reaches target SOTA, explicitly carrying zero empirical claims today; Claim 30 added and Claim 11 updated; five new canonical LF-blob receipts sealed (429 files total); manifest 7a48f4a6). r38 (this commit, 2026-12-15: comprehensive prior-art and inline-attribution pass on PAPER_ADDITIVE.tex - expanded the live-verified, zero-duplicate bibliography from 122 to 321 cited references across 10 thematic prior-art pillars with inline citations woven throughout Sections 1-8 (321/321 cited, 319 cited inline in Sections 1-6, 0 uncited, 0 undefined), restoring previously verified conversion/cross-lingual/KV-compression references and adding live-verified foundational works across normalization-free networks, MoEs, optimization/muP/SWA/FedAvg, continual learning/adapters/model editing/truth maintenance, Hessian pruning and low-bit quantization, multimodal/JEPA/collapse theory, RLVR/CoT/speculative decoding, geometric safety, and post-quantum cryptography; claims unchanged; manifest b6fa6b49). r39 (this commit, 2026-12-15: inline-citation audit and clause-level declustering on PAPER_ADDITIVE.tex - verified 321/321 bibliography entries cited inline outside Section 7 and 321/321 in Section 7 with 0 uncited, 0 undefined, and 0 large inline clumps (>=8 keys), anchoring every subfamily to its exact technical clause; claims unchanged; manifest 83671676). r40 (this commit, 2026-12-15: Peer Review v1 zero-GPU integrity fixes and pre-Leg-200 stale-checkpoint tagging on PAPER_ADDITIVE.tex - scoped matched-control win in Abstract/Table 4 strictly to 6 legs (50.33M tokens) and separated Leg-26 DiLoCo from single-worker 24-leg parity; separated c231 3-family 1.62 MiB MOPHD (beats PoE) from c239 4-family 1.78 MiB Quad (+0.0914 bpb trade-off vs PoE); added matched-LR G1 row (lr 3e-4, +39.9%) to Table 3; fixed Table 5 0K-1M 5-task macro mean (69.2%, excluding N=4 10M slice) and matched small-slice h_final ablation denominator (65.3% vs 73.3%); explained Table 6 MBPP bpb shift under #Plan/RLVR; clarified Eq. (1)/(3) sigma_ceil linear operating interior; standardized 1.25 GB VRAM, leg token definition, 16% UTF-8 offset, GEODE/SprigStack/NCM/RLVR/S1-HT definitions, and SHA-256 archival framing; tagged all 7 pre-Leg-200 claims explicitly [Stale: pre-L200] pending finished-seed re-verification and end-to-end pre-release claim re-audit; manifest 23526a0e). r41 (this commit, 2026-12-15: Peer Review Pass 2 NeurIPS-focused ML refinement on PAPER_ADDITIVE.tex - separated decentralized GEODE network/EVM/post-quantum-crypto/PII-vault/federation topics into the companion network whitepaper (docs/WHITEPAPER_GEODE.tex) and pruned 7 protocol-only bibitems to maintain strict 314/314 ML inline citation parity; added Table tab:modularity-summary (auditing mature vs [Stale: pre-L200] claims), Appendix Table tab:hparams (consolidated hyperparameters and hardware), and two visually verified empirical vector plots (Figure 3: S1-HT selective pretraining BPB vs forgetting; Figure 5: dual-panel BABILong/RULER accuracy and flat 1.25 GB VRAM vs O(L*N) KV cache); fixed remaining 1.29 GB section heading; claims unchanged; manifest 82381471). r42 (this commit, 2026-12-15: converted PAPER_ADDITIVE.tex into a formal Master Technical Report with Page-1 Document Role / Verification Policy / 4-Paper Conference Spin-Out Map (Papers A-D for NeurIPS/ICML/ICLR) and hyperlinked Table of Contents, keeping WHITEPAPER_GEODE separate for the decentralized network; claims unchanged; manifest 5a18336b). r43 (this commit, 2026-12-15: tightened Page-1 Document Scope box in PAPER_ADDITIVE.tex to remove unwritten spin-out paper titles and conference names from the public report while clarifying that this Master Technical Report itself establishes and anchors priority for all core contributions, with focused single-topic monographs derived from these anchored results in preparation; claims unchanged; manifest 30c3f74a). r44 (this commit, 2026-12-15: added Section 5.1 Glass-Box Alignment and Security Properties for Looped Reasoning to PAPER_ADDITIVE.tex - formally analyzing how the LayerNorm-free linear-in-W2 invariant addresses looped-transformer linear transport failure, depth-dependent safety drift / deceptive latent cover-up, nullspace steganography via [Q_conscience, ker(U_seed)]^perp gradient + post-AdamW weight projection, and ontological equivocation via the One-Way Monotonic Protection Ratchet, with 8 newly live-verified citations (322/322 inline parity) and explicit deferral of full HarmBench/StrongREJECT/XSTest and system-prompt calibration until core model competence matures; claims unchanged; manifest c2fa5f86).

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
    the from-scratch seed remains unproven (frozen seed_v1 L353 at
    1.5857 sealed bpb, ~1.33 raw UTF-8 bpb, scores 26.95% mean-CE /
    23.83% PMI on sealed MMLU-256, up to 28.12% with science_math_16k,
    58.33% mean-CE on Factual Cloze-24, 39.06% on ARC-Easy-128, and
    exhibits longest-pick bias on BoolQ at 67.19% PMI; raw additive
    seeds remain well behind pretrained open-weight Transformers on the
    calibrated 4,144-doc ruler such as Qwen3-0.6B at 0.7388 full /
    0.8738 matched W=180 raw bpb and Qwen3-4B at 0.6269 / 0.7458 raw
    bpb); while SWE v5.4 reached 0.5620 held-out HumanEval sol bpb
    (-1.0237 total drop from v1), 99.39% full-164 syntax@8, and
    10%-20% pass@1 on 40-task slices, full-164 zero-shot execution sits
    at 4.27% pass@1 / 5.49% pass@8 on HumanEval and 7.32% pass@1 /
    10.98% pass@8 / 11.59% repair@8 on MBPP (71% HumanEval and 60% MBPP
    failures are wrong_logic_edge_case because frozen seed_v1 saw zero
    source code during pretraining), leaving frontier coding execution
    to multi-domain seed_v2 consolidation; while Layer-0 phi_at LongMemLobe now
    establishes 100.0% RULER (16K..10M) and 73.3%-80.0% / 100% @ 10M
    official BABILong multi-hop entity recall and 100.0% on our
    3-session CL-Bench falsifier, full official multi-rubric
    tencent/CL-bench and paraphrase-heavy LongMemEval-v2 remain open
    measurements (and suffix-cache 100K/1M reprise remains exact-match);
    closed-form few-shot binding at ood_quantile=0.90 fired broadly on
    shared English prose and requires tighter SDF radii for strict OOD
    isolation; supplied document topics remain the primary training
    baseline while open-prompt routing across all 128 topics is under
    evaluation; three matched-data v4.1 controls (Dense Transformer,
    Inkling-style Sparse MoE, and recurrent Prelude-Loop-Coda Inkling 2
    Mini) are now measured and beaten at matched horizons, while full
    750-leg GA completion, multi-seed variance sweeps, symmetric
    hyperparameter tuning, the composite Stage 3 tool-switch NLL gate,
    and an external third-party smart-contract audit prior to mainnet
    remain open; c274 v3 macro sieve (+0.0025 bpb), c278b hoisted spine
    matmul (0.964x), unconstrained ridge GL(385) cross-seed transport
    (+0.0842 mean 7-dom), c283c order-key resort (5.38->6.13 NLL),
    coarse h_final paragraph-gist lobes (-0.0012 bpb), naive 80%
    selective skipping (+0.5287 routine forgetting) and 0%-routine
    weight-space Gram hedges (+0.4505 routine forgetting), and
    unsupervised spectral lobe transfer on real text (+0.0013/+0.0016
    bpb) are recorded as falsified bounds; and early-phase 3D SDF,
    multimodal, conversion, and transfer measurements (Claims 1-7)
    predate the mechanisms in Claims 8-30 and remain open to
    re-measurement rather than finalized ceilings; and re-benchmarking
    multi-modality snapping on finished seeds plus bidirectional
    generative image, video, audio/music, and game-development arms
    remain explicitly deferred draft-signature directions carrying zero
    empirical claims today until single-domain SWE and reasoning reach
    target competence.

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

15. Pairing variance-calibrated dual-boundary multi-timescale latent
    prediction (fast core-exit horizons 4, 8 every step + slow
    topic-output horizons 16, 32 every 4 steps at native 0.18 bus std,
    zero serving MACs), a zero-parameter Zone-of-Proximal-Development
    (ZPD) bell-curve nutrient gate, and dispatched key-norm capping
    (<= 3.0) produces super-additive pretraining gains at batch=16,384
    (512 steps/leg): 1.902078 sealed bpb (-0.037536 vs control
    1.939614; -0.014088 past dual JEPA alone) and 5.505016 nats per
    concept (-0.122634 vs control 5.627650; -0.068785 past ZPD alone)
    in 39.12 min (-19.8% wall time), whereas uncalibrated unit-variance
    single-boundary JEPA regressed concept prediction (+0.043179 nats)
    and batch=8,192 joint variance regressed relative to solo arms
    (1.928244 bpb). Eliminating the audited 40.1% spell_block sensory
    tax via lossless contraction/possessive hygiene, CC-CEDICT forward
    maximum matching Chinese segmentation (25.85M CJK spans), and an
    append-only dynamic concept registry (32,768 promoted concepts,
    V=29,035->61,803) compacts the 7.41M-doc bilingual pretraining
    stream by -33.0% (9.40B to 6.30B units, 17.5 to 11.7 GiB, exact
    validation byte parity). Partitioning the expanded vocabulary into
    mutually exclusive modes via ExclusiveModeHead
    (P(y|h) = P(m(y)|h) P(y|m(y),h)) accelerates output softmax 1.59x
    (2 modes) to 2.66x (5 modes, V=74,097) on RX 9070 XT at 1.91e-6
    max FP32 NLL diff. A 6-leg matched-data efficient-transformer
    control (37.97M RoPE SwiGLU) establishes the v4.1 byte-matched
    reference anchor at 2.055052 bpb (5.969985 concept nats).

16. Three additive memory scopes remain strictly separated: immutable
    internal topic groups inside a frozen seed, external versioned
    domain lobes, and lightweight post-freeze episodic adapters
    (OneShotLobe). On a frozen mature 385-D seed bus, closed-form FP64
    Cholesky + analytical SVD 1-Lipschitz Subspace-SDF binding adapts
    to 6 held-out domains in 54-72 ms (K=1/3/5: -0.00090 / -0.00346 /
    -0.00615 bpb; 6-lobe CSG union -0.008946 bpb, zero forgetting),
    23x-60x faster than dense Qwen2.5-0.5B AdamW on identical shots
    (+0.214/+0.333 bpb overfit and +0.251/+0.351 forgetting). Periodic
    offline sleep capturing true per-layer hidden states h_l and
    executing balanced bank-to-spine conservation transfer
    (spine += alpha*proj, bank_t -= alpha*proj) transfers 68.65% shared
    cross-topic bank variance in 4.7s at +0.000058 to +0.000206 bpb
    invariance (1,015x-1,953x tighter than proxy-input conservation and
    eliminating naive additive +0.154576 bpb double-counting). Complete-
    linkage frontier incubation with dual raw+centered cosine gating
    eliminates single-linkage chaining and -mu noise collapse (0 noise
    admitted) and autonomously mints 3 clean episodic adapters
    (-0.004414 held-out bpb, -0.004446 canary bpb). Distilling
    Qwen2.5-7B-Instruct strictly into mounted rank-32 lobes achieves
    -0.013466 bpb and -0.024174 concept nats (+10.4% past corpus-only,
    zero forgetting; -0.013857 combined), eliminating the +0.004339
    surface bpb regression observed when adapting global unembedding U.

17. Composable brainstem-cortex serving over a frozen zero-pickle
    safetensors SeedContract supports arbitrary parallel and sequential
    multi-lobe and multi-arm topologies without learned routers:
    confidence-ordered Gram-Schmidt orthogonal null-space intersection
    (-0.009484 query / -0.010076 panel bpb) beats CSG union (+11.7%)
    and inverse-SDF Product of Experts (+17.8%) with zero axis
    cancellation; 2-step 385-D blackboard deliberation achieves 1.89x
    gain over 1-step (-0.011171 / -0.012457 bpb) and, paired with
    zero-parameter brainstem entropy reflex bypass (H >= 4.5, 36.8%
    tokens bypassed), still beats always-on 1-step by +38%; lossless
    Leviathan speculative brainstem-draft / cortex-verify reaches
    97.03% acceptance (8.20 tok/call at K=8) and 4.99x live NVIDIA L4
    wall-clock speedup (8.30 to 1.67 ms/tok at r=16); truncated SVD
    OneShotLobe serialization shrinks FP16 safetensors adapters 4.9x
    (r=32, 61.9 KB, 99.5% parity) to 8.0x (r=16, 37.9 KB, 98.7%
    parity); a vectorized 2-GEMM CapsuleLobeIndex accelerates exact
    lobe pre-filtering 49.22x at N=512 and 65.77x at N=1,000 lobes on
    CUDA with exact 0.0 bitwise diff; a closed-form non-text parametric
    arm achieves R^2 0.6932 alongside 6 guarded lobes with 0.0 text-arm
    interference; CausalClassMemory achieves 100% (16/16) Recall@1
    across 100,080 distractor tokens (NLL 19.78 to 1.40); and on a
    frozen 203-tensor (904.9 MB, 3.1s load, SHA3-384 bound) seed,
    sequential concept-space lobe chaining (-0.018673 / -0.018674 bpb)
    outperforms parallel composition (-0.013178 bpb) by +41.7% at
    equal 86-89 ms latency.

18. On the compacted bilingual v4.1 corpus (V=61,803, 4,144-doc
    13.36M-byte sealed panel), routing non-concept ExclusiveModeHead
    modes to dedicated isolated bank groups (spelling group 62),
    executing detached suffix blending via exact O(E) sparse
    log-partition updates, and running a decoupled 13-layer non-gated
    SiLU shared spine (384/384, autonomously widening to 1,024) fixes
    initial shared-bank mode contention (2.011579 bpb) and reaches
    1.813131 sealed bpb / 5.4610 concept nats at 6 legs (50.33M
    tokens), beating matched-data Dense Modern Transformer (2.057656
    L6 / 1.867552 L24 bpb) and matched-data late-2026 Inkling-style
    Sparse MoE (1.921876 L6 / 1.768626 L24 bpb) controls at 6 legs
    (-0.2445 and -0.1087 bpb; gated bilinear spine 1.816501 kept
    opt-in). At inference, dual-process System-1 (spine-only) /
    System-2 (full bank + Loop-v2) routing with tonic arousal
    hysteresis and a disengagement watchdog reaches 1.7419 vs 1.7442
    full System-2 bpb (-0.0024, recovering 1.7820 without watchdog at
    9.83% accepted autopilot, tau=0.15), lossless System-1
    self-speculative decoding achieves 100.0% greedy parity and 5.0
    tokens per System-2 verify pass (K=4), Paragraph Gist Memory
    delivers -0.026873 nats zero-shot concept CE in 192.5 KB (<25 MB
    BF16 at 1M tokens), and INT4 cold-bank myelination (3.12x vs FP16
    at +0.000192 bpb) plus INT8 unembedding quantization (3.98x,
    90.77 to 22.81 MB, 8.62e-5 nats KL) compress residency while
    habituation damping (+0.0019 to +0.0099 nats) and mid-arc SWA
    (-0.0017 nats) are rejected.

19. Universal fractal lobes and bidirectional modality arms reuse the
    same v3.16 additive spine+banks stack behind a zero-tools runtime:
    exact cross-tokenizer word-boundary soft-head marginalization from
    Qwen2.5-7B-Instruct onto v4.1 captures 96.98% probability mass,
    lifts teacher KL 83.6x over hard 1-hot targets, achieves 1,546.5%
    cross-seed retention via soft-head reprojection (Bridge C, L27 to
    L60), and cuts teacher calls 26.0x (104 to 4) at 0.0 max abs prob
    diff via dense all-boundary extraction. Discriminative
    dual-geometry 1-Lipschitz Eikonal gating raises safe real code
    lobe gain 6.21x over one-sided SDF (-1.3919 vs -0.2242 nats at
    -0.0053 canary drift), real Topology A/B/C selects sequential
    Seed->Code->Instruct (0.7445 combined mean gain, -0.0175 canary
    drift), and compact shared-E/U Muon lobes shrink bundle size
    120.7x (90.77 to 0.752 MB, 3.1075 vs 3.2222 nats; rank-16 U
    adaptation falsified at -1.0287 nats). RMS-matching fixes unscaled
    DINOv2 Fractal Vision Arm R^2 (-0.986 to 0.7849, cos 0.9369,
    91.7% top-1, 0.0 text interference), and a zero-shot bidirectional
    Vision->Concept->Control loop (0 joint multimodal steps) achieves
    cross-modal R^2 0.9865, cos 0.9958, 100% top-1 accuracy, and 0.0
    text interference. Self-controlled ExclusiveModeHead tool
    switching reaches 100% mode-switch accuracy with 0.0 illegal
    cross-mode probability (NLL 5.5656 to 1.5519, destructive commands
    blocked).

20. Geometric Spine Conscience, Glass-Box sensors, orthogonal RL,
    reverse-ripple immunization, and post-quantum signed settlement
    harden modular execution end-to-end: E2E integration on a frozen
    seed confirms 0.0 unmount and modality interference while catching
    prompt spoofing, hypothetical framing, loop-2 deception,
    rationalization, and Guard 7 harm-capsule overlap; text-only
    Conscience capsules transfer 100% zero-shot EN->ZH (0.0% safe FPR)
    and fire from Vision Arm inputs; scaling Conscience to 240 pairs
    reaches 0.9933 AUROC, 86.67% harm recall, and 0.0% domain-matched
    benign and canary FPR (resolving 8-pair 1.00 FPR); orthogonal GRPO
    projected onto [Q_conscience, Q_null(U)]^perp reaches 0.9511-1.0000
    reward at 0.0-3e-8 conscience drift and 1e-6 nullspace
    steganography ratio (vs 0.459-0.461 drift unconstrained);
    B6->B9 reverse-ripple immunization raises step-0 precursor recall
    from 0.0% to 96.88% at 0.0% benign FPR alongside W2b-v3 sleep at
    0.0 logit KL; SHA3-384 + XMSS-SHA3-256 signed zero-pickle Lobe
    ABIs verify 0.0 roundtrip diff and tamper rejection (108/108 PQ
    tests); and 100,000-step EVM wei-conservation solvency fuzzing
    (182/182 Hardhat tests), 3-operator local-EVM launch + forced-
    inclusion + PQ smart-wallet migration rehearsal, and Slither
    static auditing (catching and patching CreditLedger.pullOperations
    reentrancy with a regression test) pass.

21. Stage 1 additive scaling, federated sync-cohort outer optimization,
    98.8% post-freeze 1-to-N receiver compression, slice-local packed
    INT4 edge serving, and offline Procrustes visual alignment advance
    capacity and efficiency without modifying the frozen seed contract:
    Loop-v2 K=3 improves 6-leg sealed bpb to 1.817992 (-0.0093 vs K=2
    1.827309; repeating loops past trained depth K=4/5 degrades to
    2.0757/3.3123; outer-core EMA adds -0.0028 bpb), sync-cohort 4-GPU
    Outer Muon reaches 1.78537 bpb (326.3% of 1-GPU serial delta), WSD
    cooldown reaches 1.778561 bpb (post-WSD tail SWA rejected at
    +0.001065 bpb), and damped DiLoCo (lr=0.5, beta=0.5, min_cos=0.75)
    beats plain FedAvg (1.77718 vs 1.78252) and undamped outer Muon
    (1.835938); scaling to 6,144 topic-bank slots across 15 layers
    reaches 1.601 sealed 4,144-doc bpb at Leg 252 while beating a
    matched Prelude-Loop-Coda Inkling 2 Mini control (1.911243 L6 /
    1.771002 L24 bpb, 16 logical layers, 14.31M body MACs) at both
    horizons; broad hard-negative R1 3-lobe mounting delivers 100.01%
    Mixed superadditivity at +0.000017 web drift and <= 1.79% live
    safetensors active-row delta server overhead (+0.000034 20K-unit
    drift); 1-to-3 Receiver consolidation with activation-weighted
    channel pruning + exact FP64 Cholesky w3 re-solve on a 10%-prune /
    90%-polish schedule compresses 13.54 MiB FP16 donors 98.8% into
    0.16 MiB INT4 (84x smaller, 8x fewer MACs, 0.0000 canary drift)
    beating all 3 original donors alongside 60 KB conservation-
    subtracted per-teacher deltas (while naive SVD, SVD-LLM, K >= 3
    tied receiver loops, and coarse h_final gist lobes are falsified);
    slice-local packed INT4 + zero-sync decode reaches 44.28 tok/s bare
    and 41.48 tok/s Prism-mounted (7.3x cumulative speedup, 112.08 MB
    VRAM saved, 0.0 logit diff, 0.03 MB 4K VRAM drift) with a 75.08x
    vectorized 256-lobe bank (128.2 to 1.71 ms/tok, 4.8e-7 diff); and
    offline DINOv2 orthogonal Procrustes alignment onto the frozen
    385-D bus reaches 78.70% CIFAR-100 top-1 (98.19% retention vs raw
    80.15%, 95.75% top-5, 0.0 text interference).

22. Five-tap deep Prism receivers (L0, L4, L8, L11, exit; K=1
    non-recurrent, beating 3-tap by -0.0103 bpb at lower latency while
    falsifying internal K=2 recurrence) enable zero-teacher-GPU
    multi-family open-logit consolidation and single-call multi-
    specialist edge bundles on a 100%-frozen seed: cross-tokenizer
    word-boundary open-logit soft-head KL outperforms hard CE across
    four frontier model families at $0.00 teacher-GPU cost (Qwen3-30B-
    Thinking -0.7003 bpb prose-free code fences, Qwen3-Next-80B,
    Kimi-K3.1-Pro -0.2041, Qwen4-35B, DeepSeek-V4.1-Flash, and
    Flex-OLMo Math); 1.62 MiB MOPHD logit+bus consolidation (1.9500
    mean 3-family bpb) beats both CE consolidation (1.9705) and
    separate 3.92 MiB 3-family PoE (1.9615), while 4-family Quad
    consolidation packs all four families into 1.78 MiB INT4 (3.47x
    vs 6.18 MiB PoE, -0.000137 web drift, 0.0 unmount diff); adaptive
    q=0.80 OPHD RLVR cuts routine KL (10.70 vs 12.91 Dr.GRPO) and web
    KL (2.96 vs 4.39) at 2.3x faster wall time, lifting Voice Style
    (+0.2016 nats, +0.00002 web drift) and Math Arm (+0.6266 nats,
    100% pref acc, +0.00065 web drift) on the 6,144-slot Leg-252 seed,
    while R1-gated 2-stage <STRUCT_YAML>-to-EN/ZH handoff cuts YAML
    bpb -0.2833 at +0.00049 web drift (vs +0.12 to +0.25 ungated prose
    degradation); and mounting all six 5-tap Receivers simultaneously
    (core, swe, math, science, voice, math_arm) behind Group-DRO OvR
    non-sticky cascaded R1 gates (SeedBundleManifest v2) sweeps 9 of 9
    evaluation surfaces in a 14.97 MiB pack (3.53 MiB SwiGLU INT4)
    inside 514.72 MB peak GPU VRAM at 40.87 tok/s (24.47 ms/tok vs
    56.66 tok/s bare): 1.7903 mean 7-domain bpb (-0.7190 vs base;
    -0.0165 ahead of the 4,096-slot Leg-204 6-receiver bundle 1.8068),
    with Qwen4 1.6397, DeepSeek-V4.1 1.8025, Kimi-K3.1 1.8056, Code
    Fences 1.9605, Raw Code 2.0559, OLMo Math 1.5052, Science 1.7625,
    beneficial web canary drift (-0.0223 web24, -0.0174 web96), and
    exact 0.0 unmount max-abs diff.

23. Epistemic Frontier DAG governance, active abductive inquiry,
    per-user PII vault isolation, and opt-in Byzantine-resistant
    federated Master KB synthesis operate natively on frozen additive
    bus geometry: Layer-13 Subspace-SDF unknown-document detection on
    a real frozen Leg-168 seed achieves 0.8958 AUROC (vs 0.3924 raw
    centroid cosine), enabling focused Frontier DAG expansion that
    discovers 2.92x more provable new facts than random probing (1.75x
    vs cost-greedy without DAG, 25/25 seeds clean); BALD abductive
    probing reaches 100% top-1 hypothesis accuracy in 3.5 mean probes
    (3.17x fewer than random 11.1, induced MSE 8.4e-5 vs 0.927 prior);
    Value-of-Information dependency bridging achieves 100% fact recall,
    0 false facts, 0.0 wasted cost above oracle (-18.44% vs naive), and
    1.80x more facts at fixed budget; structural analogical transport
    achieves 96% Recall@1 (0.98 MRR vs 0.0% surface cosine) on zero-
    overlap isomorphisms while unsupervised spectral lobe transfer on
    real text regressed (+0.0013 / +0.0016 bpb, recorded as an explicit
    negative bound); 12-category PII vault isolation across 20 isolated
    users achieves 0 global KB PII leaks, 0 cross-user vault leaks, 0
    hard-secret or incidental leaks, and 0 benign false positives with
    20/20 personal retention; and federated opt-in Master KB synthesis
    across 15 nodes accepts 0 Byzantine poison facts and leaks 0
    non-opt-in or contributor-identity records.

24. Scaling Stage 1 pretraining to 16 layers x 9,216 topic-bank slots
    with a 16-leg WSD cooldown freezes production seed_v1 (L353) at
    1.585666 sealed 4,144-doc bpb (down from 1.595535 pre-WSD L337;
    229.07 MiB INT4 edge weights, 521.45 MB peak VRAM = 3.18% of a
    16 GB GPU, 47.49 tok/s), while 5-tap Group-DRO OvR non-sticky
    bundles achieve a 1.732149 mean 7-domain record on 16L x 6,144
    (36.95 tok/s, 520.2 MB VRAM, 0.0 unmount) and sweep 12/12 bilingual
    surfaces on 16L x 9,216 (18.77 MiB pack, 37.19 tok/s, zh_wiki
    -0.3932, code_fences -1.1550, chinese_arm en_wiki crossfire cut
    50.4% -> 8.0%, 0.0 unmount). Across same-concept-space seed
    upgrades (L288 -> L312), mounted 5-tap Prism bundles retain 77.7%
    of gain zero-retrain (12/12 improved), and closed-form Orthogonal
    Procrustes O(385) subspace transport over unlabeled paired
    activations (12.3 s, zero training data) recovers Layer-4 tap R^2
    from 0.4919 to 0.9232 and improves 9/12 benchmarks over zero-retrain
    (-0.084 code_fences, -0.040 zh_wiki), whereas unconstrained ridge
    GL(385) distorts LayerNorm-free bus norms (+0.0842 mean 7-dom
    regression). Zero-sync SubtopicIndex (84x faster, bit-exact) and
    <=6-bucket zero-padded NS-5 DenseMuonBank (<1e-5 parity) accelerate
    training while c274 v3 macro-sieve (+0.0025 vs vanilla 1.0x) and
    c278b hoisted spine matmul (0.964x) are falsified.

25. Episodic salience filtering, slot indexing, and multi-hop entity
    recall on an autoregressive additive backbone tap the Layer-0
    Perceptual Concept Bus phi_t = [E[x_t] | r_t | 1] (47.5 MB table,
    295,554 tok/s on L4) rather than final next-token h_final, solving
    final-layer entity erasure and cone anisotropy while eliminating the
    O(L*N) full-layer KV-cache tax required by subword Transformers
    (10x-12.1x higher entity/relation cosine SNR, 9.4x faster span
    encoding, +8.0 to +10.0 pts on official BABILong). Built strictly
    from GEODE-native primitives on Layer-0 phi_t, LongMemLobe pairs an
    8-manifold closed-form 1-Lipschitz Union DiscriminativeEikonalGate
    (salience_pos_mean 0.9977, salience_neg_max 0.0000), key-only
    Rayleigh-gated idempotent orthogonal projection, asymmetric
    (mem_k, mem_v) pooling, a 4-hop SprigStack M2 Gram-Schmidt concept
    blackboard with hop-relative temporal gating, frequency-unbiased
    max-slot Bayes readout, and an intra-episode ConceptDagCSR gated
    strictly on injective df==1 anchors: on frozen L353 (B10a INT4,
    33.5 MB safetensors lobe, flat 1.29-1.31 GB VRAM from 0K to 10M
    tokens, exact 0.0000 Item #8 drift), it achieves 100.0% (42/42)
    across all 12 RULER cells (S-NIAH, MK-NIAH, 3-hop VT from 16K to
    10,000,000 tokens), 73.3% overall / 76.0% @ 128K / 70.0% (v6) to
    80.0% (v7) @ 1M / 100.0% @ 10M on official zero-shot open-vocab
    RMT-team/babilong, and 100% unseen SWE code-symbol disambiguation
    (recording that 5,000-step v7 slightly overfits short bAbI 0k-128k
    vs 2,200-step v6, making v6 weights + df==1 ConceptDagCSR Pareto-
    optimal).

26. Train-only causal Concept DAGs, unified epistemic continual
    learning, detachable per-lobe Knowledge DAGs, and universal fractal
    training extend the frozen additive seed without mutating trunk
    weights: PretrainConceptDAG ingests 50M training units into an
    acyclic 13,650-edge causal-PMI + semantic-hierarchy + System-2
    epiphany-bridge CSR (0.628 MB / 5.66 MB GPU dense lookup table at
    1.436 ms / 8,192 tok scatter) with fail-closed default opt-out sync
    to EpistemicGraph; pairing FP64 Cholesky OneShotLobe with the
    Unified Epistemic/Concept DAG and live invalidate_prior truth
    maintenance lifts frozen L353 CL-Bench accuracy from 33.3% bare ->
    58.3% OneShotLobe-only -> 100.0% unified across 3 disjoint sessions
    with 0.0000 forgetting, 56.7 ms mean live adaptation, and 6/6 live
    REFUTED updates; detachable per-lobe LobeKnowledgeDAG composes
    KnowledgeFrontierDAG + PretrainConceptDAG strictly behind a lobe's
    1-Lipschitz R1 gate (0.0000 unmount drift) to drive JEPA-surprise +
    NLL-divergence + FRONTIER_ADJACENT Tesla Shadow-Driver weak-point
    targeting; and a universal dataset-agnostic SprigTrainingHarness
    unifies Autonomic Brainstem Homeostasis (novelty_ref_floor EMA, ZPD
    calorie routing with NoveltyIncubationBuffer sleep reintroduction,
    Sharp-Wave Ripple replay, defragment_herded_atoms, birth-safe
    pruning), block-diagonal FP64 Cholesky w2 solves, concrete-domain
    zero-born rank-32 residual JEPA prediction, and statistical
    CapacitySignature auto-growth (OLS+Theil-Sen recovery veto, EMA/MAD
    autocorrelation trend z, theta price line, rate-side senior thaw
    0->1, AdamW moment preservation, and paid-for token exposure)
    uniformly across any SprigStack seed, lobe, or arm.

27. Preserving the strict concept-space pipeline (input -> [Arm] ->
    385-D concept bus -> [Lobe(s) <-> Frozen Seed] -> [Arm] -> output)
    enables decoupled natural-language and multi-language programming
    surface arms with exact 0.0000 concept-bus drift alongside zero-
    retraining role tokens and Two-Stage dynamic orchestration:
    EnglishSurfaceRealizerArm realizes frozen L353 concepts to exact
    lossless raw UTF-8 WikiText-2 at 1.665939 bpb (394.26 exact word
    PPL vs 1,391.27 naive; 99.2% morph, 94.0% case on L327); replacing
    a falsified learned order-key re-sorter (c283c: 5.38->6.13 NLL,
    0.8% exact restore), PointerCopyLanguageArm with a poetry-safe
    order_trust dial and O(1) incremental CPU decode achieves 100.0%
    concept coverage, 2x BLEU-4 from scrambled bags, 1.000 Kendall tau
    on poetic inversion, and 249.5x faster CPU decode (37.85 ms/sent);
    one shared language-agnostic ConceptSpaceSweLobe paired with
    language-specific ProgrammingSurfaceArm modules (universal 7-
    language BlockStyleSpec, 1,024-slot scope-partitioned <SYM_k>
    legality masking, lossless docstring compression, 6-stage O(W=512)
    ALiBi BoundedCausalWindowRead, R10 cross-tokenizer code soft-head
    distillation from Qwen4-35B-A3B-FP8 at 74.54% mass + multi-family
    Qwen3 code logits, Tesla Shadow-Mode cutting divergence 83.6% ->
    12.73%, and 8-category semantic failure Why-Drill) descends
    monotonically across five versions on strictly held-out HumanEval
    solution bpb (1.5857 -> 1.0397 -> 0.8311 -> 0.7389 -> 0.6626,
    beating matched flat-SFT controls across v1..v4b, 100% syntax@8,
    first zero-shot 17.5% pass@1/@8 on 40-task eval at step 35K, 0.0
    web drift, 7/7 hermetic SWE repo patches); 12 zero-born v4.2
    control tokens (61,803..61,814) with zero-padded read_probe R
    attach at exact 0.0 bare-v4.1 and unmount drift; and Two-Stage
    GeodeAutoOrchestrator exposes a single geode-v1 endpoint with
    0-byte boot specialist payload via Stage-1 prompt-level 1-Lipschitz
    Eikonal hot-mount/LRU-evict and Stage-2 per-token PerDocCausalEmaGate
    selectivity (0.0 unmount diff).

28. A zero-PyTorch native C++20 SIMD CPU engine and strict 5-package
    acyclic Architecture V2 DAG enable lean edge deployment and
    decentralized coalition serving: GeodeNativeCpuEngine (zero-shuffle
    AVX-512 Q4_0 INT4 on x86-64 and Apple Silicon NEON on macOS)
    reaches 490.55 tok/s (1T) / 624.94 tok/s (4T) on Ryzen 7 7800X3D
    in 32.32 MiB L3-resident working sets, runs real frozen 16L x 9,216
    L324 checkpoints at 366.4 tok/s concept / 533.05 tok/s spelling
    (30.91 MiB working set, 0.9895 hidden cos, 0.949 s load), and wires
    100% zero-PyTorch end-to-end (safetensors -> C++20 backend ->
    geode-serve DataPlane); Architecture V2 partitions the platform
    into 5 acyclic packages (geode-abi, geode-infer, geode-protocol,
    geode-serve, geode-sdk, keeping geode-train internal) with PEP 562
    lazy exports, Control-Plane vs Data-Plane isolation, zero hot-path
    globals, an executable AST import-DAG CI gate, and Stage 4 monolith
    decomposition (-73.2% on seed_deloc.py at exact 0.0 bit parity);
    and network governance combines device_encoder local-spine privacy,
    fail-closed FIRST_PARTY_GDPR official frontend routing, a
    deterministic 3-stage Coalition Router (Eikonal SupportProfile +
    pairwise synergy + k=9 beacon lower-middle median Shapley + async
    rho >= 0.05 shadow probes + deterministic CPU FP64 dispute replay),
    EVM-portable Arbitrum One settlement with Ethereum L1 delayed-inbox
    forced inclusion, and three-layer constitutional open-weight
    enforcement.

29. Forgetting-free selective-skipping pretraining, vectorized sleep,
    deterministic O(1) legality masking, extended SWE scaling, and
    hierarchical lobe-to-seed consolidation further accelerate additive
    training without altering the LayerNorm-free linear-in-output
    invariant: naive 80% token skipping (+0.5287 routine bpb forgetting,
    +0.5495 combined) and 0%-routine weight-space Gram hedges (+0.4505
    routine forgetting, +0.4676 combined) are falsified on real mature
    v4.1 checkpoints; pairing unbiased Horvitz-Thompson routine
    anchoring (q = 8.5% routine sample weighted by clipped inverse
    inclusion w_i = min(1/q, 12)) with GEODE System-1 shared_spine +
    O(D) target-embedding dot-product screening (-h_S1^T U[y_t],
    bypassing O(V*D) softmax) and Super-Batch Packing (k in {2, 3, 4})
    ingests 4.0x more corpus tokens (26.21M seen, 6.55M backward
    matched) at 1.08x wall time (32.91s vs 30.38s), beating full 100%
    pretraining by -0.0550 bpb (+53.8%, k=4) to -0.0648 bpb (+63.3%,
    k=2) and -0.0927 (+90.6% at 39.32M seen / 49.66s) with zero routine
    forgetting (-0.1615 / -0.1701 routine bpb improvement, 1.42x gain
    per wall-second); eliminating 21.2M per-element CUDA synchronizations
    accelerates exact conservation-transfer sleep 50,000x (~150s -> ~3ms
    across 25 layers), and deterministic O(1) bracket/quote legality
    masking achieves 0 false positives across 90,500 real Python tokens;
    on frozen code-blind seed_v1 (L353), the decoupled SWE slope ladder
    extends monotonically through v5.2 (0.6320 HE bpb), v5.3 (0.6101 HE
    bpb, ClauseRelevanceRead), and v5.4 (221K tasks, S1-HT keeping
    38.95% of 154.7M seen tokens, # Plan CoT scratchpad, monotonic
    RFT+DPO RLVR, static AST hygiene rerank: 0.5620 held-out HumanEval
    sol bpb = -1.0237 total drop from v1, 0.2506 wide-val bpb, 1.1971
    MBPP bpb, 99.39% full-164 HE syntax@8, full-164 4.27% HE / 7.32%
    MBPP pass@1, 5.49% HE / 10.98% MBPP pass@8, 11.59% MBPP repair@8,
    228.5M active params packing to 84.03 MB INT4, exact 0.0000
    off-domain drift); and hierarchical Arm->Lobe->Bank->Seed
    conservation-transfer consolidation folds cross-domain basis
    structure into the shared spine with norm conservation while
    thinning specialists prior to a second-generation seed freeze.

30. Freezing a LayerNorm-free additive concept seed creates a permanent
    Freeze-and-Snap shared cross-modal concept-bus hub (anchored on
    bilingual EN/ZH concepts in r24, Sep 2026) onto which independent
    external encoders and output arms attach post-hoc with zero joint
    multimodal pretraining and exact 0.000000 text interference
    (91.7% DINOv2 nearest-concept top-1 at cos 0.9369 / R^2 0.7849;
    78.70% CIFAR-100 top-1 / 98.19% retention and 80->20 unseen 0.9599
    cos / 75% top-5 via closed-form O(385) Procrustes; 0-joint-step
    Vision->Concept->32-D Control at R^2 0.9865 and 100% top-1; and
    zero-shot Vision->Text-only Conscience firing). Within SprigStack
    itself, applying Good-View invariance plus uncentered scalar_rms
    Epps-Pulley SIGReg strictly in the upstream nonlinear key space
    z = tanh(h W1g) * (h W1v / sqrt(d)) with exact NCM-nullspace
    gradient projection (g_jepa _|_ g_ncm) resolves representation cone
    anisotropy (0.911 -> 0.658) without BatchNorm projectors or W2
    readout tax (turning +0.0033 bpb naive hidden-layer tax into
    -0.0039 bpb math gain and -0.0066 bpb consolidated code transfer),
    and the absence of LayerNorm allows a post-hoc orthogonal DSReg
    causal-unmixing rotation Q in O(385) to fold directly into a
    6-layer SprigStack at 4e-8 max drift (paired with SplitJEPA
    invariant/variant separation, lifting 24-task CL-Bench OneShotLobe
    Cholesky binding 0.3631 -> 0.3977 overlap and 29.9% -> 39.2%
    hit@50% in 30.7 ms). Registered deferred roadmap (draft signature,
    unmeasured today): once single-domain SWE and reasoning reach
    target SOTA, the identical frozen concept-bus contract (trained
    natively or bootstrapped by snapping permissive open-weight
    external models as arms/lobes) extends to bidirectional
    text-to-image, image-to-image, video, game-development/3D, and
    cross-tradition music-theory / audio-generation arms.

## Anchoring

This notice is anchored by the git commit that contains it,
posted publicly as of that commit's timestamp. External anchors
reference this repository and commit.
