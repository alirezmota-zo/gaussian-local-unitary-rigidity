# Local-unitary rigidity of Gaussian states
## One oscillator per party

**Ali Reza Motavalli** · Independent researcher · [ORCID 0009-0002-7640-125X](https://orcid.org/0009-0002-7640-125X) · 24 December 2026

Revised, unrefereed preprint. [Read the paper (PDF)](Rigidity.pdf) · [LaTeX source](Rigidity.tex) · [Source and verification archive](Rigidity-source-and-checks.zip) · [SHA-256 checksums](SHA256SUMS) · [Citation metadata](CITATION.cff)

## Main results

For finitely many individually labelled Gaussian oscillator states, one oscillator per party:

* Arbitrary local unitary equivalence of pure or mixed Gaussian states is equivalent to Gaussian local unitary equivalence.
* At a specified site, every local implementation is Gaussian exactly when neither a singleton product factor nor a pure two-site product factor containing that site splits off.
* The mixed result includes nonfaithful states and correlated separable mixed components. Entanglement is not necessary for this form of rigidity.

The proofs work on actual Hilbert Fock vectors and bounded density operators. The mixed proof uses canonical vectorization of the positive square root, and its normal-form representation follows from the density's Gaussian Weyl characteristic rather than being an additional hypothesis. The positive finite trace criterion is proved equivalent to the absolutely norm-convergent rank-one nuclear-series characterization of trace class. Grouped multimode parties, infinitely many sites, approximate implementation and nonunitary maps are outside the theorem's scope.

## Formal proof and reproducibility

The source archive contains 165 unified Lean proof modules, with exact source and verification receipts: 60 unchanged original pure-state modules, 58 mixed-operator and characteristic modules, 45 reused independently audited Williamson/GNS modules (documented identifier disambiguation and working-source import differences), and two final unified modules. The alternative original R14 proof closure is retained independently, not counted as new distinct unified modules. The primary declarations in UnifiedActualGaussian.lean are actual_gaussian_density_iff_thermal, actual_gaussian_mixed_equivalence and actual_gaussian_mixed_site_iff; the actual normalized Gaussian density premise uses the literal convergent Weyl trace characteristic and does not assume Williamson normal-form existence. Standard Lean axioms only (propext, Classical.choice, Quot.sound). 

The exact toolchain is native Lean 4.34.1, commit 5045d0056413266e57c625dcd7c365b10e377c52, with Mathlib d13f23b723b8a846827a245b89c10fc7d3f11612. See the archive's README and latest verification receipts; replay-mixed.zsh performs dependency-ordered strict compilation and native replay, while replay-r14-original.zsh independently rebuilds the alternative R14 route. The earlier pure-state version remains in repository history; this revision replaces the main manuscript and archive while preserving historical releases.

## Research contributions and status

Ali Reza Motavalli initiated and directed the research programme, selected the research problems and interrogated proposed solution pathways. OpenAI Codex and collaborating AI agents developed the mathematical arguments, searched prior work, produced the formal proofs, conducted adversarial checks and prepared the manuscript. This work has not undergone independent human peer review. Literature searches cannot establish historical priority.

Licensed under [CC BY 4.0](LICENSE.md). Third-party dependencies retain their own licenses.
