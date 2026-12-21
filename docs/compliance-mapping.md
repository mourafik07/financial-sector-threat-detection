# Compliance mapping

How each detection supports PCI DSS v4.0.1 and Swift CSCF v2026. A detection does not make you compliant on its own; it is evidence that monitoring for the control is in place.

## PCI DSS v4.0.1, Requirement 10 (log and monitor all access)

| Requirement | Summary | Detections / notes |
|---|---|---|
| 10.2.1.1 | Log individual user access to cardholder data | FIN-03, FIN-04 rely on these logs |
| 10.2.1.2 | Log all actions by administrative users | FIN-09 |
| 10.2.1.5 | Log changes to identification and authentication credentials | FIN-09 (group membership changes) |
| 10.2.1.6 | Log initialisation, stopping or pausing of audit logs | FIN-07 |
| 10.3.4 | File integrity monitoring / change detection on audit logs | FIN-07 (log clearing) |
| 10.4.1 / 10.4.1.1 | Daily review of security and CDE logs, using automated mechanisms (required since 31 March 2025) | All FIN rules run as scheduled analytics: this is the automated review |
| 10.5.1 | Keep 12 months of audit log history, 3 months immediately available | Set Sentinel workspace retention accordingly |
| 10.7.2 | Detect and respond promptly to failures of critical security controls (required since 31 March 2025) | FIN-08 |

## Swift CSCF v2026

| Control | Type | Detections / notes |
|---|---|---|
| 1.1 Swift Environment Protection | Mandatory | FIN-05: only expected users reach the secure zone |
| 1.2 Operating System Privileged Account Control | Mandatory (advisory for type B) | FIN-09 |
| 1.4 Restriction of Internet Access | Mandatory | FIN-06 |
| 2.9 Transaction Business Controls | Mandatory | FIN-01 supports the business controls around payment-detail changes |
| 4.2 Multi-Factor Authentication | Mandatory | FIN-03 (sign-in risk and MFA result) |
| 5.1 Logical Access Control | Mandatory | FIN-03, FIN-05, FIN-09 |
| 6.4 Logging and Monitoring | Mandatory | FIN-05 to FIN-09 |
| 6.5A Intrusion Detection | Advisory | FIN-06 |

Control list taken from Swift CSCF v2026 guidance (26 mandatory and 6 advisory controls). Check the current CSCF document on [swift.com](https://www.swift.com/myswift/customer-security-programme-csp) before an assessment: controls are updated every year and CSCF v2027 has already been published.

## Sources

- [Ampcus Cyber: PCI DSS Requirement 10 explained (v4.0.1)](https://www.ampcuscyber.com/blogs/pci-dss-requirement-10/)
- [Bottomline: Swift CSP customer guide, CSCF 2026](https://www.bottomline.com/download_file/90fd3971-64e5-414d-942a-5427a013a375/7006)
- [Deloitte: Swift CSP compliance for 2026](https://www.deloitte.com/ca/en/Industries/consumer/perspectives/swift-csp-compliance.html)
- [PCI SSC document library](https://www.pcisecuritystandards.org/document_library/)
