# Local-unitary rigidity of pure Gaussian states: One oscillator per party

**Ali Reza Motavalli** · Independent researcher · Preprint v1.0.0 · 23 December 2026

Let two pure Gaussian vectors on a finite nonempty set of labelled oscillators be related by a product of arbitrary one-site unitaries. A product of Gaussian one-site unitaries then realizes the same equality, including the prescribed global phase. Given one implementation, every implementation acts by a Gaussian unitary at a specified site exactly when that site belongs to no one- or two-site product factor. The whole system counts as a factor. The result addresses a question of Giedke and Kraus for one oscillator per party. The proof uses four-photon identities and nonvanishing higher occupations to constrain arbitrary number-dependent phases. It includes a formal derivation of the equivalence between the Weyl and ladder descriptions in the number-basis Fock model.

## Reading and checking the result

* [Manuscript](Rigidity.pdf) and [LaTeX source](Rigidity.tex)
* [Source, formal proofs, tests, verification logs and literature review](Rigidity-source-and-checks.zip)
* [SHA-256 checksums for the three files](SHA256SUMS)

Run `shasum -a 256 -c SHA256SUMS` in this directory. Extract the ZIP in a separate empty directory, verify the inner manifest there and follow its README. The main statements are in `proofs/Conventional.lean`. The archive includes reproducible commands for Lean 4.34.1 and a pinned Mathlib checkout. Neither compiled objects nor third-party dependencies are distributed.

The theorem starts from a fixed pair of pure Gaussian vectors and uses a fixed tensor partition. It gives no test for inferring equivalence from measured purities or marginal spectra. Mixed states and groups of several oscillators at one site are outside its scope. See [Giedke and Kraus, §VI](https://arxiv.org/pdf/1311.0509v2#page=12) for the motivating question.

## Contributions and review

Ali Reza Motavalli initiated the research programme, set its goals and required originality checks and formal verification. OpenAI Codex and collaborating AI agents developed the argument, searched the literature, wrote and tested the proofs, and prepared the manuscript. An earlier AI review supplied the initial phase argument. A separate AI-assisted review checked the argument and independently rebuilt the proofs. No independent human peer review has taken place. The search does not establish historical priority.

Original materials are available under [CC BY 4.0](LICENSE.md).
