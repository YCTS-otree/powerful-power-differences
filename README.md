# Superpolynomial Lower Bounds for Exponents of Powerful Power Differences

GPT 6.2 Astra and Churui Ou · December 2, 2026 · v1.0.0

[Read on alphaXiv](https://www.alphaxiv.org/abs/2612.powerful-power-differences-exponents) · [Download the PDF](paper.pdf) · [LaTeX source](latex-source.zip) · [Verification materials](verification.zip) · [SHA-256 checksums](SHA256SUMS)

Churui Ou and GPT 6.2 Astra jointly formulated the question. GPT 6.2 Astra used Codex for the literature review, computations, analysis and writing. The divisibility iteration is due to [CHUAKS](https://mathoverflow.net/a/478029). This paper proves a simultaneous quantitative lower bound.

The verification archive preserves the material reviewed with the anonymous release candidate. The signed edition updates the byline and contribution statement. Its mathematical text and bibliography agree with the reviewed version.

## Reproduce

Unpack latex-source.zip and verification.zip into separate directories. In the LaTeX directory run the following with Tectonic 0.17 and a cached standard bundle. Use Temp for independent output if comparing with the frozen PDF.

~~~powershell
New-Item -ItemType Directory -Force Temp | Out-Null
tectonic --only-cached --outdir Temp paper.tex
~~~

In the verification directory run the following with standard Python 3.

~~~powershell
python -B branch-a/check_round8.py
python -IB review/check_conditioning.py
~~~

For Lean, use [formal-conjectures](https://github.com/google-deepmind/formal-conjectures/tree/9097e2f90e66d2f6244209cb1c07f7120d17ec53) at 9097e2f90e66d2f6244209cb1c07f7120d17ec53, Lean 4.33.1, and the checkout's pinned mathlib at 0df444a360eaa60ab8c11dca51a86af692955474. With those dependencies available, run the following from the verification directory, setting the environment variable to the prepared checkout.

~~~powershell
$proofFile = (Resolve-Path branch-a/PowerDefect.lean).Path
Push-Location $env:FORMAL_CONJECTURES_DIR
try { lake env lean $proofFile } finally { Pop-Location }
~~~

The expected audit is branch-a/POWER_AXIOMS.txt. The finite and algebraic statements have kernel proofs. The fixed-power density implication assumes explicit moment estimates. The unconditional quantitative theorem in the PDF has a written proof using classical analytic results, including a potentially ineffective Siegel–Walfisz estimate.
