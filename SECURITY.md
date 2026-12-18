# Security Policy

## Local-First Security Architecture

- **No open network ports for MCP**: Gemlib's built-in MCP server communicates strictly over standard input/output (`stdio`).
- **Local storage**: Your `.gblibrary` and Linked Folders stay on your disk. No cloud account or file upload is required.
- **Third-party plugins**: Plugins run with your user permissions, require explicit desktop confirmation before installation or updates, and can be disabled individually or globally in **Settings ▸ Plugins**. A signed malicious-plugin blocklist (`https://gemlib.app/plugins/blocklist.json`) prevents installation and launch of confirmed malicious plugins; note that absence from the blocklist does not certify safety—only install plugins you trust.

## Reporting a Vulnerability

Please **do not** report security vulnerabilities through public GitHub Issues.

Instead, email **`support@gemlib.app`** with:
- Subject line starting with `[SECURITY]`
- Affected component (macOS app, Windows app, `gemlib` CLI/MCP, Web Clipper, or `gemlib.app`)
- Clear reproduction steps or proof of concept

We aim to acknowledge reports within 2 business days and coordinate responsible disclosure once a fix is verified.
