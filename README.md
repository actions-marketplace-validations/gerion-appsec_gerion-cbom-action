# gerion-cbom action

Inventory the cryptography in your Java, Kotlin and Python code as a [CycloneDX](https://cyclonedx.org/capabilities/cbom/) Cryptography Bill of Materials (CBOM), and check it for post-quantum readiness, on every push.

The action runs [gerion-cbom](https://github.com/gerion-appsec/gerion-cbom):

1. **Scan.** It finds algorithms, keys, certificates, TLS settings and crypto libraries in the source, without building or running it, and writes a CBOM.
2. **Check.** It evaluates the CBOM against a post-quantum policy, reports each denied asset to GitHub code scanning, and fails the build when the policy denies something.
3. **Keep.** It uploads the CBOM as a workflow artifact.

## Usage

```yaml
name: Cryptography

on: [push, pull_request]

permissions:
  contents: read
  security-events: write   # to upload the SARIF report

jobs:
  cbom:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: gerion-appsec/gerion-cbom-action@v1
```

Denied assets appear under **Security → Code scanning**, at the line where the code uses them.

### Choose what fails the build

By default every asset that is not quantum-safe is denied, so a project that uses RSA or elliptic curves fails. Start with what is broken today and tighten later:

```yaml
      # Only what is broken today: assets the policy rates weak, such as MD5
      - uses: gerion-appsec/gerion-cbom-action@v1
        with:
          fail-before: "2000"

      # Also what NIST IR 8547 deprecates by 2030
      - uses: gerion-appsec/gerion-cbom-action@v1
        with:
          profile: nist-ir-8547
          fail-before: "2030"

      # Report everything, never fail on findings
      - uses: gerion-appsec/gerion-cbom-action@v1
        with:
          fail-on-denied: "false"
```

The profiles and their deadlines are in the [policy reference](https://github.com/gerion-appsec/gerion-cbom/blob/main/docs/reference/policy.md).

### Only the CBOM

```yaml
      - uses: gerion-appsec/gerion-cbom-action@v1
        with:
          check: "false"
```

## Inputs

| Input | Default | Meaning |
| --- | --- | --- |
| `path` | `.` | Directory to scan, relative to the workspace. |
| `version` | `0.10.0` | gerion-cbom version from PyPI: `0.10.0`, `0.10.*`, a specifier such as `>=0.10,<0.11`, or `latest`. |
| `spec-version` | `1.7` | CycloneDX version of the CBOM: `1.6` or `1.7`. |
| `output` | `cbom.json` | Path of the CBOM. |
| `fail-on-partial` | `false` | Fail when some files could not be read. |
| `check` | `true` | Evaluate the post-quantum policy. |
| `profile` | `default` | `default`, `nist-ir-8547` or `cnsa-2.0`. |
| `cnsa-category` | | CNSA 2.0 system category, with the `cnsa-2.0` profile only. |
| `fail-before` | | Deny only weak assets and assets whose deadline is this year or earlier. |
| `fail-on-denied` | `true` | Fail the step when the policy denies an asset. |
| `sarif` | `cbom.sarif` | Path of the SARIF report. |
| `upload-sarif` | `true` | Upload the SARIF report to code scanning. Needs `security-events: write`. |
| `upload-artifact` | `true` | Upload the CBOM as the artifact `cbom`. |
| `python-version` | `3.12` | Python used to run gerion-cbom: 3.12 or later. |

## Outputs

| Output | Value |
| --- | --- |
| `cbom` | Path of the CBOM. |
| `sarif` | Path of the SARIF report; empty without the check. |
| `denied` | Number of assets the policy denied; empty without the check. |

```yaml
      - id: cbom
        uses: gerion-appsec/gerion-cbom-action@v1
        with:
          fail-on-denied: "false"
      - run: echo "Denied assets: ${{ steps.cbom.outputs.denied }}"
```

## Notes

- Runs on Linux, macOS and Windows runners.
- The code is parsed, never built or executed, and nothing leaves the runner except the uploads you enable.
- On pull requests from forks, GitHub does not grant `security-events: write`: set `upload-sarif: "false"` there, or run the workflow on `push` only.
- For the CBOM format, the command line and the viewer, see the [gerion-cbom documentation](https://github.com/gerion-appsec/gerion-cbom#documentation).

## License

The action is under the [MIT License](LICENSE). gerion-cbom, which it installs, is under AGPL-3.0-or-later.
