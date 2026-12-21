# Financial sector threat landscape (2025-2026)

A short brief on why the detections in this repo were chosen. Figures and findings are summarised from the sources linked at the end; read them for the full picture.

## Main threats

**Business email compromise and payment fraud.** BEC remains the fraud vector most organisations report, and wire transfers are the payment method most exposed to it (AFP Payments Fraud and Control Survey, cited by PowerDMARC). Attackers now use AI-generated emails that are fluent and context-aware, which removes many of the spelling and tone cues that filters and users relied on (Help Net Security summary of 2025 financial sector research).

**Identity compromise.** Stolen credentials, session theft and MFA fatigue are among the most reliable ways into banks. One attack chain can combine smishing, credential theft, remote-access tools and mule accounts (Blaze Information Security).

**Supply chain and third parties.** Payment processors, cloud providers and managed service providers are attacked to reach many banks at once. Black Kite's 2026 report describes one compromised MSP that cascaded into 32 financial institutions (summarised by CybelAngel).

**Data theft and extortion.** Groups such as Everest and CLOP claimed bank and payments-company victims in 2026 (Intel 471). Bulk data access ahead of extortion is a key signal to catch.

**Hacktivism and nation-state activity.** Banks took about 69% of hacktivist attacks against the financial sector in 2025 (Help Net Security). CrowdStrike's 2026 Financial Services Threat Landscape Report also highlights continued China-nexus espionage against financial data.

## UAE context

- **CBUAE Operational Risk Management Regulation** came into force on 14 September 2026 and puts cyber risk at the centre of operational risk for licensed financial institutions (Gulf News).
- **Incident reporting deadlines** under that regulation are summarised as 4 hours for critical operations, a 24-hour summary report, and 72 hours for high-risk incidents (ATB Legal). Detection and triage must be fast enough to meet them.
- **Authentication:** banks are moving away from SMS and email OTPs towards in-app and biometric approval under CBUAE direction (Gulf News).
- **AI governance:** the CBUAE Guidance Note on Consumer Protection and Responsible Adoption of AI and Machine Learning (February 2026) applies to banks, insurers, exchange houses, finance companies and payment providers (Kiteworks summary).

## What this means for detection

| Threat | What to watch | Detections |
|---|---|---|
| BEC / payment fraud | Payment-change language from new senders; forwarding rules on finance mailboxes | FIN-01, FIN-02 |
| Identity compromise | Risky or new-location sign-ins to payment apps | FIN-03 |
| Data theft / extortion | Bulk downloads from sensitive sites | FIN-04 |
| Swift fraud (Bangladesh Bank-style) | Unexpected logons and internet traffic in the Swift zone | FIN-05, FIN-06 |
| Covering tracks | Cleared logs, silent hosts | FIN-07, FIN-08 |
| Privilege escalation | Group changes on in-scope systems | FIN-09 |

## Sources

- [CrowdStrike 2026 Financial Services Threat Landscape Report](https://www.crowdstrike.com/en-us/resources/reports/crowdstrike-2026-financial-services-threat-landscape-report/)
- [Help Net Security: shadow AI, deepfakes and supply chain compromise in the financial sector](https://www.helpnetsecurity.com/2026/04/22/financial-sector-cyber-threats-report/)
- [Intel 471: Follow the Money, the financial sector's threat landscape in 2026](https://www.intel471.com/blog/follow-the-money-the-financial-sectors-threat-landscape-in-2026)
- [PowerDMARC: phishing in financial services](https://powerdmarc.com/phishing-in-financial-services/)
- [Blaze Information Security: biggest cyber threats in finance](https://www.blazeinfosec.com/?p=2332)
- [CybelAngel: financial services cybersecurity guide](https://cybelangel.com/ja/%e3%83%96%e3%83%ad%e3%82%b0/financial-services-cybersecurity-the-ultimate-guide/)
- [Gulf News: new UAE Central Bank rules target outages, fraud and cyberattacks](https://gulfnews.com/business/banking/new-uae-central-bank-rules-target-outages-fraud-and-cyberattacks-1.500674991)
- [ATB Legal: national and sectoral cybersecurity obligations in the UAE](https://atblegal.com/blog/uae-sector-cyber-obligations/)
- [Gulf News: UAE banks tighten security with biometric logins](https://gulfnews.com/business/banking/more-uae-banks-now-tighten-security-with-biometrics-logins-ai-fraud-checks-1.500456676)
- [Kiteworks: CBUAE AI guidance](https://www.kiteworks.com/regulatory-compliance/cbuae-ai-guidance-uae-financial-institutions-data-security-compliance/)
