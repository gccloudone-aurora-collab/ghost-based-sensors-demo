# Ghost-Based Sensors — Demonstration Repository

This repository demonstrates how to integrate [Ghost-Based Sensors (GBS)](https://github.com/gccloudone-aurora-collab/ghost-based-sensors) into GitHub Actions workflows to improve runtime visibility, detect unexpected behaviour, enforce security policies, and automate security responses.

CI/CD runners are ephemeral environments that execute workloads and disappear shortly after completion. Traditional security monitoring solutions are not always well suited to these short-lived environments. GBS helps address this gap by bringing runtime monitoring, forensic evidence collection, behavioural detection, and active protection directly into the pipeline.

GBS uses Strato Core for system event capture, Falco for behavioural detection, and Tetragon for runtime enforcement.

## Demonstration Workflows

The following examples progressively introduce GBS capabilities using a simple repository checkout as a common workload. Each example builds upon concepts introduced in previous workflows.

| Example | Description |
| --- | --- |
| [001 — Checkout Basic](.github/workflows/001-checkout-basic.yaml) | Establishes a simple GitHub Actions workflow without GBS. This serves as the reference workload. |
| [002 — Checkout Capture](.github/workflows/002-checkout-capture.yaml) | Introduces runtime observability and forensic evidence collection, including process execution, filesystem activity, network connections, DNS requests, container activity, and file hashes. Analysis is performed on a separate runner. |
| [003 — Checkout Detection](.github/workflows/003-checkout-detection.yaml) | Introduces custom detection rules based on expected workload behaviour. |
| [004 — Checkout Anomaly](.github/workflows/004-checkout-anomaly.yaml) | Demonstrates detection of unexpected workload behaviour during analysis. |
| [005 — Checkout Anomaly Notification](.github/workflows/005-checkout-notification.yaml) | Extends anomaly detection with automated security notifications. |
| [006 — Checkout Protection](.github/workflows/006-checkout-protection.yaml) | Enables active runtime protection, allowing expected operations while enforcing security restrictions at the kernel level. |
| [007 — Checkout Protection Anomaly](.github/workflows/007-checkout-protection-anomaly.yaml) | Demonstrates active runtime protection by blocking an unexpected workflow file write. |
| [008 — Checkout Protection Reconnaissance](.github/workflows/008-checkout-protection-recon.yaml) | Demonstrates active runtime protection by blocking an unauthorized read of process environment information. |
| [009 — Checkout Protection Notification](.github/workflows/009-checkout-protection-notification.yaml) | Combines active runtime protection with automated security notification following a protected workload failure. |

## Security Policies

The demonstration workflows use reusable security configurations:

- [Detection rules](.github/gbs/detection/checkout.yaml) — Define expected workload behaviour and identify deviations.
- [Protection policies](.github/gbs/protection/checkout.yaml) — Prevent selected unauthorized operations during execution.

These configurations provide starting points for developing workload-specific security policies.

## Getting Started

Navigate to the [Actions](https://github.com/gccloudone-aurora-collab/ghost-based-sensors-demo/actions) tab and manually execute the demonstration workflows in numerical order. Review the execution logs, job summaries, and available forensic artifacts.

Examples 007, 008, and 009 intentionally fail their protected workloads. These failures demonstrate successful enforcement rather than broken workflows.

Notifications are simulated and require no external services or credentials.

## Project Resources

For implementation details, configuration options, and integration guidance, visit the [Ghost-Based Sensors project](https://github.com/gccloudone-aurora-collab/ghost-based-sensors).