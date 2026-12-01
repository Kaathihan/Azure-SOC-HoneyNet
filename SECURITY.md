# Security Policy: Azure SOC + Honeynet

## Reporting a vulnerability

Please **don't open a public issue** for security problems. Use GitHub's private reporting instead:
[**Report a vulnerability**](https://github.com/Kaathihan/Azure-SOC-HoneyNet/security/advisories/new).
I'll acknowledge within 5 business days and keep you updated until it's fixed. Credit is given unless you prefer otherwise.

## What this repository contains

Documentation and read-only KQL queries from a lab that has been torn down. There is no deployable code, no infrastructure template and no running service, so the usual software attack surface doesn't apply.

## Things to know before reusing it

- **The lab was deliberately insecure.** The "before" architecture exposed VMs, Key Vault and Storage to the internet on purpose. Don't reproduce it in a subscription that holds anything real, and tear it down when you're done.
- **Use a dedicated subscription** with a budget alert, and delete the resource group afterwards; exposed VMs attract constant brute-force traffic.
- **The queries only read** from Log Analytics. They need the Log Analytics Reader role at most; don't run them with an account that has write access you don't need.
- **Screenshots and metrics contain no secrets** and no private IP plans. Public attacker IPs in attack maps are third-party addresses observed hitting the honeynet.

## Automated checks on this repository

- Secret scanning with push protection, plus private vulnerability reporting
- Dependabot alerts, malware alerts and security update PRs
