# Security Policy

**Please do not disclose security-related issues publicly. See [Reporting a Vulnerability](#reporting-a-vulnerability) below.**

This policy applies to all repositories in the [Crustum](https://github.com/Crustum) organization that do not contain their own `SECURITY.md` file.

## Supported Versions

Security fixes are provided for the latest release of each currently maintained release line of a plugin. Older releases and unreleased development versions do not receive security fixes.

Security fixes are applied to the maintained release branch of the affected plugin and published as a patch release. Please upgrade to a supported release as soon as a fix is available.

## Reporting a Vulnerability

If you discover a security vulnerability in a Crustum repository, please report it privately through GitHub:

1. Open the repository where you found the issue.
2. Go to the **Security** tab.
3. Select **Report a vulnerability** and submit the report.

Please do not open a public issue, pull request, or discussion for security vulnerabilities.

To help us reproduce and fix the issue quickly, please include:

- The affected plugin/repository and its version
- Your CakePHP and PHP versions
- A description of the vulnerability and its potential impact
- Steps to reproduce the issue, proof of concept, or example code, if available
- A suggested fix, if you have one

For your own safety and the safety of our users, please only test against your own installation or data, and do not access, modify, or delete data belonging to others.

## Disclosure

We will acknowledge receipt of your report, investigate the issue, and keep you informed about the fix. Once a fix has been released, we may publish a GitHub Security Advisory describing the vulnerability and credit the reporter, unless you prefer to remain anonymous.

Please keep your report confidential until a fix has been released.

## Scope

This policy covers the code distributed from Crustum repositories. Vulnerabilities in CakePHP itself or in third-party dependencies should be reported to the respective upstream projects.
