# Ghost-Based Sensors — Demonstration Repository

This repository demonstrates how to integrate [Ghost-Based Sensors (GBS)](https://github.com/gccloudone-aurora-collab/ghost-based-sensors) into GitHub Actions workflows to improve runtime visibility, detect unexpected behaviour, enforce security policies, and automate security responses.

CI/CD runners are ephemeral environments that execute workloads and disappear shortly after completion. Traditional security monitoring solutions are not always well suited to these short-lived environments. GBS helps address this gap by bringing runtime monitoring, forensic evidence collection, behavioural detection, and active protection directly into the pipeline.

GBS uses Strato Core for system event capture, Falco for behavioural detection, and Tetragon for runtime enforcement.

## Demonstration Workflows

The following examples progressively introduce GBS capabilities using a simple repository checkout as a common workload. Each example builds upon concepts introduced in previous workflows.

| Example | Description |
| --- | --- |
| [001 — Checkout Basic](.github/workflows/001-checkout-basic.yaml) | Establishes a simple GitHub Actions workflow without GBS, providing a reference workload against which subsequent security-enhanced examples can be compared. |
| [002 — Checkout Capture](.github/workflows/002-checkout-capture.yaml) | Introduces runtime observability and forensic evidence collection, including process execution, filesystem activity, network connections, DNS requests, container activity, and file hashes. Captured evidence is analyzed on a separate runner. |
| [003 — Checkout Detection](.github/workflows/003-checkout-detection.yaml) | Introduces custom behavioural detection rules based on expected repository checkout activities. Establishes a baseline that produces zero detections during normal execution. |
| [004 — Checkout Anomaly](.github/workflows/004-checkout-anomaly.yaml) | Demonstrates anomaly detection by deliberately introducing unexpected process execution, repository modifications, and outbound network connections using the established detection rules. |
| [005 — Checkout Anomaly Notification](.github/workflows/005-checkout-notification.yaml) | Extends anomaly detection with automated security notifications. Uses the native GBS detection count to conditionally trigger a mock DevOps notification. |
| [006 — Checkout Protection](.github/workflows/006-checkout-protection.yaml) | Introduces active runtime protection through a custom enforcement policy, allowing normal repository operations while enforcing security restrictions at the kernel level. |
| [007 — Checkout Protection Anomaly](.github/workflows/007-checkout-protection-anomaly.yaml) | Demonstrates file integrity protection by attempting an unauthorized modification to a GitHub Actions workflow file. GBS blocks the operation and fails the affected workload. |
| [008 — Checkout Protection Reconnaissance](.github/workflows/008-checkout-protection-recon.yaml) | Demonstrates protection against reconnaissance by attempting to access process environment information using a synthetic test value. GBS denies the operation without exposing actual credentials. |
| [009 — Checkout Protection Notification](.github/workflows/009-checkout-protection-notification.yaml) | Combines runtime enforcement with automated incident notification. GBS blocks the reconnaissance attempt and fails the protected workload, triggering a separate mock DevOps notification job. |

## Security Policies

The demonstration workflows use reusable security configurations:

- [Detection rules](.github/gbs/detection/checkout.yaml) — Define expected workload behaviour and identify deviations.
- [Protection policies](.github/gbs/protection/checkout.yaml) — Prevent selected unauthorized operations during execution.

These configurations provide starting points for developing workload-specific security policies.

## Getting Started

Navigate to the [Actions](../../actions) tab and manually execute the demonstration workflows in numerical order. Review the execution logs, job summaries, and available forensic artifacts.

Examples 007, 008, and 009 intentionally fail their protected workloads. These failures represent successful enforcement, not broken workflows. Notifications are simulated and require no external services or credentials.

## Project Resources

For implementation details, configuration options, and integration guidance, visit the [Ghost-Based Sensors project](https://github.com/gccloudone-aurora-collab/ghost-based-sensors).

## License

See [LICENSE](LICENSE) for details.