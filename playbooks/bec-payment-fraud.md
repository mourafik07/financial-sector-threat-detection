# Playbook: BEC and payment fraud

**Triggers:** FIN-01 (payment-change request from a new sender), FIN-02 (finance mailbox forwarding out), or a user report of a suspicious payment request.

**Goal:** stop money leaving, or get it back, then find out how the attacker got in.

Speed matters more here than in most incidents: the chance of recovering a fraudulent transfer drops sharply after the first hours.

## 1. Triage (first 15 minutes)

- [ ] Was a payment made or scheduled because of this email? Ask the recipient and Accounts Payable directly, by phone or in person, not by replying to the email.
- [ ] Check the sender: domain age, look-alike spelling, reply-to different from from-address, SPF/DKIM/DMARC results in the message headers.
- [ ] Search for the same sender or subject sent to other users:
  ```kql
  EmailEvents
  | where TimeGenerated > ago(7d)
  | where SenderFromDomain == "<domain>" or Subject has "<subject fragment>"
  | project TimeGenerated, RecipientEmailAddress, Subject, DeliveryAction, NetworkMessageId
  ```
- [ ] If FIN-02 fired, treat the finance mailbox as compromised (go to step 3 in parallel).

## 2. Stop the money (if a payment was made)

- [ ] Call the bank's payments or treasury operations team immediately with the transaction reference, amount, beneficiary and time.
- [ ] Ask for a recall or hold on the payment. For cross-border payments, ask the bank to use the Swift gpi Stop and Recall service if available.
- [ ] Put a hold on any other pending payments to the same beneficiary.
- [ ] Record every call: time, who, reference number.

## 3. Contain the account

- [ ] Revoke the user's sessions and reset the password; confirm MFA methods have not been changed or added.
- [ ] Remove malicious inbox rules and mailbox forwarding (check `Get-InboxRule` and the mailbox forwarding settings).
- [ ] Block the sender domain and any IOCs (URLs, IPs) in the mail gateway.
- [ ] Purge the email from all mailboxes that received it.

## 4. Investigate

- [ ] Sign-in history for the affected users: new countries, new devices, legacy authentication, MFA prompts (see FIN-03).
- [ ] Mailbox audit log: what the attacker read, sent, deleted or searched for (`MailItemsAccessed`, `Send`, `SoftDelete`).
- [ ] OAuth app consents granted by the user (illicit consent is a common persistence method).
- [ ] Other users who replied to or clicked the attacker's emails.

## 5. Notify

- [ ] Internal: CISO, Finance leadership, Legal, Compliance.
- [ ] Regulator: for CBUAE-licensed institutions, the Operational Risk Management Regulation (effective 14 September 2026) sets short deadlines, summarised as 4 hours for incidents affecting critical operations, a 24-hour summary report and 72 hours for high-risk incidents. Compliance should confirm which applies; the SOC's job is to have the timeline and evidence ready.
- [ ] Law enforcement and the receiving bank, through the bank's fraud team.
- [ ] Customers, if their data or funds are affected, as directed by Legal.

## 6. Recover and improve

- [ ] Confirm out-of-band verification (call-back to a known number) is enforced for every bank-detail change.
- [ ] Add the case to FIN-01 tuning: new keywords, look-alike domains.
- [ ] Short lessons-learned write-up: timeline, root cause, what detected it, what would have caught it sooner.

## Evidence to keep

Original email with full headers (.eml), sign-in logs, mailbox audit logs, inbox rule changes, payment records, call log with the bank, timeline of actions.
