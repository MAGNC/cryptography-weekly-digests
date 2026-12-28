# Cryptography Weekly Digests

The newest issue is displayed in full below. [Open the archived copy for December 28, 2026](digests/2026/2026-12-28.md).

---

## Weekly Cryptography Research Digest

**Coverage: December 22–28, 2026 (inclusive).** Dates use the earliest archive record located; December 23 for the arXiv entry is its v1 submission date. Cross-posts and in-window revisions are counted once. This issue focuses on constructive and defensive work. Where direct ePrint retrieval was unavailable, paper metadata and claims were checked against mirrored author abstracts. Proofs and benchmarks were not independently reproduced.

### Executive summary

This week’s strongest systems results move costs around rather than eliminate them: a ring-free FHE prototype reports millisecond ciphertext refresh under extra assumptions, while a private-retrieval system trades substantial one-time setup for small online transfers. Iris shifts signing work to a stronger server so a constrained client can participate in generating a standard ML-DSA signature. In zero knowledge, zk8 targets byte-oriented workloads, Binius64+1 strengthens guarantees for a modified proof system, and two applications show how to validate photo edits or guide program synthesis without disclosing the original input. A separate result extends secret-key policy encryption to circuits whose size need not be fixed at setup.

### Most relevant papers

1. [Fully Homomorphic Encryption without Rings: Plain LWE with a Practical Error Refresh](https://eprint.iacr.org/2026/3618)  
   **Philippe Chartier, Mohammed Lemou · December 24 · Fully homomorphic encryption**

   The authors build a ciphertext refresh for FHE without ring or module structure. On an NVIDIA H200, they report 7.2 ms for refreshing 2-bit messages and 14 ms for 8-bit messages; full function evaluation was still slower than TFHE-rs in their matched-GPU comparison.

   **Why it matters:** It gives practitioners a concrete performance point for FHE without structured lattices.  
   **Caveat:** The packed construction relies on two circular-security assumptions, including one not reduced to LWE, and uses 1–7 GB of keys in the reported configurations.

2. [Iris: Asymmetric Two-Party ML-DSA Protocol](https://eprint.iacr.org/2026/3589)  
   **Li Yao, Zhenkai Hu, Haofei Wang, Kang Yang, Yu Yu · December 23 · Post-quantum signatures / MPC**

   Iris lets a constrained client and a more powerful server jointly generate an ML-DSA signature without either holding the whole signing key. The authors give a proof against malicious participants and report averages of 85.92 ms and 12.76 KB of communication per ML-DSA-44 signature in their prototype.

   **Why it matters:** It targets a common deployment pattern—such as a device and a service—where giving both sides equal work is a poor fit.  
   **Caveat:** The client savings shift work to the server; capacity and latency need evaluation under realistic loads and networks.

3. [zk8: Efficient zero-knowledge proofs for byte circuits](https://eprint.iacr.org/2026/3620)  
   **Zile Huang, Zachary DeStefano, Michael Walfish · December 24 · Zero knowledge**

   zk8 treats bytes, rather than individual bits, as the natural units of a circuit. The authors implement a sum-check-based proof system for this representation and report substantially higher throughput than their selected baselines on byte-oriented workloads.

   **Why it matters:** A byte-native representation fits workloads such as FP8 arithmetic, bitwise operations, and regular-expression matching without forcing every operation into a bit-level description.  
   **Caveat:** The gains are workload- and baseline-dependent; they do not establish a general advantage over other proof systems.

4. [SPAE: Communication-Efficient Single-Server PIR with Sublinear Computation](https://eprint.iacr.org/2026/3619)  
   **Xukun Wang, Hu Tan, Ying Zhang · December 24 · Private information retrieval**

   SPAE lets a client retrieve a record without telling the server which record it chose. For 8-KiB records in a 64-TiB database, the authors report 19 KiB of online communication and 43.94 KiB per query on average once hint refreshes are included.

   **Why it matters:** It shows how to combine small downloads with sublinear amortized server work without periodically repeating the initial preprocessing.  
   **Caveat:** Initial offline communication was still 6.25 TiB for that database, so setup needs to be amortized over enough queries.

5. [Binius64+1: Zero Knowledge and Straight-Line Extraction in the QROM, with Smaller Proofs](https://eprint.iacr.org/2026/3591)  
   **Vincenzo Botta, Emanuele Ragnoli · December 23 · Post-quantum proof systems**

   The authors prove statistical zero knowledge and straight-line extraction guarantees for a modified Binius64 in the quantum random-oracle model. On ten upstream example circuits, they report proofs 25–59% smaller and faster verification with the modified design.

   **Why it matters:** The guarantees address specific properties assumed by proposals for post-quantum wallet authentication.  
   **Caveat:** They apply to the modified protocol, not unmodified Binius64; the authors neither prove zero knowledge for upstream’s padding nor demonstrate an attack on it.

6. [Secret-Key CP-ABE for Unbounded Circuits from Plain LWE](https://eprint.iacr.org/2026/3530)  
   **Jaehyung Kim · December 22 · Attribute-based encryption**

   The paper constructs secret-key encryption in which a ciphertext can specify an access policy without fixing a circuit depth, width, or input length at setup. The secret portion of an attribute key depends on the security parameter, not on the size of the policy circuit.

   **Why it matters:** A deployment could support more complex access policies over time without sizing secret attribute keys for a particular circuit budget in advance.  
   **Caveat:** This is a selective-security result in the secret-key setting. It assumes quasipolynomial hardness of LWE with a superpolynomial modulus-to-noise ratio and does not establish practical costs.

7. [Verbatim: Zero-Knowledge Proofs of Photo Edits for Cameras Already on the Market](https://eprint.iacr.org/2026/3533)  
   **Jipeng Zhang, Jiaheng Zhang · December 22 · Image provenance / zero knowledge**

   Verbatim proves that a published image is a permitted edit of a JPEG signed by a compatible, unmodified C2PA camera. It supports edits such as cropping and redaction without revealing the original pixels; the authors report 1.39 seconds of proving time for a 12.5-megapixel quarter crop on eight server cores.

   **Why it matters:** Existing camera signatures can anchor verifiable edits without requiring a new sensor or signing pipeline.  
   **Caveat:** Edits from the same capture remain linkable through public signed metadata. The proof verifies a transformation, not whether the scene was staged or the original camera was trustworthy.

8. [Program Synthesis from Hidden Test Suites](https://arxiv.org/abs/2612.38844)  
   **Zunchen Huang · December 23 · Zero knowledge / program synthesis**

   A test-suite owner gives proof-backed feedback showing that a proposed set of candidate programs fails at least one hidden test, without revealing the test. Using feedback about one candidate at a time, the prototype solved 184 of 206 CodeContests-derived runs, with an information-leakage bound of 13.3 bits about the suite in that evaluation.

   **Why it matters:** It allows programmers to improve candidates against proprietary or contest test suites while limiting what the feedback exposes.  
   **Caveat:** Larger feedback sets trade fewer rounds for a looser leakage bound; the benchmark uses program sketches rather than arbitrary programs.

### Other notable work by topic

- **Privacy:** [Ariadne](https://eprint.iacr.org/2026/3623) handles approximate private set intersection when either party may misbehave. [Communication-Optimal Eviction Scheduling for Reliable Path ORAM](https://eprint.iacr.org/2026/3630) proves optimality within its public-scheduling model.
- **Encrypted computation:** [Verifying HE Computation with Low Server Overhead](https://eprint.iacr.org/2026/3628) reports up to 48% added server time in its CKKS tests, with substantial client download costs.
- **Signatures:** [Two-Scalar Signatures from DDH in the Standard Model](https://eprint.iacr.org/2026/3636) reports 64-byte P-256 signatures without a random oracle, trading compact signatures for a much larger verification key and costly offline work.
- **Provenance and disclosure:** [zkDarkroom](https://eprint.iacr.org/2026/3561) is a separate RAW-capture and multi-editor design from the authors of Verbatim, not a cross-post. [NeedProof](https://arxiv.org/abs/2612.38128) checks whether requested disclosures are minimal relative to a registered workflow, not whether that workflow accurately represents the user’s intent.

### Watch next

- Independent checks of the ring-free FHE security assumptions and like-for-like refresh, full evaluation, and batched throughput benchmarks.
- End-to-end Iris and SPAE deployment costs, including server-side work and one-time data movement.
- Broader zk8 and Binius64+1 benchmarks, and newsroom tests that measure what Verbatim reveals across multiple edits of the same photo.

---

## Previous digests

- [December 21, 2026](digests/2026/2026-12-21.md)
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

This repository contains research summaries only, not the workflow source code.
