# Elected Representatives & Government Management System (v2.0)

A normalized **Third Normal Form (3NF)** relational database system built in **Microsoft SQL Server (T-SQL)** to model, track, and validate Pakistan’s parliamentary and executive governance structure.

## Overview
This project bridges conceptual **Enhanced Entity-Relationship (EER)** design with a production-grade relational schema. It models the complete lifecycle of elected lawmakers across federal and provincial legislatures, their committee memberships, executive cabinet appointments, and the three-tier administrative hierarchy of government ministries.

## Key Architectural Features
* **17-Table 3NF Relational Schema:** Eliminates update, insertion, and deletion anomalies across political parties, representatives, constituencies, legislative terms, committees, and cabinet portfolios.
* **Disjoint EER Specialization Hierarchies (`1:1` Shared-PK Subtypes):**
  * **Representatives:** `Representative` $\rightarrow$ `MNA`, `MPA`, `Senator`
  * **Constituencies:** `Constituency` $\rightarrow$ `General_Seat`, `Reserved_Seat`
  * **Executive Roles:** `Executive_Appointment` $\rightarrow$ `Constitutional_Head` (President, Prime Minister, Governor, Chief Minister) vs. `Portfolio_Minister` (Federal/Provincial Ministers, Ministers of State, Advisors)
* **Resolved Many-to-Many (`M:N`) Relationships:**
  * Multi-cycle assembly tenures and seat statuses tracked via `Legislative_Term`.
  * Parliamentary committee assignments modeled via `Committee_Membership`.
* **Administrative Hierarchy:** Models the federal and provincial chain of command across `Ministry` $\rightarrow$ `Division` $\rightarrow$ `Department`.
* **Strict Data Integrity & Validation:** Enforces Pakistani CNIC (`XXXXX-XXXXXXX-X`) and mobile contact formatting via `CHECK` constraints, prevents simultaneous active dual-seat holdings via filtered unique indexes, and includes automated T-SQL validation (`V1–V12`) and negative constraint test suites (`T1–T10`).

## Tech Stack
* **Database Engine:** Microsoft SQL Server (T-SQL)
* **Modeling & Documentation:** Chen EER Notation, 3NF Relational Schema Diagrams, SQL Server Management Studio (SSMS)
