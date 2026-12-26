# Security and Privacy Policy

This toolkit interacts with Bluetooth Low Energy devices. Scanning can reveal nearby device metadata, and GATT read/write operations can expose or change device state. Use it only with devices you own or are explicitly authorized to inspect.

## Reporting a vulnerability

Do not publish suspected vulnerabilities, device identifiers, captured traffic, or exploit details in a public issue.

Use GitHub's Private vulnerability reporting feature for this repository when available. Otherwise, contact the maintainer through https://github.com/nikhil-247 and request a private reporting channel.

Please include:
- The affected module, version, or commit.
- A clear description of the security or privacy impact.
- Minimal reproduction steps using a device or simulator you are authorized to test.
- A suggested mitigation, if known.

Do not include credentials, personal data, private device identifiers, or third-party telemetry.

## Safe use

- Scan and connect only to devices you own or have permission to assess.
- Do not use GATT writes or commands to change device state without explicit authorization.
- Treat MAC addresses, advertised names, service data, and event logs as potentially identifying information.
- Review and sanitize JSONL logs before sharing or committing them.
- Do not use this project for tracking people or devices without consent.

Maintainer responses are best-effort; no formal response-time guarantee is offered.
