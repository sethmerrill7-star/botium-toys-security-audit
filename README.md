# Security Audit: Botium Toys

A practice audit from the Google Cybersecurity Certificate. Botium Toys is a fictional company.

## Scope and goals
I reviewed the company's security program, including employee devices, the internal network and systems, to find which controls and compliance practices still need to be implemented.

## Approach
I used the provided risk assessment to complete a [controls and compliance checklist](controls-and-compliance-checklist.md) covering PCI DSS, GDPR and SOC 1/SOC 2. The assessment references the Identify function of the NIST CSF and rates risk at **8 out of 10**.

## Key findings
| Priority | Finding | Risk |
|---|---|---|
| 1 | All employees can access stored data, possibly including cardholder data and PII/SPII | Unauthorized access or data theft |
| 2 | Credit card data is not encrypted | Exposure of payment data and possible fines |
| 3 | No backups or disaster recovery plan | Permanent data loss and business disruption |
| 4 | No intrusion detection system | Attacks may go unnoticed |
| 5 | Weak password policy and no password management system | Compromised accounts and lost productivity |

## Recommendations
1. Implement least privilege and separation of duties, starting with cardholder data and PII/SPII.
2. Encrypt credit card data where it is stored, processed and transmitted.
3. Back up critical data and create a disaster recovery plan.
4. Install an intrusion detection system.
5. Strengthen the password policy and enforce it with a centralized password management system.
6. Set a regular maintenance schedule and clear intervention steps for legacy systems.
7. Inventory and classify assets and data.

## Existing strengths
Firewall, antivirus software, data integrity and availability controls, privacy policies, a 72-hour breach notification plan for E.U. customers, locks, CCTV, and fire detection and prevention.
