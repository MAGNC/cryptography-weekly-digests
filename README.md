# Cryptography Weekly Digests

The newest issue is displayed in full below for immediate reading. Each issue is also preserved as a dated Markdown file.

[Open the archived copy for November 23, 2026](digests/2026/2026-11-23.md)

---

## Weekly Cryptography Research Digest

**Coverage:** November 17–23, 2026. First public postings in the window are included; cross-posts and routine revisions were deduplicated. Older papers updated during the week were not ranked unless the revision represented a materially new result.

## Executive summary

This week’s strongest results combine improved cryptanalytic methods with unusually concrete implementation evidence. A general representation-tree analysis claims substantially better heuristic exponents for subset sum, small-secret LWE, and decoding, while a GPU implementation completes several TII McEliece challenge key recoveries but explicitly does not threaten Classic McEliece parameters. Constructive work reports much smaller Module-LWE/SIS signatures, sub-5 ms high-density CKKS bootstrapping, and a blind-SNARK compiler that sharply reduces proof size. Separate papers establish the first classical free-start collision attacks on full-round AES-256-DM/MMO, characterize optimal bivariate Coppersmith bounds, and give post-quantum adaptive multiparty NIKE from standard static assumptions plus polynomially secure iO; all remain fresh author claims pending broader review.

## Most relevant papers

### 1. [One Type Fits All: A General Analysis of Representation Trees for Subset Sum, LWE and Decoding](https://eprint.iacr.org/2026/2997)

**Andre Esser · November 23 · Lattice and code cryptanalysis**

The paper turns representation-tree analysis into a single entropy-based optimization framework, then adds jointly optimized nearest-neighbor filters. The author reports heuristic time (2^{0.2620n}) and memory (2^{0.2120n}) for random subset sum, and time (2^{0.2954n}) for recovering Dilithium-distributed LWE secrets, improving the cited exponents (0.2830n) and (0.378n).

**Why it matters:** Representation techniques underlie leading attacks on small-secret LWE, subset sum, and decoding, so a reusable analysis that also lowers exponents could affect several concrete-security estimators.  
**Caveat:** The headline bounds are heuristic asymptotics; concrete costs, optimizer stability, and effects on standardized parameter sets need independent validation.

### 2. [Pretzel: Compact Lattice Signatures from Module-LWE and Module-SIS](https://eprint.iacr.org/2026/2970)

**Alberto Centelles Hidalgo, Justin Thaler, Markos Georghiades · November 21 · Post-quantum signatures**

Pretzel adapts iterative rejection sampling to produce signatures that the authors report are 52–59% smaller than ML-DSA across NIST categories 2, 3, and 5 while signing and verifying faster. Its QROM proof relies on Module-LWE and Module-SIS without the self-target assumption; the category-3 signature is 1,361 bytes.

**Why it matters:** A substantial signature-size reduction with a simpler assumption profile would be valuable for bandwidth-sensitive post-quantum deployments.  
**Caveat:** The design and benchmarks are new; independent cryptanalysis, constant-time implementations, side-channel evaluation, and normalized comparisons are still needed.

### 3. [Packing Stern into L2: GPU-Accelerated Primal-Shortened ISD for High-Codimension Binary Goppa Key Recovery](https://eprint.iacr.org/2026/2993)

**Raullen Chai, Xinxin Fan · November 23 · Code-based cryptanalysis**

The authors move the dominant Stern-sampling stage of a primal-shortened ISD attack into GPU L2 cache and release code, recovered keys, harvested codewords, and an independent verifier. Eight L40S GPUs reportedly solve TII-228 in 18.9 minutes, and the work also recovers previously undocumented TII-237 and TII-235 challenge keys.

**Why it matters:** This is a reproducible, end-to-end demonstration of how memory-layout and GPU engineering can change the practical cost of code-based cryptanalysis.  
**Caveat:** The paper explicitly states that these challenge recoveries do not demonstrate practical key recovery against Classic McEliece parameters.

### 4. [Classical Free-Start Collision Attacks on Full-Round AES-256-DM and AES-256-MMO](https://eprint.iacr.org/2026/2959)

