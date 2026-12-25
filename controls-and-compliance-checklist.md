# Controls and compliance checklist

Botium Toys (fictional company)

## Controls assessment

| Control in place? | Answer | Reason |
|---|---|---|
| Least privilege | No | All employees can access stored data |
| Disaster recovery plans | No | None in place |
| Password policies | No | A policy exists but is below minimum complexity requirements |
| Separation of duties | No | Not implemented |
| Firewall | Yes | Uses defined security rules |
| Intrusion detection system | No | Not installed |
| Backups | No | No backups of critical data |
| Antivirus software | Yes | Installed and monitored |
| Legacy system monitoring, maintenance and intervention | No | Done, but with no regular schedule or clear intervention methods |
| Encryption | No | Credit card data is not encrypted |
| Password management system | No | None centralized |
| Locks | Yes | Sufficient locks |
| CCTV surveillance | Yes | Up to date |
| Fire detection and prevention | Yes | Functioning |

## PCI DSS

| Best practice | Answer | Reason |
|---|---|---|
| Only authorized users can access credit card data | No | All employees may have access |
| Card data is handled in a secure environment | No | No encryption, broad access |
| Encryption for card transaction data | No | Not used |
| Secure password management policies | No | Weak policy, no management system |

## GDPR

| Best practice | Answer | Reason |
|---|---|---|
| E.U. customers' data is kept private and secure | No | Not encrypted, broad access |
| 72-hour breach notification plan | Yes | Plan established |
| Data is classified and inventoried | No | Assets still need to be identified and classified |
| Privacy policies and procedures are enforced | Yes | Developed and enforced |

## SOC 1 and SOC 2

| Best practice | Answer | Reason |
|---|---|---|
| User access policies are established | No | Least privilege and separation of duties missing |
| PII/SPII is kept confidential | No | Not encrypted, broad access |
| Data integrity is ensured | Yes | Controls integrated |
| Data is available to authorized users | Yes | Availability ensured |
