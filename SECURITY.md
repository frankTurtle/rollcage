# Security policy

## Reporting a vulnerability

Do not open a public issue for a security problem.

Contact: **security@barretnobel.com**. You can also use GitHub's "Report a vulnerability" (private
security advisory) on the repository once it is enabled.

Please include the affected piece, steps to reproduce, and the impact you see. Do not
include real credentials in a report.

## Scope and design notes

- No secrets in the repository. gitleaks runs as a pre-commit hook and in CI. Test fixtures
  use only AWS's documented example credentials and obviously fake tokens.
- Tests make no network calls. Live LLM and AWS access are opt-in.
- Tools that act on AWS default to dry-run.
- Known-vulnerable pins under `pieces/05-sbom-vuln-triage/demo/apps/` are on purpose: they are the
  scan target for the piece 05 demo and are never installed or run. Their `osv-scanner.toml` files
  record that, and every other accepted advisory, with a reason.

## Verifying a release

From v0.9.0 on, each GitHub release carries the npm tarballs, a Sigstore bundle
(`*.sigstore.json`) and the SLSA build provenance (`*.intoto.jsonl`), produced in CI by
`.github/workflows/publish-init.yml`. Check a tarball with:

```sh
gh attestation verify rollcage-init-<version>.tgz --repo frankTurtle/rollcage
```

The npm packages also carry npm provenance (`npm audit signatures`).