**Liyuan Tang, Yanzhao Shen, Xiaoyang Dong · November 20 · Symmetric cryptanalysis**

By precomputing solutions to byte-equation conflicts in a guess-and-determine rebound attack, the authors obtain the first reported classical free-start collisions for all 14 AES-256 rounds in Davies–Meyer and Matyas–Meyer–Oseas modes. The stated cost is (2^{60}) time and (2^{24}) memory, with the same method improving full-round free-start differential multicollisions.

**Why it matters:** Full-round results expose structural margins that reduced-round analyses cannot show.  
**Caveat:** Free-start collisions let the attacker choose the chaining value and therefore do not constitute ordinary collisions in a deployed hash construction or a break of AES-256 encryption.

### 5. [High Throughput Meets Low Latency: CKKS Functional Bootstrapping on GPUs](https://eprint.iacr.org/2026/2989)

**Carlos Agulló-Domingo et al. · November 22 · Fully homomorphic encryption**

The implementation evaluates discrete CKKS bootstrapping for 64 encrypted Boolean values in 2.30 ms on an RTX 4090 and reports 4.82 ms identity bootstrapping for 16,384 slots on an RTX PRO 6000. For continuous CKKS it reports 3.5–7.4× speedups over a prior GPU implementation on the same accelerator while processing more slots.

**Why it matters:** Closing CKKS’s latency gap while retaining vectorized throughput could broaden practical encrypted analytics and programmable bootstrapping.  
**Caveat:** Results depend on GPU model, ring dimension, packing, precision, remaining levels, and comparison baseline; application-level latency and cost require independent reproduction.

### 6. [BOCCHI: Compact Blind SNARK via Malformation-Tolerant Ciphertext Aggregation](https://eprint.iacr.org/2026/2946)

**Ye Yu, Kexi Huang · November 19 · Zero knowledge and FHE**

BOCCHI commits to encrypted data natively and checks a small number of ciphertext aggregates, adding canonical binding and a noise filter to handle malformed ciphertexts. At (2^{22}) constraints, the implementation reports a 6.57 MB proof in 115.3 seconds—9.3× smaller and 2.54× faster than the cited Phalanx baseline.

**Why it matters:** Blind SNARKs can verify computation over encrypted inputs, but ciphertext openings have made proofs extremely large; aggregation directly targets that bottleneck.  
**Caveat:** A 6.57 MB proof remains substantial, and the soundness machinery and benchmarks need independent review across different FHE parameters and workloads.

### 7. [Coppersmith’s Method for Bivariate Modular Equations: Optimal Small-Root Bounds](https://eprint.iacr.org/2026/2985)

**Zhaopeng Ding, Yanshuo Zhang, Zhaopeng Dai, Ziyang Yan, Ying Chen · November 22 · Cryptanalytic foundations**

The authors characterize the optimal small-root bounds achievable by standard triangular shift constructions for general bivariate modular equations. Their quasi-Newton polygons turn shift selection into an explicit geometric computation, extending an optimality theory previously understood mainly in the univariate setting.

**Why it matters:** Coppersmith-style small-root methods are central to many RSA and hidden-number attacks, and a general optimal-bound calculation clarifies both attack potential and framework limits.  
**Caveat:** The result concerns a particular family of shift constructions; it does not rule out stronger bounds from different lattices, auxiliary polynomials, or nonstandard techniques.

### 8. [Post-Quantum Adaptive Multiparty NIKE](https://eprint.iacr.org/2026/2938)

**Shafik Nassar, Brent Waters · November 18 · Cryptographic foundations**

The paper introduces key-accumulative PRFs and uses them with polynomially secure indistinguishability obfuscation to construct adaptively secure multiparty non-interactive key exchange. The authors claim the first such schemes based on standard static post-quantum polynomial assumptions, including Ring-LWE, while supporting an unbounded user population with group and corruption bounds fixed at setup.

**Why it matters:** Adaptive security for groups larger than three has been a persistent barrier for multiparty NIKE, especially under post-quantum assumptions.  
**Caveat:** The construction still relies on polynomially secure iO and is primarily foundational; practical instantiation and concrete efficiency remain open.

## Other notable work by topic

