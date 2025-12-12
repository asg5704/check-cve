# CVE Checker

A collection of security vulnerability checkers for frontend-related packages and tools. These scripts help identify vulnerable versions of React, Node.js, and other related packages in your projects.

## Overview

This repository contains shell scripts that check for critical security vulnerabilities in React Server Components implementations. The scripts analyze your `package.json` and installed packages to detect vulnerable versions and provide remediation guidance.

## CVE Coverage

### CVE-2025-55182 / CVE-2025-66478

**Script:** `check-cve-2025-66478.sh`
**Severity:** Critical (CVSS 10.0)
**Type:** Remote Code Execution (RCE)

Critical vulnerability in React Server Components that allows remote code execution.

**References:**

- [React Security Advisory](https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components)
- [Next.js Security Advisory](https://github.com/vercel/next.js/security/advisories/GHSA-9qr9-h5gf-34mp)

### CVE-2025-55183 / CVE-2025-55184 / CVE-2025-67779

**Script:** `check-cve-2025-55183-55184-67779.sh`
**Severity:** High/Medium (CVSS 7.5 / 5.3)
**Type:** Denial of Service (DoS) and Source Code Exposure

Multiple vulnerabilities in React Server Components:

**References:**

- [React Security Advisory](https://react.dev/blog/2025/12/11/denial-of-service-and-source-code-exposure-in-react-server-components)
- [CVE-2025-55184](https://nvd.nist.gov/vuln/detail/CVE-2025-55184)
- [CVE-2025-67779](https://nvd.nist.gov/vuln/detail/CVE-2025-67779)
- [CVE-2025-55183](https://nvd.nist.gov/vuln/detail/CVE-2025-55183)

## Usage

Run the scripts from the root directory of your Node.js project:

```bash
# Check for RCE vulnerability (CVE-2025-55182 / CVE-2025-66478)
./check-cve-2025-66478.sh

# Check for DoS and Source Code Exposure (CVE-2025-55183 / CVE-2025-55184 / CVE-2025-67779)
./check-cve-2025-55183-55184-67779.sh
```

## Requirements

- `bash` shell
- `package.json` in the current directory
- Optional: `jq` for enhanced JSON parsing (the scripts work without it but are more accurate with it)

## What the Scripts Check

The scripts analyze your project for:

1. Package versions in `package.json`
2. Actual installed versions in `package-lock.json`
3. Installed versions in `node_modules`
4. Vulnerable version ranges for all affected packages
5. Dependency relationships between frameworks and React

## Output

Each script provides:

- Color-coded vulnerability status
- Specific vulnerable packages and versions found
- Recommended patched versions
- Remediation steps
- Links to official security advisories

## Remediation

If vulnerabilities are detected:

1. Update affected packages to patched versions
2. Run `npm audit fix --force` or `yarn upgrade`
3. Verify the fix by running the appropriate checker script again
4. For CVE-2025-55183, review Server Functions for hardcoded secrets that may have been exposed

## License

MIT
