# Online word lattice verification

Minimal, dependency-free reproducibility repository for Pauli Rikula's preprint **Online lattice geometry of words: Level-two Simon congruence, roots and exact invariants**.

- [Original research repository](https://github.com/kummahiih/python-lattice-filtration-equations)
- [Zenodo v2 paper and archived reproducibility package](https://doi.org/10.5281/zenodo.24966040)
- [certXiv v1 evaluation of preprint v2](https://certxiv.org/abs/certxiv:2612.00054)
- [Exact v2 verification artifact (earlier review)](https://github.com/kummahiih/online-word-lattice-verification/tree/12176421c3aeacb88e15caa2dc78312989166fd1)
- [Original implementation revision](https://github.com/kummahiih/python-lattice-filtration-equations/tree/18c7b6448d0f23710b1cfba343fd1c55dce3b1e6)

## V3 replay

The current verifier is strengthened for the upcoming Zenodo preprint v3, addressing the external AI referee's artifact comments. The online algorithm is unchanged. The v3 verifier and [bibliography](references-v3.bib) match the prepared reproducibility archive exactly. A v3 DOI will be linked after the new Zenodo deposit; no new certXiv review or sandbox result is claimed.

Run from the repository root with Python 3.12:

```sh
python -B verify_word_lattice.py
```

No dependencies, installation, network access or file writes are needed. The script checks the six-row example table, 1,093 words, 6,015 nonempty prefix instances, 21 ordered Gram matrices, 152 named congruence classes, norm-two roots and 22 additional capacity-control prefixes. V3 adds 1,093 fixed-frame checks of literal named degrees, reconstructed adjacency, both Grams and reversal, and explicit collision matrices. Independent exact dense controls are used for comparison.

The finite checks are reproducibility evidence for the proposed certXiv TCB-2 tier, not formal proofs of the general theorems or evidence of novelty. Code is distributed under the original MIT licence. AI assistance is disclosed in the paper.
