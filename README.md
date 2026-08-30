# Offensive Security Intro — TryHackMe Lab Walkthrough

## 📌 Overview
This repository contains the walkthrough and technical documentation for the **Offensive Security Intro** room on TryHackMe. The lab demonstrates directory brute-forcing techniques and administrative privilege abuse on the vulnerable application (**FakeBank**).

---

## 🎯 Lab Tasks & Execution Details

### Task 1 & 2: Environment Setup & Target Verification
* **Objective:** Deploy the vulnerable lab environment and inspect the application.
* **Findings:** Identified target account **`8881`** belonging to Mrs. G. Benjamin with a negative balance of **`-$1,232.32`**.

### Task 3: Directory Brute-Forcing with DIRB
* **Objective:** Discover hidden administrative pages not listed on the main navigation.
* **Execution:** Ran directory brute-forcing using `dirb`:
```bash
dirb [http://fakebank.thm](http://fakebank.thm)```
### Results / Endpoints Identified:

http://fakebank.thm/bank-transfer (Status: 200 OK) — Hidden Admin Panel

http://fakebank.thm/images (Status: 301 Redirect)

### Task 4: Exploit & Account Manipulation
* Objective: Access the hidden /bank-transfer admin page to perform an unauthorized funds transfer.

*Execution:

Navigated to http://fakebank.thm/bank-transfer.

Selected target account 8881 and deposited $2,000.

Result / Flag Obtained: Account balance turned positive, triggering the flag: BANK-HACKED

### 🛡️ Security Mitigations
* Security through Obscurity Failure: Relying on unlinked/hidden URLs for protection is ineffective against enumeration tools like dirb.

* Remediation: Enforce robust Authentication and Role-Based Access Control (RBAC) across all administrative endpoints.
