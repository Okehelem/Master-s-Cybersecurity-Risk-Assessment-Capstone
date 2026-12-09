# Illustrative policy and architecture enhancements
New portfolio examples, not adopted client policies.

## Access control
Approve individual accounts, assign minimum privileges, require MFA where supported, review access quarterly and revoke access on departure. Record approval and verification.

## Backup and recovery
Identify critical records, define recovery objectives, schedule protected backups, restrict backup access and test restoration. Record results and exceptions.

## Incident response
Record the incident, notify the responsible owner, preserve evidence, contain with authorized support, recover and document lessons learned. Consult payment provider for suspected payment compromise.

## Generic target architecture
```mermaid
flowchart LR
 G[Guest network] --> W[Internet gateway]
 P[Business network] --> W
 P --> S[Payment service]
 P --> B[Protected backup]
```
Conceptual design only; no real client topology or validated segmentation is depicted.
