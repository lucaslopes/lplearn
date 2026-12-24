# Changelog

## 1.0.1

- Require serde_json 1.0.157 for the native JSON bridge to address
  RUSTSEC-2026-0649, RUSTSEC-2026-0650 and RUSTSEC-2026-0659.
- Update the explainer to KaTeX 0.18.4, Vite 8.4.6 (including the fix for
  GHSA-p4f5-76q4-ffq7), the React plugin 6.4.0 and Vitest 4.1.12.
  The new dependency tree removes esbuild, semver, vite-node and tinypool.
  Use Node 24 to match the Pages build.
- Group weekly Dependabot updates for npm, Python, Cargo and GitHub Actions.
  Verify the six platform wheels and source archive before the 1.0.1
  TestPyPI rehearsal.

The Python API, command-line interface, native protocol and numerical
algorithms are compatible with 1.0.0.
