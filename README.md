# AWS VPC Peering Lab | EWB Cloud Labs

**Author:** Yashaswini Krishna Pai ([@yashaswinipai9](https://github.com/yashaswinipai9))  
**Region:** Asia Pacific (Mumbai, `ap-south-1`)  
**Status:** Completed & Cleaned Up ($0.00 Billing)

## Overview
This repository contains the documentation and evidence for the **AWS VPC Peering, Routing and Security Groups** project completed for the EWB Cloud Labs Virtual Internship. 

The lab successfully establishes private connectivity between two isolated Virtual Private Clouds (`VPC-A` and `VPC-B`) using custom route tables, security groups, a bastion host, and a VPC peering connection (`pcx-0d971152031c2ca40`).

---

## Repository Structure
* **`docs/`** — Contains the full, detailed project report PDF complete with step-by-step console walkthroughs and architecture diagrams.
  * 📄 [`Yashaswini_Krishna_Pai_EWB_VPC_Peering.pdf`](docs/Yashaswini_Krishna_Pai_EWB_VPC_Peering.pdf)
* **`screenshots/`** — Raw AWS console captures and terminal verification outputs.
* **`evidence/`** — Raw test logs and command outputs.

---

## Quick Architecture Summary
* **VPC-A (`10.10.0.0/16`):** Houses public subnet `ewb-a-public` (`10.10.1.0/24`) with Bastion (`10.10.1.10`) and private subnet `ewb-a-private` (`10.10.2.0/24`) with App-A (`10.10.2.10`).
* **VPC-B (`10.20.0.0/16`):** Houses private subnet `ewb-b-private` (`10.20.1.0/24`) with App-B (`10.20.1.10`) (no internet gateway).
* **Peering Connection:** `pcx-0d971152031c2ca40` (`ewb-peering-a-to-b`) active between both VPCs.
* **Verification:** Confirmed via ICMP ping tests from the bastion showing **0% packet loss** across private IPs.
