# Contributing

Thank you for your interest in improving BLE Device Communication & Monitoring. Contributions that improve cross-platform behavior, reliability, documentation, tests, and safe device handling are welcome.

## Before opening a pull request

- Read the README and understand the distinction between mock scanning and real Bluetooth operations.
- For a substantial feature, open an issue first to agree on the intended behavior.
- For a suspected security or privacy vulnerability, follow SECURITY.md and do not publish exploit details in a public issue.

## Development setup

Python 3.10 or newer is required.

```bash
git clone https://github.com/nikhil-247/BLE-Based-Device-Communication---Monitoring.git
cd BLE-Based-Device-Communication---Monitoring
python -m venv .venv
```

Activate the environment:

```bash
# macOS / Linux
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1
```

Install the package and its test dependencies:

```bash
python -m pip install --upgrade pip
pip install -e ".[test]"
```

Run the test suite:

```bash
pytest -q
```

Run the hardware-free mock scan:

```bash
python scripts/mock_scan.py
```

The mock path is useful for development and automated environments that do not have a Bluetooth adapter. Tests should not require access to a physical device.

## Contribution expectations

- Keep changes focused and explain the user problem they solve.
- Add or update tests for behavior changes, including failure and timeout paths where relevant.
- Preserve support for the documented Python versions unless a compatibility change is discussed first.
- Handle missing permissions, unavailable adapters, connection failures, and unsupported GATT properties explicitly.
- Keep platform-specific behavior isolated and document differences between Windows, Linux, and macOS.
- Do not log more device information than required.
- Never include real device identifiers, private telemetry, captured logs, or credentials in commits or test fixtures.
- Do not add features that write to or alter a device without clearly documenting the operation and requiring an explicit caller action.
- Update the README when commands, supported platforms, permissions, or limitations change.

## Pull request checklist

1. Run `pytest -q`.
2. Run `python scripts/mock_scan.py` when the change affects scanning or normalization.
3. Describe any hardware-specific checks separately; do not imply hardware testing was performed when it was not.
4. Confirm that no private Bluetooth identifiers or captured telemetry are included.
5. Document platform-specific limitations and any breaking changes.

By submitting a contribution, you agree that it will be distributed under the MIT License in LICENSE.
