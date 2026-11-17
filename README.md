<div align="center">

# CVE Checker

**Shell scripts that scan a Node.js project for React Server Components vulnerabilities by comparing declared, locked and installed package versions.**

![Bash](https://img.shields.io/badge/Bash-4EAA25?logo=gnubash&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

[Overview](#overview) · [CVE coverage](#cve-coverage) · [How it works](#how-it-works) · [Quickstart](#quickstart) · [Remediation](#remediation)

</div>

---

## Overview

Two standalone Bash scripts that check a project for the December 2025 React Server Components vulnerabilities. Run one from your project root and it reports which affected packages you have, which versions are installed, and what to upgrade to.

- **Three sources of truth.** Checks `package.json`, `package-lock.json` and `node_modules`, since the declared range often differs from what is installed.
- **No install step.** Plain Bash. `jq` is optional.
- **Clear exit codes.** Exits non-zero when a vulnerable version is found, so it can run in CI.
- **Limits.** Version-range matching only. It does not scan source code or confirm that a vulnerable code path is reachable. Only `package-lock.json` is read, not `yarn.lock` or `pnpm-lock.yaml`.

## CVE coverage

| | Script | CVEs | Severity | Type |
| --- | --- | --- | --- | --- |
| **RCE** | `check-cve-2025-66478.sh` | CVE-2025-55182, CVE-2025-66478 | Critical (CVSS 10.0) | Remote code execution |
| **DoS and source exposure** | `check-cve-2025-55183-55184-67779.sh` | CVE-2025-55183, CVE-2025-55184, CVE-2025-67779 | High / Medium (CVSS 7.5 / 5.3) | Denial of service, source code exposure |

References:

- [React advisory: critical RCE](https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components)
- [Next.js advisory GHSA-9qr9-h5gf-34mp](https://github.com/vercel/next.js/security/advisories/GHSA-9qr9-h5gf-34mp)
- [React advisory: DoS and source code exposure](https://react.dev/blog/2025/12/11/denial-of-service-and-source-code-exposure-in-react-server-components)
- [CVE-2025-55183](https://nvd.nist.gov/vuln/detail/CVE-2025-55183), [CVE-2025-55184](https://nvd.nist.gov/vuln/detail/CVE-2025-55184), [CVE-2025-67779](https://nvd.nist.gov/vuln/detail/CVE-2025-67779)

## How it works

```mermaid
flowchart LR
    A[package.json] --> D[Compare against<br/>vulnerable ranges]
    B[package-lock.json] --> D
    C[node_modules] --> D
    D --> E[Report and<br/>exit code]
```

1. **Declared version.** Reads the dependency range for `next`, `react` and related packages from `package.json`.
2. **Locked version.** Reads the resolved version from `package-lock.json` (needs `jq`).
3. **Installed version.** Falls back to `node_modules/<pkg>/package.json`.
4. **Compare.** Matches versions against the known vulnerable ranges, including framework-to-React dependency relationships.
5. **Report.** Prints color-coded status, the patched version to move to, remediation steps and advisory links. Exits 1 if vulnerable, 0 otherwise.

## Quickstart

### Prerequisites

- `bash`
- A `package.json` in the directory you run from
- Optional: `jq` for more accurate version parsing

### Run

Run from the root of the project you want to check:

```bash
# RCE (CVE-2025-55182 / CVE-2025-66478)
/path/to/check-cve/check-cve-2025-66478.sh

# DoS and source code exposure (CVE-2025-55183 / CVE-2025-55184 / CVE-2025-67779)
/path/to/check-cve/check-cve-2025-55183-55184-67779.sh
```

## Project structure

```
check-cve/
├── check-cve-2025-66478.sh                 # RCE checker
├── check-cve-2025-55183-55184-67779.sh     # DoS / source exposure checker
├── LICENSE
└── README.md
```

## Remediation

If a script reports a vulnerable version:

1. Upgrade the affected packages to the patched versions the script prints.
2. Reinstall (`npm audit fix --force` or `yarn upgrade`) and run the script again to confirm.
3. For CVE-2025-55183, review Server Functions for hardcoded secrets, since source code may have been exposed.

## License

MIT. See [LICENSE](LICENSE).
