# Online word lattice verification

Minimal, dependency-free reproducibility repository for Pauli Rikula's preprint **Online lattice geometry of words: Level-two Simon congruence, roots and exact invariants**, version 2.

- [Original research repository](https://github.com/kummahiih/python-lattice-filtration-equations)
- [Zenodo v2 paper and archived reproducibility package](https://doi.org/10.5281/zenodo.24966040)
- [Source revision in the original repository](https://github.com/kummahiih/python-lattice-filtration-equations/tree/18c7b6448d0f23710b1cfba343fd1c55dce3b1e6)

## Replay

Run from the repository root with Python 3.12:

```sh
python -B verify_word_lattice.py
```

No dependencies, installation, network access or file writes are needed. The script checks the six-row example table, 1,093 words, 6,015 nonempty prefix instances, 21 ordered Gram matrices, 152 named congruence classes, norm-two roots and 22 additional capacity-control prefixes. Independent exact dense controls are used for comparison.

The finite checks are reproducibility evidence for the proposed certXiv TCB-2 tier, not formal proofs of the general theorems or evidence of novelty. The Python files and bibliography are unchanged copies of the v2 reproducibility artifacts. Code is distributed under the original MIT licence. AI assistance is disclosed in the paper.

