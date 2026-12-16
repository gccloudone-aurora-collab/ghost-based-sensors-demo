# 👻 Ghost-Based Sensors — Demo Repository

This repository demonstrates how to integrate [Ghost-Based Sensors (GBS)](https://github.com/gccloudone-aurora-collab/ghost-based-sensors) into GitHub Actions workflows to improve runtime visibility, detect unexpected behaviour, enforce security policies, and automate security responses.

*CI/CD runners are ephemeral (👻) environments that execute workloads and disappear shortly after completion. Traditional security monitoring solutions are not always well suited to these short-lived environments. GBS helps address this gap by bringing runtime monitoring, forensic evidence collection, behavioural detection, and active protection directly into the pipeline.*

GBS uses **Strato Core** for system event capture, **Falco** for behavioural detection, and **Tetragon** for runtime enforcement.

## Demonstration Workflows

The following examples progressively introduce GBS capabilities using a simple repository checkout as a common workload. Each example builds upon concepts introduced in previous workflows.

| Example | Description | Workflow Status |
| --- | --- | --- |
| [001 — Checkout Basic](.github/workflows/001-checkout-basic.yaml) | A simple GitHub Actions workflow without GBS. This is the example workload. | [![001](https://github.com/gccloudone-aurora-collab/ghost-based-sensors-demo/actions/workflows/001-checkout-basic.yaml/badge.svg?branch=main)](https://github.com/gccloudone-aurora-collab/ghost-based-sensors-demo/actions/workflows/001-checkout-basic.yaml) |
| [002 — Checkout Capture](.github/workflows/002-checkout-capture.yaml) | Add GBS observability and forensic evidence collection, including process execution, filesystem activity, network connections, DNS requests, container activity, and file hashes. | [![002](https://github.com/gccloudone-aurora-collab/ghost-based-sensors-demo/actions/workflows/002-checkout-capture.yaml/badge.svg?branch=main)](https://github.com/gccloudone-aurora-collab/ghost-based-sensors-demo/actions/workflows/002-checkout-capture.yaml) |
| [003 — Checkout Detection](.github/workflows/003-checkout-detection.yaml) | Add detection rules based on expected activities. | [![003](https://github.com/gccloudone-aurora-collab/ghost-based-sensors-demo/actions/workflows/003-checkout-detection.yaml/badge.svg?branch=main)](https://github.com/gccloudone-aurora-collab/ghost-based-sensors-demo/actions/workflows/003-checkout-detection.yaml) |
| [004 — Checkout Anomaly](.github/workflows/004-checkout-anomaly.yaml) | Demo of anomaly detection during analysis. | [![004](https://github.com/gccloudone-aurora-collab/ghost-based-sensors-demo/actions/workflows/004-checkout-anomaly.yaml/badge.svg?branch=main)](https://github.com/gccloudone-aurora-collab/ghost-based-sensors-demo/actions/workflows/004-checkout-anomaly.yaml) |
| [005 — Checkout Anomaly Notification](.github/workflows/005-checkout-notification.yaml) | Demo of anomaly detection with notification. | [![005](https://github.com/gccloudone-aurora-collab/ghost-based-sensors-demo/actions/workflows/005-checkout-notification.yaml/badge.svg?branch=main)](https://github.com/gccloudone-aurora-collab/ghost-based-sensors-demo/actions/workflows/005-checkout-notification.yaml) |
| [006 — Checkout Protection](.github/workflows/006-checkout-protection.yaml) | Enable active runtime protection while allowing expected activities. | [![006](https://github.com/gccloudone-aurora-collab/ghost-based-sensors-demo/actions/workflows/006-checkout-protection.yaml/badge.svg?branch=main)](https://github.com/gccloudone-aurora-collab/ghost-based-sensors-demo/actions/workflows/006-checkout-protection.yaml) |
| [007 — Checkout Protection Anomaly](.github/workflows/007-checkout-protection-anomaly.yaml) | Enable active runtime protection and block an unexpected file write. | [![007](https://github.com/gccloudone-aurora-collab/ghost-based-sensors-demo/actions/workflows/007-checkout-protection-anomaly.yaml/badge.svg?branch=main)](https://github.com/gccloudone-aurora-collab/ghost-based-sensors-demo/actions/workflows/007-checkout-protection-anomaly.yaml) |
| [008 — Checkout Protection Reconnaissance](.github/workflows/008-checkout-protection-recon.yaml) | Enable active runtime protection and block an unexpected file read. | [![008](https://github.com/gccloudone-aurora-collab/ghost-based-sensors-demo/actions/workflows/008-checkout-protection-recon.yaml/badge.svg?branch=main)](https://github.com/gccloudone-aurora-collab/ghost-based-sensors-demo/actions/workflows/008-checkout-protection-recon.yaml) |
| [009 — Checkout Protection Notification](.github/workflows/009-checkout-protection-notification.yaml) | Block an unexpected file read and send a notification. | [![009](https://github.com/gccloudone-aurora-collab/ghost-based-sensors-demo/actions/workflows/009-checkout-protection-notification.yaml/badge.svg?branch=main)](https://github.com/gccloudone-aurora-collab/ghost-based-sensors-demo/actions/workflows/009-checkout-protection-notification.yaml) |

> **Note:** Examples 007, 008, and 009 are expected to display failing
> workflow statuses. These failures demonstrate successful GBS runtime
> enforcement.

## Security Policies

The demonstration workflows use reusable security configurations:

- [Detection rules](.github/gbs/detection/checkout.yaml) — Define expected workload behaviour and identify deviations.
- [Protection policies](.github/gbs/protection/checkout.yaml) — Prevent selected unauthorized operations during execution.

Examples 002–009 start capture before checkout and run Stop and Analyze in the same job, even when a workload step fails. Examples 006–009 add Protect between Start and checkout. GBS removes the local SCAP after analysis. Only the detection count is passed to the notification job in 005.

GBS v4 loads both files directly through `policy-file` using the run commit (`github.sha`). Analyze uses detection rules in 003–009. Protect uses the protection policy in 006–009. If you edit either file, run `sha256sum .github/gbs/*/checkout.yaml` and update the matching `policy-sha256` values in the workflows.

The protection policy allows `/usr/bin/git` to write workflow files for the rest of the job. Shell writes like the one in 007 remain blocked.

## Getting Started

Navigate to the [Actions](https://github.com/gccloudone-aurora-collab/ghost-based-sensors-demo/actions) tab and manually execute the demonstration workflows in numerical order. Review the execution logs and job summaries.

Examples 007, 008, and 009 intentionally fail their protected workloads. These failures represent successful enforcement, not broken workflows.

Notifications are simulated and require no external services or credentials.

## Project Resources

For implementation details, configuration options, and integration guidance, visit the [Ghost-Based Sensors project](https://github.com/gccloudone-aurora-collab/ghost-based-sensors).

## AI Assistance

This repository was developed with AI assistance, using an LLM to help design, implement, troubleshoot, and document the demonstration workflows.
