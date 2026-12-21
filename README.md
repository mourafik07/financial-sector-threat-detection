# Financial Sector Threat Detection

Detections for the attacks that cost banks and payment companies the most money: business email compromise and payment fraud, account takeover on payment systems, attacks on the Swift environment, and cardholder data exposure. Each rule is mapped to MITRE ATT&CK and to the control it supports in **PCI DSS v4.0.1** and the **Swift CSCF v2026**, so the same content serves the SOC and the compliance team.

Built for Microsoft Sentinel / Defender XDR (KQL), with Sigma versions of the Windows rules.

## Why these scenarios

- BEC and invoice/payment fraud are still the top fraud vector for most organisations, and AI-written lures have removed many of the usual red flags. See [docs/threat-landscape.md](docs/threat-landscape.md).
- Swift-connected institutions must attest every year against the Swift CSCF, which includes a mandatory logging and monitoring control (6.4).
- PCI DSS v4.0.1 Requirement 10 expects automated daily log review (10.4.1.1) and prompt detection of security control failures (10.7.2).
- In the UAE, the CBUAE Operational Risk Management Regulation (effective 14 September 2026) sets short incident reporting deadlines, so detection has to be fast and evidence-ready. See [playbooks/bec-payment-fraud.md](playbooks/bec-payment-fraud.md).

## Detections

| # | Detection | Scenario | ATT&CK | PCI DSS v4.0.1 | Swift CSCF v2026 |
|---|---|---|---|---|---|
| FIN-01 | Payment or bank-detail change request from a new sender domain | BEC / invoice fraud | T1566, T1656 | - | 2.9 |
| FIN-02 | Finance mailbox forwarding to an external address | BEC after mailbox takeover | T1114.003 | - | - |
| FIN-03 | Risky or new-country sign-in to a payment application | Account takeover | T1078.004 | 10.2.1.1, 10.4.1.1 | 4.2, 5.1 |
| FIN-04 | Bulk download from finance or customer-data sites | Data theft before extortion | T1530, T1213 | 10.2.1.1 | - |
| FIN-05 | Interactive logon to a Swift secure-zone host by a non-operator | Swift environment compromise | T1078, T1021.001 | - | 1.1, 5.1, 6.4 |
| FIN-06 | Swift secure-zone host talking to the internet | C2 / exfiltration from Swift zone | T1071, T1041 | - | 1.4, 6.4 |
| FIN-07 | Audit log cleared or audit policy changed on in-scope hosts | Covering tracks | T1070.001, T1562.002 | 10.2.1.6, 10.3.4 | 6.4 |
| FIN-08 | In-scope host stopped sending logs | Security control failure | T1562.006 | 10.7.2 | 6.4 |
| FIN-09 | User added to a privileged group in the CDE or Swift zone | Privilege escalation | T1098 | 10.2.1.2, 10.2.1.5 | 1.2, 5.1 |

KQL is in [`detections/kql/`](detections/kql/), Sigma in [`detections/sigma/`](detections/sigma/). The full mapping with reasoning is in [docs/compliance-mapping.md](docs/compliance-mapping.md).

## Watchlists

The rules use Sentinel watchlists so they can be tuned without editing KQL. Samples with test values are in [`watchlists/`](watchlists/):

| Watchlist | Used by |
|---|---|
| `FinanceUsers` | FIN-01, FIN-02 |
| `PaymentApps` | FIN-03 |
| `SensitiveSites` | FIN-04 |
| `SwiftZoneHosts` | FIN-05, FIN-06, FIN-07, FIN-08 |
| `SwiftOperators` | FIN-05 |
| `CdeHosts` | FIN-07, FIN-08 |

FIN-09 uses a list of privileged group names inside the rule instead, because group changes are logged on domain controllers.

## Dashboard

A browser dashboard for FIN alerts: alerts by scenario, a regulatory reporting clock for critical incidents (CBUAE deadlines), and a table of monitoring evidence per PCI DSS requirement and Swift control. Load a JSON-lines alerts file or try it with synthetic demo data for a fictional bank.

- Live demo: https://mourafik07.github.io/fin-dashboard/?demo
- Source: [mourafik07.github.io/fin-dashboard](https://github.com/mourafik07/mourafik07.github.io/tree/main/fin-dashboard)

## Response playbook

[playbooks/bec-payment-fraud.md](playbooks/bec-payment-fraud.md) covers what to do when FIN-01 or FIN-02 fires, including the payment recall step (time matters most here) and regulatory notification.

## Status

Rules are written and reviewed but marked `pending-test` until run against lab or replayed data. Contributions and test results are welcome.

## Repository layout

```
detections/kql/     Sentinel analytics rules (one file per detection)
detections/sigma/   Sigma rules for the Windows-based detections
docs/               Threat landscape, compliance mapping
playbooks/          Incident response runbooks
watchlists/         Sample watchlists (test data only)
```

## License

MIT
