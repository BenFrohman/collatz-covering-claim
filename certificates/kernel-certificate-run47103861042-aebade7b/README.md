# Official CI kernel certificate: run 47103861042 on commit aebade7b

`kernel-certificate-run47103861042.zip` is the GitHub Actions artifact `kernel-certificate`
(artifact id 15717193313) from the push run of the workflow "Kernel certificate":

- Run: https://github.com/BenFrohman/collatz-covering-claim/actions/runs/47103861042 (conclusion: success)
- Commit: aebade7baa37c3bee4330a2fc49387bd3942804a (main, "Merge pull request #4 from BenFrohman/ga50-ci-layout")
- Run date: 2026-12-03 06:15 CT (12:15 UTC)
- Artifact expires on GitHub: 2027-03-03
- Zip SHA-256: 3b41a704d45063efbc5a85c33a1a3320086fa0575bfd3b08fa221583948d1413

The zip is committed byte-for-byte as GitHub produced it (downloaded from the artifact API; its
members were checked against `gh run download` of the same artifact). The Lean sources, lakefile,
lake-manifest.json and lean-toolchain at aebade7b are identical to those on `main` when this file was added.

Contents (8 files, unmodified; SHA-256 of each in `SHA256SUMS.txt`):
KernelCertificateAudit.lean, axioms.raw.txt, axioms.txt, build.log, environment.txt, leanchecker.txt, modules.txt, sorry-scan.txt.

Result lines, quoted from the files:
- environment.txt: `lean-toolchain: leanprover/lean4:v4.34.0`
- build.log: `Build completed successfully (4 jobs).`
- sorry-scan.txt: `RESULT: 0 hits`
- axioms.txt: `AUDIT PASS: 1 theorems in 1 modules depend only on propext, Classical.choice, Quot.sound (or on no axioms)`
- leanchecker.txt: `RESULT: 2 of 2 modules replayed through the kernel, 0 failures`

Why a zip and not the extracted files: the artifact's generated `KernelCertificateAudit.lean`
has no module header and is not a built module, so committing it extracted would put an
unbuilt `.lean` file in the tree. The zip keeps every artifact file exactly as CI produced it.

The older certificate files elsewhere in certificates/ (run 43954479556) are unchanged and kept as history.
