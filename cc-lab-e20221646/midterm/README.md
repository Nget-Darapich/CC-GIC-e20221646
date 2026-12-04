# Midterm Practical Exam — Variant 12 (Allow-List Network ACLs and an Incident IP Block)

- **Student name:** Nget Darapich
- **Student ID:** e20221646
- **Learner Lab user name:** voclabs/user5622976=NGET_DARAPICH
- **Blocked public IP:** 175.100.24.226/32
- **Date completed:** 2026-12-04


## 1. Custom VPC
![fw-vpc subnets and route table](images/01-fw-vpc-subnets.png)

## 2. Allow-List NACLs
![fw-web-nacl rules](images/02-fw-web-nacl-rules.png)
![fw-app-nacl rules](images/03-fw-app-nacl-rules.png)

## 3. Acceptance Tests
![Internet 8080 blocked despite fw-app-sg](images/04-app-8080-blocked.png)
![Web to app and software updates](images/05-web-to-app-and-updates.png)
![Web tier through the browser](images/06-browser-web-tier.png)

## 4. Incident Block
![DENY rule for my /32](images/07-block-my-ip-rule.png)
![Browser blocked, CloudShell allowed](images/08-blocked-vs-cloudshell.png)

## 5. README Question
**Why no Security Group could do it (1–3 sentences):**
Security Groups support only ALLOW rules, so there is no way to deny one address while `fw-web-sg` still allows HTTP from `0.0.0.0/0`; the only option would be removing access for everyone. A Network ACL supports explicit DENY rules evaluated in rule-number order, so my `DENY TCP 80 from 175.100.24.226/32` at rule 90 matches before the `ALLOW TCP 80 from 0.0.0.0/0` at rule 100, blocking only my address while every other client (like CloudShell) still gets in.

## Clean-Up Confirmation
- [x] `fw-web`, `fw-app`, `fw-web-sg`, `fw-app-sg`, `fw-igw`, and `fw-vpc` (with both NACLs) deleted.