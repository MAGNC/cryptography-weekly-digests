# Cryptography Weekly Digests

The newest issue is displayed in full below. [Open the archived copy for December 14, 2026](digests/2026/2026-12-14.md).

---

## Weekly Cryptography Research Digest

**Coverage:** first public postings from December 8–14, 2026. Cross-posts were deduplicated; ordinary revisions and papers first posted before the window were excluded.

### Executive summary

This week combines unusually consequential implementation attacks with several strong theoretical results. A Rowhammer study reports full secret-key recovery from Kyber and Dilithium reference implementations after a single targeted bit flip, while an Internet-scale analysis of more than ten billion signatures reports recovering over 410,000 private keys affected by weak or reused nonces. On the theory side, new work resolves a long-standing question about degree-two randomized encodings and gives subpolynomial-communication PIR against (t) colluding servers using the minimum (t+1) servers. Additional results advance homomorphic-encryption linear algebra, UC analysis of FIDO2, and practical cryptanalysis of RIPEMD-128 and ML-KEM implementations; all are fresh author claims requiring independent review.

### Most relevant papers

1. [Quadratic Statistical Randomized Encoding for All Functions](https://eprint.iacr.org/2026/3345)  
   **Benny Applebaum · December 13 · Cryptographic foundations / secure computation**

   The paper resolves a question dating to Ishai and Kushilevitz by showing that every finite function admits a degree-two, three-local randomized encoding with correctness and statistical-privacy errors at most (2^{-lambda}). It also derives consequences for optimal-locality cryptography, complexity theory, and non-interactive multiparty computation.

   **Why it matters:** Degree two and locality three are natural lower-complexity targets, so universality at these parameters closes a persistent foundational gap.  
   **Caveat:** The construction is efficient directly for (mathrm{NC}^1) and selected log-space classes; extending efficiency to every polynomial-time function invokes an additional one-way-function assumption, and the new proof needs scrutiny.

2. [Flipping CRYSTALS: Generic Key Recovery via Rowhammer in Kyber and Dilithium](https://eprint.iacr.org/2026/3328)  
   **Qian Du, Jinnuo Li, Haodong Jiang, Chi Cheng, Jian Weng · December 12 · Post-quantum implementation attacks**

   The authors report a unified Rowhammer fault attack against polynomial-sampling logic shared by Kyber and Dilithium, standardized as ML-KEM and ML-DSA. Their end-to-end experiments on reference implementations claim that one injected bit flip enables complete secret-key recovery: Kyber recovery reduces to linear equations, while two signing-phase paths are demonstrated for Dilithium.

   **Why it matters:** The work targets two deployed post-quantum standards and a shared implementation building block rather than their underlying mathematical assumptions.  
   **Caveat:** Exploitation requires a suitable Rowhammer fault capability; effects on hardened production libraries, protected memory, and different samplers remain unknown.

3. [Harvesting Private Keys at Internet Scale: A Ten Billion Signature Study of Weak Nonces in Digital Signatures](https://arxiv.org/abs/2612.18307)  
   **Samson Umezulike, Fabian Bäumer, Sebastian Strasda, Sebastian Schinzel, Marcus Brinkmann, Fabian Ising · December 11 · Digital signatures / measurement**

   Across more than ten billion ECDSA, Schnorr, and EdDSA signatures from seven blockchain and network-protocol sources, the authors find biased and reused nonces, including cross-key reuse by operators signing for multiple keys. They report recovering 410,566 private keys associated with about USD 6.6 million at measurement time.

   **Why it matters:** It provides large-scale evidence that well-known nonce-generation failures remain exploitable in active systems, including newer Schnorr and EdDSA deployments.  
   **Caveat:** The affected-key and asset totals depend on the selected datasets, attribution rules, collection period, and market values; the study does not imply a flaw in correctly implemented signature schemes.

4. [(t)-Private, ((t+1))-Server PIR with Subpolynomial Communication](https://eprint.iacr.org/2026/3307)  
   **Josh Alman, Yizhi Huang, Kevin Yeo · December 11 · Private information retrieval**

   For every fixed (tgeq2), the paper gives information-theoretic PIR private against any (t) colluding servers while using the minimum (t+1) servers. Communication is (2^{O(sqrt{log nloglog n})}), matching the subpolynomial form previously available for one-private two-server PIR, using a new nonlinear secret-sharing construction.

   **Why it matters:** Earlier generic privacy amplification needed (2^t) servers, so reaching (t+1) materially improves the collusion/server trade-off.  
   **Caveat:** The result assumes replicated data across multiple noncolluding servers and fixed (t); it is asymptotic rather than a deployment benchmark.

5. [The First Practical Semi-Free-Start Collision for Full RIPEMD-128](https://eprint.iacr.org/2026/3251)  
   **Zhuolong Zhang, Shiyao Chen, Guowei Liu, Chenhao Jia, Meiqin Wang · December 8 · Symmetric cryptanalysis**

   The authors report the first practical semi-free-start collision for the complete 64-step RIPEMD-128 compression function. Their attack improves on a (2^{61.57})-complexity theoretical result and produces a colliding pair in about 2.7 hours with negligible memory.

   **Why it matters:** It converts a full-compression-function attack from a theoretical estimate into a practical experiment on a standardized legacy design.  
   **Caveat:** A semi-free-start collision lets the attacker choose the chaining value; it is not a standard collision for the RIPEMD-128 hash function.

6. [Survival of the Compressible: Breaking the Compression Barrier in Hertzbleed Analysis of Standardized ML-KEM](https://eprint.iacr.org/2026/3259)  
   **Tianrun Yu, Ruoyu Ding, Chi Cheng, Yanbin Pan, Jian Weng · December 8 · Post-quantum side channels**

   The paper constructs chosen ciphertexts that remain valid through ML-KEM compression while producing exploitable NTT-domain frequency leakage. The authors demonstrate modular-hint extraction against standardized (	extsf{Indcpa.Dec}), more than four times faster than an earlier method, and feed the hints into a lattice procedure to recover the secret key.

   **Why it matters:** It removes the compression obstacle that previously limited this Hertzbleed-style technique to simplified ML-KEM variants.  
   **Caveat:** Carrying the signal through the re-encryption performed by full CCA-secure (	extsf{ML-KEM.Decaps}) remains open.

7. [Provable Security of FIDO2 in the UC Framework](https://eprint.iacr.org/2026/3337)  
   **Yuxuan Wang, You Lyu, Shengli Liu · December 12 · Authentication protocols**

   The authors define universal-composability functionalities for CTAP 2.1, WebAuthn 2, and FIDO2, and prove UC security for WebAuthn 2. Their analysis finds that CTAP 2.1—and consequently FIDO2—achieves UC security only against adversaries restricted during binding; replacing that phase with UC-secure PAKE yields proposed CTAP 2.1* and FIDO2* variants.

   **Why it matters:** FIDO2 is widely deployed, and composable analysis can reveal assumptions hidden by standalone game-based models.  
   **Caveat:** The result concerns formal models and a proposed protocol modification, not a demonstrated attack on deployed authenticators; compatibility and implementation costs are not evaluated.

8. [A New Class of Matrices with (O(nlog n)) Multiplication, and Applications to Homomorphic Encryption](https://eprint.iacr.org/2026/3253)  
   **Craig Gentry, Yeongmin Lee, Yongwoo Lee, Eunmo Yang · December 8 · Fully homomorphic encryption**

   The paper introduces DFT-pattern matrices whose group-indexed structure exposes convolution, enabling (O(nlog n)) matrix-vector multiplication at multiplicative depth one. Applied to Gentry–Lee bootstrapping, the method reduces the claimed asymptotic per-slot cost from (O(n)) to (O(log n)), and the authors argue that it extends to batched BGV, BFV, and CKKS bootstrapping.

   **Why it matters:** Fast structured linear transforms are central to bootstrapping and could benefit several major FHE families.  
   **Caveat:** The headline improvements are asymptotic; concrete implementations, constants, memory use, and comparisons with tuned bootstrappers are still needed.

### Other notable work by topic

- **Coding and proof systems:** [Elliptic Codes Beyond Johnson](https://eprint.iacr.org/2026/3310) gives deterministic list decoding to capacity for one-point elliptic codes and derives correlated-agreement guarantees relevant to proximity testing.
- **Post-quantum foundations:** [Learning from Modular Bits with an Application to Post-Quantum Encryption](https://arxiv.org/abs/2612.17488) proves worst-case NP-hardness for prescribed-bit modular learning and proposes encryption reduced to worst-case approximate SVP.
- **Verifiable encrypted computation:** [Verifiable CryptoNets](https://arxiv.org/abs/2612.12546) combines CKKS inference with succinct proofs and reports end-to-end MNIST and CIFAR-10 evaluations.
- **Privacy-preserving machine learning:** [End-to-End Cryptanalytic Extraction of Privacy-Preserving Neural Networks](https://eprint.iacr.org/2026/3275) reports exact-weight recovery against fixed-point MPC inference with probabilistic truncation under adaptive full-logit access.
- **Credentials and private search:** [OpenAC+](https://eprint.iacr.org/2026/3256) adds generalized predicates, issuer hiding, and private revocation to transparent anonymous credentials; [Sylva](https://eprint.iacr.org/2026/3272) studies doubly oblivious approximate-nearest-neighbor search using proximity graphs.
- **Version note:** [Groth’s Lower Bound Is Tight](https://eprint.iacr.org/2026/3250) first appeared on December 7, although some feeds listed it on December 8; it was therefore excluded from this week’s ranking rather than counted twice.

### Watch next

- Independent reproduction of the single-bit Rowhammer attacks and assessments of production ML-KEM/ML-DSA implementations with memory protections.
- Responsible-disclosure responses from affected signature operators and measurements of how quickly exposed keys and funds are migrated.
- Proof-level review and concrete instantiations of quadratic randomized encodings and minimal-server collusion-resistant PIR.
- Whether the ML-KEM frequency attack can survive full decapsulation’s Fujisaki–Okamoto re-encryption.
- Implementations showing whether DFT-pattern matrices and elliptic-code decoding improve real FHE and proof-system workloads.

---

## Previous digests

- [2026-12-07](digests/2026/2026-12-07.md)
- [2026-11-30](digests/2026/2026-11-30.md)
- [2026-11-23](digests/2026/2026-11-23.md)
- [2026-11-16](digests/2026/2026-11-16.md)
- [2026-11-09](digests/2026/2026-11-09.md)
- [2026-11-02](digests/2026/2026-11-02.md)
- [2026-10-26](digests/2026/2026-10-26.md)
- [2026-10-19](digests/2026/2026-10-19.md)
- [2026-10-12](digests/2026/2026-10-12.md)
- [2026-10-05](digests/2026/2026-10-05.md)
- [2026-09-28](digests/2026/2026-09-28.md)
- [2026-09-21](digests/2026/2026-09-21.md)
- [2026-09-14](digests/2026/2026-09-14.md)
- [2026-09-07](digests/2026/2026-09-07.md)
- [2026-08-24](digests/2026/2026-08-24.md)
- [2026-08-17](digests/2026/2026-08-17.md)
- [2026-08-10](digests/2026/2026-08-10.md)
- [2026-08-03](digests/2026/2026-08-03.md)
- [2026-07-27](digests/2026/2026-07-27.md)

---

This repository contains published research summaries only. The private workflow that prepares them is not included.
