# Alternating Bottom Rows in Interlacing Triangles

Mathematical research by John Adrian Newman (independent researcher), with AI-assisted mathematical investigation and verification.

## Manuscript

**Alternating Bottom Rows in Interlacing Triangles**  
John Adrian Newman, 9 December 2026  
Hexagon submission identifier: `hexagon:2612.00914` (submitted for moderation; publication and independent human peer review are not yet confirmed).

## Principal results

- Unique alternating bottom-word maxima for labelled interlacing strips of heights 2, 3 and 4 at every permitted width.
- Exact enumeration establishing the alternating maximum for full triangles of sizes 2 through 10.
- A general monotone-bottom minimum theorem, nonnegative cancellation layers, and a connectivity theorem.
- A recomputed unrestricted nine-row total of 208281207764672005131064950713344, differing from the previously recorded OEIS A347608 value.
- Counterexamples to stronger comparison hypotheses. The arbitrary-size alternating-maximum conjecture remains open.

See [results/summary.csv](results/summary.csv) for selected exact results.

## Reproduction package

Download [Interlacing-Triangles-Hexagon-Submission-Revised.zip](Interlacing-Triangles-Hexagon-Submission-Revised.zip), the exact revised mathematical package prepared for the Hexagon submission. Its SHA-256 is recorded in [SHA256SUMS](SHA256SUMS).

Extract the archive into a separate directory. From that directory run:

```sh
python3 -E -B anc/verify.py
```

The verifier checks the certificate, small computations and stored tables; it does not rerun all large enumerations by default. The archive includes instructions for larger runs. Python 3.10+ and a C++17 compiler with __int128 support are required for the full verification driver. The height-four exact certificate can also be checked with Python's standard library:

```sh
python3 -E -B anc/py/height4_certificate.py
```

The manuscript source is `main.tex` in the archive and is compiled with pdfLaTeX.

## Contributions and scope

John Adrian Newman initiated and directed the investigation and provided SATbeam, a constraint-solving system of his invention. OpenAI GPT contributed mathematical reasoning, proof development, counting algorithms, experiments and manuscript preparation. SATbeam contributed to mathematical exploration, hypothesis testing and verification. Anthropic Claude conducted a separate AI-assisted audit, reproduced principal computational results and developed additional proofs.

Some parts, but not all, have been checked and understood by the author. Independent human mathematical peer review is pending. AI systems and the solver are not authors.

Only non-proprietary mathematical materials belong in this repository. SATbeam's implementation, source code, architecture, private research records and experiment logs are excluded. The mathematical verification software does not depend on SATbeam's implementation.

The repository is being prepared privately. No public release or change of visibility is implied by this setup.
