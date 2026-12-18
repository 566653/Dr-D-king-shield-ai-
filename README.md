# Dr D King Shield AI

**Defensive Windows security-event analysis toolkit** maintained under the Dr D King project identity.

This repository is initialized from the existing local KING-SHIELD-AI source project. It provides an offline Python prototype for explainable analysis of Windows Security events, basic statistical anomaly scoring, and read-only endpoint posture reporting.

## Capabilities

- Analyze normalized JSONL Windows Security events.
- Produce explainable alerts for selected account, group, policy and audit events.
- Apply a batch-based median/MAD heuristic to failed-logon source patterns.
- Export local Windows Security events using a read-only PowerShell script, subject to local permissions.
- Run a local endpoint posture audit and generate JSON reports.
- Use a Tkinter desktop interface for viewing supported event data.
- Run automated unit tests without cloud services or telemetry.

## Quick start

Requirements: Python 3.9 or newer. On Windows, use a Python installation with Tkinter if you want the desktop interface.

~~~powershell
py -3.11 -m unittest discover -s tests -v
py -3.11 -m kingshield sample-events.jsonl --anomalies
py -3.11 -m kingshield.gui
~~~

Read-only local endpoint audit:

~~~powershell
py -3.11 -m kingshield.endpoint --audit --output endpoint-report.json
~~~

Only collect or inspect logs on computers and systems for which you have explicit authorization.

## Repository layout

- kingshield/ — analysis, anomaly scoring, collection, endpoint audit and GUI modules.
- tests/ — automated unit tests.
- docs/ — architecture, model limitations, Active Directory coverage and Windows testing guidance.
- scripts/ — read-only PowerShell collection and posture scripts.
- .github/workflows/ — automated Python test workflow.

## Important limitations

This is a local defensive prototype. It is not a production SIEM, EDR, antivirus, trained AI model, remote administration agent, or guarantee of intrusion detection. The anomaly heuristic is batch-based rather than a calibrated time-series detector. Findings require human review and validation.

## Security and privacy

No cloud collection, telemetry, credential harvesting, hidden access, or automatic enforcement is implemented. Keep reports local and protect them as potentially sensitive security information. Review SECURITY.md before reporting a vulnerability.

## Development

~~~powershell
py -3.11 -m unittest discover -s tests -v
~~~

See CONTRIBUTING.md for contribution guidance. The project is distributed under Apache License 2.0; see LICENSE.

---
Dr D King Shield AI — defensive prototype, documentation and tests.
