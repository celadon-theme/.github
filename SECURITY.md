# Security Policy

Celadon is a color theme — a set of terminal/editor config files and a Python
palette generator. There's little attack surface, but if you spot something
that looks like a security problem in any repo under the
[`celadon-theme`](https://github.com/celadon-theme) org, we'd like to hear it.

## Reporting

Please **don't** open a public issue for a suspected vulnerability. Instead:

- Use GitHub's [private vulnerability reporting](https://docs.github.com/en/code-security/security-advisories/guidance-on-reporting-and-writing-information-about-vulnerabilities/privately-reporting-a-security-vulnerability)
  on the affected repository (**Security → Report a vulnerability**), or
- email **michael@hohlios.com**.

Include what you found and how to reproduce it. We'll acknowledge within a few
days and keep you posted on the fix.

## Scope

In scope: anything shipped from the org's repositories — port files, the
generator and its build/CI, and released assets.

Out of scope: the color choices themselves (contrast or accent concerns aren't
security issues — open a normal issue on the hub for those), and third-party
tools that consume the themes (Ghostty, iTerm2, etc.).
