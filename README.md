# Online word lattice verification

Minimal, dependency-free reproducibility repository for Pauli Rikula's preprint **Online lattice geometry of words: Level-two Simon congruence, roots and exact invariants**.

- [Original research repository](https://github.com/kummahiih/python-lattice-filtration-equations)
- [Zenodo v3 paper and archived reproducibility package](https://doi.org/10.5281/zenodo.24988676)
- [Zenodo v2 paper and archived reproducibility package](https://doi.org/10.5281/zenodo.24966040)
- [certXiv v1 evaluation of preprint v2](https://certxiv.org/abs/certxiv:2612.00054)
- [Exact v2 verification artifact (earlier review)](https://github.com/kummahiih/online-word-lattice-verification/tree/12176421c3aeacb88e15caa2dc78312989166fd1)
- [Original implementation revision](https://github.com/kummahiih/python-lattice-filtration-equations/tree/18c7b6448d0f23710b1cfba343fd1c55dce3b1e6)

## V4 manuscript revision (prepared 9 December 2026)

The next manuscript revision keeps the V3 online algorithm and finite verifier unchanged. The predecessor archive is [Zenodo v3, DOI 10.5281/zenodo.24988676](https://doi.org/10.5281/zenodo.24988676). The author identifies the current published certXiv record as `certxiv:2612.00054v1`; the supplied dashboard reports 79/100 and TCB-2. No new V4 Zenodo DOI or new certXiv publication/replay is claimed.

| V4 replay component | Git blob SHA-1 |
| --- | --- |
| `verify_word_lattice.py` | `a77a1a3ddcfb78da422485a37bcfafda4fc66ece` |
| `online_word_lattice.py` | `08b0f89294c8513840a4494c418e1818c53f8c07` |

The [V4 bibliography](references-v4.bib) includes immutable line anchors to author-source passages. The [archived CI excerpts](ci-replay-v3.txt) identify the exact checked-out main-repository commit, Python versions, command and PASS output. Both code blobs match those tested in CI. These excerpts are GitHub Actions evidence, not a fresh local run or independent certXiv replay of the V4 submission.

**Citation-index correction:** `cxli` refers to an author-maintained GitHub chapter at a fixed commit, not a DOI-bearing article. Do not assign a DOI to that entry in the citation dossier. The STACS paper and its DOI belong to `simon` only. The other pinned author-source entries are likewise repository references.

## V3 replay

The current verifier accompanies the published Zenodo preprint v3 (DOI `10.5281/zenodo.24988676`) and addresses the external AI referee's artifact comments. The online algorithm is unchanged. The v3 verifier, implementation and bibliography have matching Git blob hashes in this repository and the pinned main research repository.

## Release mapping

| Item | Exact version or file |
| --- | --- |
| Previous public certXiv article | [certxiv:2612.00054, v1](https://certxiv.org/abs/certxiv:2612.00054), corresponding to Zenodo v2 |
| Manuscript for proposed certXiv v2 | [Zenodo v3](https://doi.org/10.5281/zenodo.24988676) |
| Manuscript PDF | [online-word-lattices-v3.pdf](https://github.com/kummahiih/python-lattice-filtration-equations/blob/ac72f8572cce6e0aebb985dfd37b4bb2793d5b71/paper/online-word-lattices-v3.pdf) |
| Manuscript source | [online-word-lattices-v3.tex](https://github.com/kummahiih/python-lattice-filtration-equations/blob/ac72f8572cce6e0aebb985dfd37b4bb2793d5b71/paper/online-word-lattices-v3.tex) |
| V3 bibliography | [references-v3.bib](https://github.com/kummahiih/online-word-lattice-verification/blob/119c990c94ad70eb5072664544445d42558835d4/references-v3.bib) |
| Exact V3 verification code | [commit 119c990c94ad70eb5072664544445d42558835d4](https://github.com/kummahiih/online-word-lattice-verification/tree/119c990c94ad70eb5072664544445d42558835d4) |
| V3 archive | [Zenodo record 24988676](https://zenodo.org/records/24988676), `word-lattice-v3-reproducibility.zip` |

The previous public certXiv v1 article displayed TCB-2 (Reproducible Compute) on 9 December 2026, as observed by the author. That status belongs to the previous public article, not to the proposed V3 manuscript revision. No successful independent certXiv replay of the V3 artifact or publication of certXiv v2 is claimed.

The main research repository reports successful V3 CI runs on Python 3.10 and 3.12 ([CI run](https://github.com/kummahiih/python-lattice-filtration-equations/actions/runs/48174085564)); these are distinct from an independent certXiv replay.

## Run the verifier

Run from the repository root with Python 3.12:

```sh
python -B verify_word_lattice.py
```

No dependencies, installation, network access or file writes are needed. The script checks the six-row example table, 1,093 words, 6,015 nonempty prefix instances, 21 ordered Gram matrices, 152 named congruence classes, norm-two roots and 22 additional capacity-control prefixes. V3 adds 1,093 fixed-frame checks of literal named degrees, reconstructed adjacency, both Grams and reversal, and explicit collision matrices. Independent exact dense controls are used for comparison.

The finite checks are reproducibility evidence for the proposed revision's certXiv TCB-2 tier, not formal proofs of the general theorems or evidence of novelty. Code is distributed under the original MIT licence. AI assistance is disclosed in the paper.
