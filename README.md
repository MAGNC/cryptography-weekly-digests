# Cryptography Weekly Digests

The newest issue is displayed in full below. [Open the archived copy for December 21, 2026](digests/2026/2026-12-21.md).

---

## Weekly Cryptography Research Digest

**Coverage:** first public postings from December 15–21, 2026. Cross-posts were deduplicated; ordinary revisions and papers first posted before the window were excluded.

### Executive summary

This week combines two notable foundational results with several unusually concrete systems and security analyses. New work constructs broadcast encryption from plain Learning with Errors without a trusted setup, while a separate paper closes the adaptive quantum-security round bounds for the Luby–Rackoff construction. On the applied side, researchers quantify which parts of proof generation can be made non-amortizable, lower estimated strong-unforgeability margins for ML-DSA-65 and ML-DSA-87 under a new split-sieve model, and report subsecond private retrieval over a 16-terabyte database using ordinary CPUs. Formal protocol analysis and model-extraction work round out the week; all results below are fresh author claims requiring independent validation.

### Most relevant papers

1. [Broadcast Encryption from Plain Learning with Errors](https://eprint.iacr.org/2026/3383)  
   **Brent Waters, David J. Wu · December 15 · Post-quantum cryptography**

   The authors construct broadcast encryption from the ordinary LWE assumption, without relying on structured lattice assumptions. The scheme supports flexible, distributed, setup-free use and achieves ciphertext size proportional to the square root of the recipient set, up to security-parameter factors, with adaptive security.

   **Why it matters:** Broadcast encryption from plain LWE has been a central missing primitive in lattice cryptography, and removing trusted setup broadens the construction's conceptual reach.  
   **Caveat:** The result is primarily asymptotic; square-root ciphertext growth and the fresh security proof still need concrete parameterization and implementation study.

2. [4-round (resp. 5-round) Luby–Rackoff Construction Is—Indeed—a qPRP (resp. qSPRP)](https://arxiv.org/abs/2612.31358)  
   **Ritam Bhaumik · December 18 · Quantum cryptographic foundations**

   The paper proves that four Feistel rounds give an adaptively secure quantum pseudorandom permutation and five rounds give a quantum strong pseudorandom permutation. These match the classical optimal round counts while allowing quantum superposition queries.

   **Why it matters:** Luby–Rackoff is foundational to block-cipher theory, and completing its adaptive quantum analysis closes a long-standing gap between classical and quantum security.  
   **Caveat:** The proof is new, and the optimal quantitative dependence on the adversary's query count remains open.

3. [Non-Amortizable Arguments](https://eprint.iacr.org/2026/3402)  
   **Dan Boneh, Joseph Bonneau, Jessica Chen, Zachary DeStefano, William Wang, Lucas Xia · December 15 · Zero knowledge / proof systems**

   The authors formalize tagged non-interactive arguments whose prover work cannot be substantially shared across different tags, and give a random-oracle compiler with negligible overhead. Their case study estimates that 19–40% of zkEVM proving work—principally hashing—can be made provably non-amortizable, while also showing that some proof systems retain large opportunities for shared work.

   **Why it matters:** Proof markets and decentralized prover networks need a precise way to distinguish genuinely repeated computation from work that can be silently reused.  
   **Caveat:** The guarantee is expressed through random-oracle queries and protects only selected computation; it does not prove that an entire prover workload was independently performed.

4. [Beyond the Randomized-Basis: Split-Sieve Attacks on ML-DSA](https://eprint.iacr.org/2026/3399)  
   **Prashanth Ramakrishna · December 15 · Post-quantum cryptanalysis**

   The paper develops multi-vector split-sieve attacks tailored to the structured “Z-shape” lattices arising in ML-DSA, rather than replacing them with a randomized-basis abstraction. Under the stated cost model, it estimates strong-unforgeability security near 165.3 bits for ML-DSA-65 and 235.2 bits for ML-DSA-87, respectively 6.5 and 12.6 bits below the cited prior estimates.

   **Why it matters:** Security estimates for standardized signatures should reflect the actual lattice geometry and the best known memory–time tradeoffs.  
   **Caveat:** These are analytical Core-SVP estimates, not demonstrated forgeries; conclusions depend on the sieve, memory, and cost assumptions.

5. [Complete Characterization of Fairness in Secure Two-Party Computation](https://eprint.iacr.org/2026/3370)  
   **Bar Alon · December 15 · MPC / cryptographic foundations**

   Assuming oblivious transfer, the paper characterizes which fixed finite two-party functionalities admit full security with fairness: precisely those that are not semi-balanced. The characterization covers asymmetric and randomized functionalities with arbitrary finite outputs and is extended to a related three-party setting with a solitary output.

   **Why it matters:** Fair output delivery is one of the sharpest limitations of two-party computation, and a complete boundary replaces a collection of partial positive and negative results.  
   **Caveat:** The theorem concerns fixed finite functionalities under an OT assumption; it does not by itself yield practical protocols for large or stateful computations.

6. [BevoDB: Subsecond PIR on Multi-Terabyte DBs Without GPUs or Client Hints](https://arxiv.org/abs/2612.27817)  
   **Nitin Mathai, Talia Q. Chen, David J. Wu, Vijay Chidambaram · December 17 · Private information retrieval**

   BevoDB reports a 952-millisecond end-to-end lookup over a 16-terabyte database distributed across 32 CPU servers, with 914 KB of communication and no client-specific hints or non-collusion assumption. A 256-GB security-log workload completes two private lookups in under 120 milliseconds in the authors' evaluation.

   **Why it matters:** It moves single-server PIR toward database sizes and latency budgets relevant to production services without requiring GPUs or client preprocessing.  
   **Caveat:** The headline result uses a provisioned 32-server deployment and selected record, network, and hardware configurations; independent reproduction and cost analysis are needed.

7. [Formal Semantics for Tamarin's Language in Lean and Translation to Dynamic Epistemic Logic](https://eprint.iacr.org/2026/3385)  
   **Cas Cremers, Kevin Milner, Théophile Wallez · December 15 · Protocol verification**

   The authors give a Lean 4 semantics for a substantial fragment of Tamarin's input language and translate models into Bob DyLean for certificate generation. They report automatic handling of 9,865 selected lemma instances, including models of SPDM 1.2 and a 205-rule Bluetooth protocol.

   **Why it matters:** Connecting an established symbolic verifier to independently checkable proof certificates can reduce trust in the toolchain and make large protocol analyses easier to audit.  
   **Caveat:** Coverage is limited to supported language and equational-theory fragments; replaying certificates does not validate unsupported Tamarin features or the fidelity of every model.

8. [Full Parameter Extraction on Multilayer Transformers with Discrete Token-ID Inputs](https://arxiv.org/abs/2612.30743)  
   **Zirui Chen, Jiaqi Zheng, Shi Tang, Xiaoyang Dong · December 18 · Model extraction / applied cryptanalysis**

   With a known Llama-2-style architecture, discrete token-ID queries, and full last-position logits, the authors reconstruct all parameters of small multilayer transformer decoders. Across nine random width-64, float64 models of depth two, three, and six, they report near-exact recovery and unchanged top-1 predictions; the six-block case uses roughly (2^{20.47}) queries.

   **Why it matters:** It extends exact parameter-extraction attacks beyond shallow or continuous-input settings to the token interface used by language models.  
   **Caveat:** The experiments use small random full-precision models, a known architecture, full logits, and a very large query budget; applicability to quantized, stochastic, or API-restricted production models is unknown.

### Other notable work by topic

- **Proofs and encrypted computation:** [Auditorus](https://eprint.iacr.org/2026/3392) reports verifiable functional bootstrapping at about 0.25 seconds per bootstrap in a 128-operation chain, with a 137-KiB proof and 34-millisecond verification. [Sub-One-Bit Distributed Garbling against Dishonest Majority](https://eprint.iacr.org/2026/3367) gives constant-round distributed garbling with sub-one-bit-per-gate communication under its stated assumptions.
- **Post-quantum implementation assurance:** [Which Required Checks Can ACVP Detect?](https://eprint.iacr.org/2026/3388) uses mutation analysis to examine how effectively standardized validation tests detect missing ML-KEM and ML-DSA checks. [Rich Preprocessing for MPC-in-the-Head](https://eprint.iacr.org/2026/3387) studies a broader preprocessing model for this post-quantum signature design technique.
- **Privacy and zero knowledge:** [Fuzzy Private Set Intersection](https://eprint.iacr.org/2026/3382) develops privacy-preserving matching when records are similar rather than exactly equal. [zkAFig](https://eprint.iacr.org/2026/3381) applies zero knowledge to authenticity claims for configurable AI-generated figures.
- **Applied extraction:** [Cryptanalytic Extraction of Gated Recurrent LSTM Networks](https://eprint.iacr.org/2026/3361) extends model-recovery analysis to recurrent architectures.
- **Window exclusions:** [ALCHEMY](https://eprint.iacr.org/2026/3365) and [Practical Collision Attacks on RIPEMD160](https://eprint.iacr.org/2026/3360) were first posted on December 14, so they were excluded rather than counted as December 15–21 publications.

### Watch next

- Concrete parameters and implementations for the plain-LWE broadcast-encryption construction.
- Independent proof review of the adaptive quantum Luby–Rackoff bounds and the fairness characterization.
- Estimator updates or parameter discussion prompted by the ML-DSA split-sieve analysis.
- Reproduction of BevoDB's latency and cost on different networks, record sizes, and server counts.
- Expansion of Lean-certified Tamarin semantics to more equational theories and production protocol models.
- Whether transformer extraction remains effective against quantization, logit truncation, stochastic decoding, and rate limits.

---

## Previous digests

- [December 14, 2026](digests/2026/2026-12-14.md)
- [December 7, 2026](digests/2026/2026-12-07.md)
- [November 30, 2026](digests/2026/2026-11-30.md)
- [November 23, 2026](digests/2026/2026-11-23.md)
- [November 16, 2026](digests/2026/2026-11-16.md)
- [November 9, 2026](digests/2026/2026-11-09.md)
- [November 2, 2026](digests/2026/2026-11-02.md)
- [October 26, 2026](digests/2026/2026-10-26.md)
- [October 19, 2026](digests/2026/2026-10-19.md)
- [October 12, 2026](digests/2026/2026-10-12.md)
- [October 5, 2026](digests/2026/2026-10-05.md)
- [September 28, 2026](digests/2026/2026-09-28.md)
- [September 21, 2026](digests/2026/2026-09-21.md)
- [September 14, 2026](digests/2026/2026-09-14.md)
- [September 7, 2026](digests/2026/2026-09-07.md)
- [August 24, 2026](digests/2026/2026-08-24.md)
- [August 17, 2026](digests/2026/2026-08-17.md)
- [August 10, 2026](digests/2026/2026-08-10.md)
- [August 3, 2026](digests/2026/2026-08-03.md)
- [July 27, 2026](digests/2026/2026-07-27.md)

---

This repository contains published research summaries only. The private workflow that prepares them is not included.