- **Post-quantum primitives and assessment:** [LARK](https://eprint.iacr.org/2026/3000) reports 42.85–68% smaller keys than LEAP and sub-one-cycle-per-byte AVX-512 performance under decisional NTRU and a new Ring-LAM assumption. [When Confirmation Tags Are Not Enough](https://eprint.iacr.org/2026/2929) recovers every coefficient of a source-available research HCR-KEM from ordinary decapsulation outputs, illustrating why confirmation-only validation can leak even without an explicit failure bit.
- **Privacy and foundations:** [Fake-Hiding Deniable Secret Sharing from One-Way Functions](https://eprint.iacr.org/2026/2966) gives statistical fake hiding from one-way functions in a majority-faker regime and characterizes stronger fake hiding via public-key encryption. [“More Than You Expect!”](https://arxiv.org/abs/2611.27174) extracts semantic labels from encrypted-vector-search access patterns, reaching up to 84.3% mean record-label accuracy with 1% known labels in the authors’ experiments.
- **Applied security and deployment:** [Your Camera Can Hear You](https://arxiv.org/abs/2611.27964) finds high-rate gyroscope data exposed through Android Camera2 metadata on 37 of 50 tested phones and reports cross-device speech recovery without microphone permission. [Post-Quantum Migration in Brownfield 5G Core Networks](https://arxiv.org/abs/2611.27735) demonstrates mediated X25519MLKEM768 deployment and rollback in an Open5GS testbed, with a reported 3.383 ms median registration-latency increase.
- **AI-assisted cryptanalysis:** [Do Alice and Bob Dream of the Oracle?](https://arxiv.org/abs/2611.27729) describes an agent workflow that the authors say produced thirteen reproducible AES and Keccak results. The claims and released artifacts merit paper-by-paper verification rather than treating the methodology itself as evidence of correctness.
- **Older revision excluded from ranking:** [Nonlinear Invariant Attacks on Full CRAFT](https://eprint.iacr.org/2026/2918) was first posted on November 16 and revised on November 22. Its full-round chosen-tweak key-recovery claims are notable, but it falls outside this digest’s first-posting window.

## Watch next

- Concrete-security estimator updates for the new representation-tree exponents against ML-DSA, ML-KEM, and code-based parameters.
- Independent cryptanalysis and constant-time implementations of Pretzel.
- Reproduction of the GPU McEliece, CKKS, and BOCCHI benchmarks under uniform hardware and parameter choices.
- Clarification of what the AES-256 free-start result implies—and does not imply—for specific compression-function deployments.
- Proof-level review of the bivariate Coppersmith optimality characterization and the adaptive multiparty-NIKE reduction.
- Vendor responses to the Android Camera2 metadata channel and evaluations after platform mitigations.

---

## Previous digests

- [November 10–16, 2026](digests/2026/2026-11-16.md)
- [November 3–9, 2026](digests/2026/2026-11-09.md)
- [October 27–November 2, 2026](digests/2026/2026-11-02.md)
- [October 20–26, 2026](digests/2026/2026-10-26.md)
- [October 13–19, 2026](digests/2026/2026-10-19.md)
- [October 6–12, 2026](digests/2026/2026-10-12.md)
- [September 29–October 5, 2026](digests/2026/2026-10-05.md)
- [September 22–28, 2026](digests/2026/2026-09-28.md)
- [September 15–21, 2026](digests/2026/2026-09-21.md)
- [September 8–14, 2026](digests/2026/2026-09-14.md)
- [September 1–7, 2026](digests/2026/2026-09-07.md)
- [August 18–24, 2026](digests/2026/2026-08-24.md)
- [August 11–17, 2026](digests/2026/2026-08-17.md)
- [August 4–10, 2026](digests/2026/2026-08-10.md)
- [July 28–August 3, 2026](digests/2026/2026-08-03.md)
- [July 21–27, 2026](digests/2026/2026-07-27.md)

## About this archive

This repository contains weekly research summaries, links, relevance assessments, and caveats. It does not contain the digest-generation tool or workflow source code. These digests distinguish authors’ claims from independently verified results where possible and are not substitutes for reading the primary papers.
