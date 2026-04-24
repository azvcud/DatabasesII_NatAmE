# Software Requirements Specification
## For NatAmE Multilevel Sales Management System

Version 0.8  
Prepared by Amir Zoleyt Vanegas Cárdenas with assistance from Claude  
Universidad Distrital Francisco José de Caldas — Facultad de Ingeniería  
April 2026

---

## Table of Contents

<!-- TOC -->
* [1. Introduction](#1-introduction)
    * [1.1 Document Purpose](#11-document-purpose)
    * [1.2 Product Scope](#12-product-scope)
    * [1.3 Definitions, Acronyms, and Abbreviations](#13-definitions-acronyms-and-abbreviations)
    * [1.4 References](#14-references)
    * [1.5 Document Overview](#15-document-overview)
* [2. Product Overview](#2-product-overview)
    * [2.1 Product Perspective](#21-product-perspective)
    * [2.2 Product Functions](#22-product-functions)
    * [2.3 Product Constraints](#23-product-constraints)
    * [2.4 User Characteristics](#24-user-characteristics)
    * [2.5 Assumptions and Dependencies](#25-assumptions-and-dependencies)
    * [2.6 Apportioning of Requirements](#26-apportioning-of-requirements)
* [3. Requirements](#3-requirements)
    * [3.1 External Interfaces](#31-external-interfaces)
    * [3.2 Functional](#32-functional)
    * [3.3 Quality of Service](#33-quality-of-service)
    * [3.4 Compliance](#34-compliance)
    * [3.5 Design and Implementation Constraints](#35-design-and-implementation-constraints)
* [4. Verification](#4-verification)
* [5. Appendixes](#5-appendixes)
<!-- TOC -->

## Revision History

| Date | List of changes | Version |
|------|----------------|---------|
| April 11, 2026 | - Initial draft based on case study<br>- Based on *Caso de Estudio: Ventas Multinivel NatAmE*<br>- Assistance provided by Gemini | 0.1 |
| April 13, 2026 | - Draft extended and refined based on case study<br>- Assistance provided by Claude Opus | 0.2 |
| April 14, 2026 | - Resolved gaps through developer Q&A session<br>- Incorporated *Taller 1* and *Taller 2* as extensions of the case study | 0.3 |
| April 16, 2026 | - Added REQ-FUNC-014 through REQ-FUNC-017 and REQ-AUD-001 to cover omitted functionality (product catalog, IVA, invoice generation, threshold configuration, audit trail)<br>- Revised REQ-FUNC-003 to remove restructuring logic not grounded in source<br>- Revised REQ-FUNC-010, REQ-FUNC-011, and REQ-FUNC-012 to remove unsupported early-closure rules and hardcoded thresholds<br>- Expanded security requirements (REQ-SEC-002, REQ-SEC-004)<br>- Rewrote 2.5 to reflect only source-grounded inferences<br>- Removed Appendices B and D (unsupported content)<br>- Renumbered remaining appendices<br>- Fixed 1.4 reference classification<br>- Consolidated 3.5 and 2.3<br>- Removed 3.6 | 0.4 |
| April 17, 2026 | - Resolved A-OPN-01 (period = calendar month): updated 1.3 and REQ-FUNC-012<br>- Resolved A-OPN-02 (thresholds defined by company): updated 2.5 and REQ-FUNC-017 rationale<br>- Removed A-OPN-03 (reclassified as A-INF-01): updated 2.1, 2.3, and REQ-FUNC-006<br>- Resolved A-OPN-04 (client impact and commission rule clarification): updated REQ-FUNC-003 and REQ-FUNC-011<br>- Resolved A-OPN-05 (director assignment and hierarchy structure): updated 1.3, 2.1, REQ-FUNC-001, and REQ-FUNC-006<br>- Resolved A-OPN-06 (IVA configuration per period): updated REQ-FUNC-015, REQ-FUNC-017, and 2.5<br>- Updated Appendix A note | 0.5 |
| April 20, 2026 | - Fixed four high-severity findings from requirements review<br>- Added Priority attribute to all requirements and Verification table<br>- Rewrote REQ-FUNC-010 to implement only single-step downgrade rule<br>- Updated Appendix A accordingly<br>- Extended REQ-FUNC-004 to include re-capture of unassigned clients<br>- Updated 2.2<br>- Added REQ-FUNC-018 (Payment Failure Handling)<br>- Updated REQ-FUNC-006 to ensure atomicity and added cross-reference to REQ-FUNC-018<br>- Added REQ-FUNC-018 to 2.6 and Verification table | 0.6 |
| April 20, 2026 | - Fixed five medium-severity and four low-severity findings<br>- Added "Period Average Rating" to 1.3 glossary<br>- Clarified period definition (non-overlapping, defined start and end dates) in 1.3 and REQ-FUNC-012<br>- Updated REQ-FUNC-009 to define average rating as arithmetic mean<br>- Aligned REQ-FUNC-010 with updated rating definition<br>- Updated REQ-FUNC-014 to specify Administrator role<br>- Updated REQ-FUNC-016 to define invoice delivery as downloadable PDF<br>- Removed outdated assumption references from REQ-FUNC-012 and REQ-FUNC-015<br>- Removed "should" from §3 and reworded REQ-FUNC-018<br>- Rewrote REQ-SEC-001 and REQ-SEC-003 for clarity and correctness<br>- Updated product scope version reference | 0.7 |
| April 20, 2026 | - Removed "Name" column from revision history table<br>- Renamed "Reason For Changes" column to "List of changes"<br>- Reformatted all change descriptions into bullet-point lists for clarity and consistency<br>- Standardized wording to avoid ambiguity and improve readability in Revision History and Definitions, Acronyms and Abbreviations  | 0.8 |

## 1. Introduction

This document specifies the software requirements for the NatAmE Multilevel Sales Management System, a web-based application backed by a relational database intended to support the core operations of the multilevel sales company NatAmE. It is organized as follows: Section 1 provides context and scope; Section 2 describes the product from a high-level perspective; Section 3 enumerates verifiable requirements; Section 4 outlines verification strategies; and Section 5 contains supporting appendixes.

### 1.1 Document Purpose

This SRS defines the functional and non-functional requirements for the NatAmE Multilevel Sales Management System. It is intended for use by software developers involved in the design, development, and validation of the system. The document specifies *what* the system must do and the constraints under which it must operate, without prescribing implementation details. It serves as the baseline for design, testing, and change management throughout the software development lifecycle.

### 1.2 Product Scope

The product is the **NatAmE Multilevel Sales Management System**. Its primary purpose is to digitalize the core operations of NatAmE, a multilevel sales company specializing in natural and environmentally friendly products. The system covers product and inventory catalog management, sales representative management, client registration, order processing (including IVA calculation and invoice generation), periodic performance classification of representatives, commission calculation, and the generation of operational statistics. The system operates across multiple countries and regions; in Colombia specifically, it supports the Caribbean, Pacific, Andean, Eastern Plains, and Amazonia regions, each maintaining its own product inventory. This SRS covers the complete system as described in the NatAmE case study and the associated workshop enunciados (Taller 1 – Security Administration and Taller 2 – Database Programming).

### 1.3 Definitions, Acronyms, and Abbreviations

| Term | Definition |
|------|------------|
| Administrator | A system-level role outside the sales hierarchy. Responsible for bootstrapping the first master representative, managing the period lifecycle, and configuring classification thresholds and commission rates per period. |
| Beginner | The lowest active classification level for a sales representative. |
| Category | A top-level grouping of products in a region's inventory (e.g., nutrition, beauty, home, personal care). |
| Client | A person registered in the system who can place orders and rate their representative. A client may simultaneously be registered as a sales representative (i.e., a single user may hold both roles). |
| Commission | A percentage of a representative's direct sales value for the period, determined by their classification level and configured by the administrator for that period. |
| COP | Colombian Peso — the currency used for all monetary values in this system. |
| Director | A sales representative designated by the administrator to lead a regional office. A director does not necessarily correspond to the root of any representative hierarchy tree within the region. |
| Downline | The set of representatives introduced by a given representative, either directly or transitively, in the hierarchy. Contrast with upline chain. |
| Invoice | A formal document issued upon payment of an order, listing the purchased products, unit prices, quantities, subtotal, IVA, and total amount in COP. |
| IVA | Impuesto al Valor Agregado — Colombian value-added tax applied to sales transactions. |
| Junior | The second classification level for a sales representative. |
| Master | The highest classification level for a sales representative. The only level authorized to register new representatives. |
| NatAmE | The multilevel sales company for which this system is developed. |
| Order | A transaction initiated by a client, comprising one or more products, subject to payment and cancellation. |
| Period | One calendar month. Each period has a defined start date (the first day of the calendar month) and a defined end date (the last day of the same calendar month). |
| Period Average Rating | The arithmetic mean of all integer ratings in the range [0, 5] submitted by clients for a given sales representative during a specific period. |
| PSE | Pago Seguro en Línea — an online bank transfer payment method available in Colombia and supported by the system. |
| Region | A geographic subdivision within a country in which NatAmE operates and maintains its own product inventory. |
| Representative / Sales Representative | A person registered in the system as part of the sales hierarchy, classified as Beginner, Junior, Senior, or Master, and responsible for capturing clients. A representative may simultaneously be a client of another representative. |
| Senior | The third classification level for a sales representative. |
| SRS | Software Requirements Specification — the present document. |
| Subcategory | A secondary grouping within a product category (e.g., within "home": laundry, floor cleaning, disinfectants). |
| UI | User Interface — the set of visual components through which users interact with the system. |
| Upline chain | The chain of representatives who introduced a given representative, recursively up to the root node of their hierarchy tree. Because a region may contain multiple independent hierarchy trees, the upline chain terminates at the root of the specific tree to which the representative belongs, not at a single regional root. Contrast with downline. |

### 1.4 References

| Title | Author / Owner | Version | Date | Type |
|-------|----------------|---------|------|------|
| Caso de Estudio: Ventas Multinivel NatAmE | Alba Consuelo Nieto — Universidad Distrital Francisco José de Caldas | 1 | — | Normative |
| Taller 1 – Administración de Seguridad | Alba Consuelo Nieto Lemus — Universidad Distrital Francisco José de Caldas | 1 | 2024 | Normative |
| Taller 2 – Programación en la Base de Datos | Alba Consuelo Nieto — Universidad Distrital Francisco José de Caldas | 1 | 2024 | Normative |
| Developer Q&A Session (Claude Opus-assisted) | — | — | April 2026 | Informative |

### 1.5 Document Overview

Section 1 introduces the document, its purpose, scope, terminology, and structure. Section 2 provides a product overview including its context, high-level functions, constraints, user characteristics, and assumptions. Section 3 details verifiable requirements grouped by external interfaces, functional behaviors, quality of service, compliance, and design constraints. Section 4 describes the verification strategy for each requirement. Section 5 contains supporting appendixes. All requirements use unique identifiers following the schema `REQ-[AREA]-[NNN]`. Changes to requirements are recorded in the Revision History table above.

---

## 2. Product Overview

### 2.1 Product Perspective

The NatAmE Multilevel Sales Management System is a new, standalone product built to digitalize the operations of NatAmE. It is not described as part of a larger pre-existing software ecosystem. The system must be implemented as a web application supported by a relational database. It integrates with external payment services (PSE and credit card processors). Within each region, NatAmE operates multiple independent representative hierarchy trees; each tree is rooted at a master sales representative, and there is no single regional root node. The regional director is a sales representative designated by the administrator to lead the regional office and is not necessarily the root of any hierarchy tree. Upon payment of an order, the order's sales value accumulates upward through the serving representative's upline chain, from the direct representative to the root of their hierarchy tree.

### 2.2 Product Functions

At a high level, the system shall provide the following major functional areas:

- **Administrator Bootstrapping:** A system administrator registers master representatives to initiate and maintain the hierarchy, designates sales representatives as regional directors, and configures classification thresholds, commission rates, and IVA rate for each period.
- **Representative Management:** Register, classify, and deactivate sales representatives. Only master-level representatives may register new representatives.
- **Client Management:** Register new clients; re-capture existing unassigned clients whose previous representative was deactivated; allow clients to change their assigned sales representative under defined rules.
- **Product and Inventory Catalog Management:** Manage product categories, subcategories, and products within each region's independent inventory.
- **Order Management:** Allow clients to create orders, add or remove products, calculate order totals including IVA, pay via PSE or credit card, cancel unpaid orders, and receive a generated invoice upon payment.
- **Performance Evaluation:** At the end of each period, assess each representative's accumulated direct sales value and average rating, then classify or reclassify them accordingly, using thresholds configured for the period.
- **Commission Calculation:** At the end of each period, compute each active representative's commission based on their classification level and own direct sales value for the period.
- **Sales Value Accumulation:** Upon each completed payment, propagate the order value upward through the upline chain.
- **Rating System:** Allow clients to rate their representative (0–5) after each completed (paid) order.
- **Representative Replacement:** Reassign when a client requests a change, following the priority rules defined in Appendix B.
- **Period Management:** Allow an administrator to open and close operating periods, triggering period-end classification and commission processes.
- **Statistics and Reporting:** Generate periodic reports including top-N representatives, regions ranked by sales volume, and the best-selling product.

### 2.3 Product Constraints

- The system must be implemented as a web application backed by a relational database management system, accessible through a standard web browser with no client-side installation required.
- All monetary values are denominated in Colombian Pesos (COP).
- The system must support PSE and credit card as the only payment methods for client orders.
- Each region must maintain its own independent product inventory; inventory is not shared across regions.
- Only a master-level representative may register new sales representatives.
- The system must enforce the multilevel rule whereby the sold value of each completed order accumulates transitively upward through the serving representative's upline chain, from the direct representative to the root of their hierarchy tree.
- The system must enforce exactly four active classification levels — Beginner, Junior, Senior, and Master — plus a deactivated state, with transitions governed by period-end evaluations using administrator-configured thresholds.
- A period is defined as one calendar month.
- Once registered, a client may place, pay, and cancel (unpaid) orders directly through the system.
- Ratings may only be submitted after an order has been paid; cancelled orders do not generate ratings.
- An order may only be cancelled while it is in a pending-payment state.

### 2.4 User Characteristics

| User Class | Description | Key Characteristics |
|------------|-------------|---------------------|
| **Administrator** | A system-level operator outside the sales hierarchy. | Registers master representatives; designates regional directors; manages period lifecycle; configures classification thresholds, commission rates, and IVA rate per period. Has no sales role. |
| **Client** | A registered person who purchases products. May simultaneously be a sales representative. | Places orders, rates representatives after payment, requests representative changes. |
| **Sales Representative (Beginner / Junior / Senior)** | A registered representative who captures clients. | Registers clients, accumulates sales value, receives ratings. May also act as a client. |
| **Master Representative** | The highest-level sales representative. | All capabilities of lower-level representatives, plus registering new representatives. |
| **Regional Director** | A sales representative designated by the administrator to lead a regional office. | Simultaneously holds a representative classification; no additional system permissions beyond those of their classification level. |

### 2.5 Assumptions and Dependencies

The assumptions below distinguish between items that can be reasonably **inferred** from the source documents (marked **Inferred**), items that have been **resolved** through stakeholder clarification (marked **Resolved**), and items that are **open** — where the source documents identify a concept or constraint without specifying the governing rules, and stakeholder clarification remains required (marked **Open**). Items marked as **Dependency** identify external systems on which the product depends.

> **Note on v0.4 open assumptions resolved or removed in v0.5:** A-OPN-01 (period duration) is now resolved as one calendar month. A-OPN-02 (threshold values) is resolved: the company defines specific values operationally; they are not specified in this document. A-OPN-03 (propagation scope) has been removed: the transitive upward interpretation stated in A-INF-01 is confirmed as correct. A-OPN-04 (deactivation consequences) is resolved: client behavior follows A-INF-02; the commission rule for deactivated representatives has been provided by NatAmE. A-OPN-05 (director appointment) is resolved: the administrator designates directors; regions support multiple independent hierarchy trees with no single regional root. A-OPN-06 (IVA rate) is resolved: the rate is not specified in this document and is configured by the administrator per period.

| # | Type | Description | Impact if Unresolved |
|---|------|-------------|----------------------|
| A-INF-01 | Inferred | When a representative acts as a client and places an order, the order value accumulates in the upline chain of the representative who served them as a client — not in the buyer's own upline chain as a representative. This is inferred from the case study's statement that "el valor vendido por cada representante se acumula al valor vendido del representante que lo introdujo," which credits the sale to the serving representative's hierarchy. | — |
| A-INF-02 | Inferred | A client whose assigned representative has been deactivated cannot place new orders until an active representative captures them. This is inferred from the case study's requirement that clients place orders through their assigned representative. | — |
| A-INF-03 | Inferred | The regional director holds a representative classification level (the case study explicitly states "cada regional tiene un director, que es también un representante de ventas"). The director role does not grant additional system permissions beyond those of their classification level. | Director-specific permission escalation could be inadvertently introduced. |
| A-OPN-01 | Resolved | A period corresponds to one calendar month. Each period begins on the first day of the month and ends on the last day of the same month. The administrator manages the period lifecycle (opening and closing periods). | — |
| A-OPN-02 | Resolved | The case study states these parameters are "definidos por la empresa en cada periodo." The company defines specific values operationally; those values are not specified in this document. The system must provide the mechanism for the administrator to configure them per period (REQ-FUNC-017). | — |
| A-OPN-03 | Resolved | (a) *Clients:* Clients of a deactivated representative lose their assigned representative and cannot place new orders until recaptured by an active representative (A-INF-02, applied in REQ-FUNC-003). (b) *Subordinate representatives:* NatAmE has stated: "Si un representante de ventas (Master) es desactivado, no recibirá ganancia alguna de los representantes que introdujo." A deactivated representative shall not receive any commission or accumulated sales credit derived from the sales activity of the representatives they introduced. This is reflected in REQ-FUNC-003 and REQ-FUNC-011. The structural treatment of subordinate representatives in the hierarchy after a deactivation (i.e., whether they are re-linked to the deactivated representative's upline) is not addressed by this stakeholder statement and remains an implementation decision outside the scope of this SRS. | — |
| A-OPN-04 | Resolved | The administrator designates an existing sales representative as the regional director. The director is not the root of any representative hierarchy tree. NatAmE operates multiple independent hierarchy trees per region; each tree is rooted at a sales representative of any active classification level (not necessarily Master). | — |
| A-OPN-05 | Resolved | The applicable IVA rate is not defined in this document. The system administrator must configure the IVA rate along with its effective dates in accordance with applicable law. The system will apply the configured rate to order total calculations and invoice generation. | — |
| D1 | Dependency | The system depends on external PSE and credit card payment gateways for processing client payments. | Order payment functionality would be unavailable if payment services are inaccessible. |

### 2.6 Apportioning of Requirements

The source documents do not define delivery phases. The table below groups requirements by functional area for planning purposes.

| Functional Area | Related Requirements |
|-----------------|----------------------|
| Administrator & Bootstrapping | REQ-FUNC-001 |
| Representative Management | REQ-FUNC-002, REQ-FUNC-003 |
| Client Management | REQ-FUNC-004, REQ-FUNC-009 |
| Product & Inventory Catalog | REQ-FUNC-014 |
| Order Management | REQ-FUNC-005, REQ-FUNC-006, REQ-FUNC-015, REQ-FUNC-016, REQ-FUNC-018 |
| Rating | REQ-FUNC-007 |
| Sales Accumulation | REQ-FUNC-006, REQ-FUNC-008 |
| Period Management | REQ-FUNC-012 |
| Threshold Configuration | REQ-FUNC-017 |
| Periodic Classification | REQ-FUNC-010 |
| Commission Calculation | REQ-FUNC-011 |
| Statistics & Reporting | REQ-FUNC-013 |
| Security | REQ-SEC-001, REQ-SEC-002, REQ-SEC-003, REQ-SEC-004 |
| Auditability | REQ-AUD-001 |

---

## 3. Requirements

Requirements follow the schema `REQ-[AREA]-[NNN]`. The keyword **shall** denotes a mandatory requirement. The keyword **may** denotes an optional capability. No other modal keywords are used to indicate obligation or priority; priority is expressed through the explicit Priority attribute on each requirement.

### 3.1 External Interfaces

#### 3.1.1 User Interfaces

The system shall provide a web-based user interface accessible from a standard web browser. The UI shall expose distinct flows for: client registration, order creation and management, representative registration, period management, classification threshold configuration, periodic classification review, commission reporting, representative rating, representative change requests, and statistics dashboards. No specific UI style guide, accessibility standard, or visual design is prescribed by the source documents.

#### 3.1.2 Hardware Interfaces

No specific hardware interfaces are defined in the source documents.

#### 3.1.3 Software Interfaces

- **PSE Payment Gateway:** The system shall integrate with the PSE online payment service to process bank-transfer payments for client orders.
- **Credit Card Payment Gateway:** The system shall integrate with a credit card payment processor to handle card-based payments for client orders.

No specific API versions, protocols, or providers are identified beyond the payment method names.

### 3.2 Functional

---

- **ID:** REQ-FUNC-001
- **Priority:** High
- **Title:** Administrator Actions — Master Representative Registration and Director Designation
- **Statement:** The system shall allow the administrator to: (a) register master-level sales representatives, providing the same data fields required for standard representative registration (see REQ-FUNC-002), with no "introduced by" reference required for these records; (b) designate any existing active sales representative as the regional director of a specified region. A region may have at most one active director at a time. Designating a new director for a region replaces the previous director designation without deactivating the representative who previously held the role.
- **Rationale:** At least one master representative must exist before any other representative can be registered. The director role is conferred by the administrator, not acquired through the sales hierarchy. These are the two exclusive administrator actions in the representative management domain.
- **Acceptance Criteria:** The administrator can create a master representative record without an introducer; the resulting representative can subsequently register other representatives. The administrator can assign a director to any region; the assigned representative appears as director of that region. Attempting either action without administrator credentials is rejected.
- **Verification Method:** Test

---

- **ID:** REQ-FUNC-002
- **Priority:** High
- **Title:** Sales Representative Registration
- **Statement:** The system shall allow a master-level sales representative to register a new sales representative by providing the following mandatory data: full name, national identification number, email address, gender, date of birth, contract start date, contact phone number, home address, assigned region, and the identifier of the representative who introduced them. The new representative is assigned the Beginner classification by default upon registration.
- **Rationale:** Representatives must be formally onboarded before operating in the system. Only master representatives are authorized to perform this action.
- **Acceptance Criteria:** A master representative submits the complete form; the record is persisted and the new representative can log in. Attempting registration without master-level credentials is rejected. The new representative's initial level is Beginner.
- **Verification Method:** Test

---

- **ID:** REQ-FUNC-003
- **Priority:** High
- **Title:** Representative Deactivation and Its Consequences
- **Statement:** The system shall deactivate a sales representative who fails to meet the minimum Beginner thresholds at period-end evaluation (see REQ-FUNC-010). Upon deactivation, the system shall: (a) mark the representative as inactive, preventing them from performing any representative actions; (b) leave clients of the deactivated representative without an assigned representative, blocking them from placing new orders until recaptured by an active representative (see A-INF-02); (c) notify affected clients that their representative has been deactivated; (d) ensure that the deactivated representative does not receive any commission or accumulated sales credit from the sales activity of the representatives they introduced, for the period in which the deactivation occurred and for any subsequent period while they remain deactivated.
- **Rationale:** The system must enforce the consequence of failing minimum performance thresholds. Clients of a deactivated representative cannot place new orders and must be informed. Per NatAmE's business rule ("Si un representante de ventas (Master) es desactivado, no recibirá ganancia alguna de los representantes que introdujo"), a deactivated representative derives no financial benefit from their downline's activity. The structural re-linking of subordinate representatives in the hierarchy is an implementation decision outside the scope of this SRS.
- **Acceptance Criteria:** After period-end processing that triggers deactivation, the representative's status is inactive. Clients of the deactivated representative are blocked from creating new orders and receive a notification. No upward sales accumulation from the deactivated representative's downline is credited to the deactivated representative (see also REQ-FUNC-006 and REQ-FUNC-011).
- **Verification Method:** Test

---

- **ID:** REQ-FUNC-004
- **Priority:** High
- **Title:** Client Registration and Re-capture by Sales Representative
- **Statement:** The system shall allow any active sales representative to register a client in two scenarios: (a) *New client:* the representative provides the following mandatory data for a person not yet in the system: national identification number, full name, address, city, phone number, email address, and the identifier of the representative who captured them; (b) *Re-capture of unassigned client:* when a client exists in the system but has no currently assigned representative (as a result of their previous representative's deactivation per REQ-FUNC-003), the representative provides the client's national identification number, and the system associates the client with that representative, reactivating the client's ability to place new orders. In both scenarios, the client is then linked to the representative as their assigned representative. The system shall distinguish the two scenarios based on whether the provided identification number already exists in the system.
- **Rationale:** Clients must be registered by the representative who acquired them before they can access the system independently. When a representative is deactivated, their clients lose assignment (REQ-FUNC-003) and require re-capture to resume purchasing. Per stakeholder clarification, the client is responsible for contacting a sales representative to initiate re-capture; no automated re-assignment is provided by the system.
- **Acceptance Criteria:** An active representative submitting a new identification number creates a new client record linked to that representative; the client can subsequently log in and place orders. An active representative submitting an identification number that matches an existing unassigned client links that client to themselves; the client can subsequently place new orders. Attempting to register a client whose identification number already exists and who is currently assigned to an active representative is rejected. Attempting registration by an inactive representative is rejected.
- **Verification Method:** Test

---

- **ID:** REQ-FUNC-005
- **Priority:** High
- **Title:** Client Order Management
- **Statement:** The system shall allow a registered client with an assigned active representative to: (a) create a new order, (b) add products to a pending order from the inventory of their assigned representative's region, (c) remove products from a pending order, (d) pay for an order using PSE or credit card, and (e) cancel an order that has not yet been paid. A client without an active assigned representative shall not be permitted to create new orders.
- **Rationale:** Clients must manage their purchases autonomously. Cancellation is restricted to unpaid orders; paid orders are final.
- **Acceptance Criteria:** A logged-in client with an active representative can create, modify, pay, and cancel (pre-payment) orders. Payment is processed via the selected external gateway. A paid order cannot be cancelled. A client without an assigned active representative is blocked from creating orders. When payment fails or cannot be confirmed, the order remains in pending-payment state, no sales accumulation occurs, and the client is notified of the outcome (see REQ-FUNC-018).
- **Verification Method:** Test

---

- **ID:** REQ-FUNC-006
- **Priority:** High
- **Title:** Order Payment and Sales Value Recording
- **Statement:** Upon confirmed successful payment of an order, the system shall atomically: (a) record the order as paid; (b) add the order value (before IVA) to the direct sales accumulator of the client's assigned representative for the current period; (c) propagate the same order value transitively upward through the upline chain, adding it to the periodic accumulator of every upline representative up to the root of their hierarchy tree. No upward accumulation shall be credited to any representative who is in a deactivated state at the time of propagation (see REQ-FUNC-003). Operations (a), (b), and (c) shall constitute a single atomic transaction: if any of them cannot be completed, none of them shall be applied and the order shall remain in pending-payment state. For payment gateway failure and timeout scenarios, see REQ-FUNC-018.
- **Rationale:** Sales value must be recorded both for the direct representative and for all upline representatives in the hierarchy, consistent with NatAmE's multilevel accumulation model (A-INF-01, confirmed). Deactivated representatives shall not benefit from their downline's activity per NatAmE's business rule. Atomicity is required to prevent the system from reaching an inconsistent state in which an order is partially recorded.
- **Acceptance Criteria:** After confirmed payment, the direct representative's accumulator increases by the order value (before IVA). Every active upline representative's accumulator also increases by the same order value. The propagation is transitive and terminates at the root of the hierarchy tree. Deactivated representatives in the upline chain receive no credit. If a failure occurs at any step, the system rolls back all changes from that transaction and the order status remains pending-payment.
- **Verification Method:** Test

---

- **ID:** REQ-FUNC-007
- **Priority:** High
- **Title:** Representative Rating per Paid Order
- **Statement:** The system shall allow a client to submit a single integer rating between 0 and 5 (inclusive) for their assigned sales representative after each paid order. A rating interface shall not be presented for unpaid or cancelled orders.
- **Rationale:** Ratings feed into the periodic classification process and are only meaningful for completed transactions.
- **Acceptance Criteria:** After an order is paid, the client is offered the option to rate their representative. The rating is stored and linked to the order and representative. Ratings outside 0–5 are rejected. No rating interface is presented for cancelled or unpaid orders.
- **Verification Method:** Test

---

- **ID:** REQ-FUNC-008
- **Priority:** High
- **Title:** Sales Value Accumulation for Representative Acting as Client
- **Statement:** When a sales representative places an order in their capacity as a client, the order value shall accumulate in the upline chain of the representative who served them as a client — not in the buyer's own upline chain as a representative.
- **Rationale:** The credit for a sale belongs to the representative who managed the transaction, regardless of whether the buyer also holds a representative role.
- **Acceptance Criteria:** An order placed by a person who holds both client and representative roles is credited exclusively to the serving representative's upline chain. The buyer's own representative accumulator and upline chain are unaffected by this transaction.
- **Verification Method:** Test

---

- **ID:** REQ-FUNC-009
- **Priority:** Medium
- **Title:** Client-Initiated Representative Change
- **Statement:** The system shall allow a client to request a change of assigned sales representative. The system shall search for a replacement using the following priority order: (1) a representative of the same classification level, the same region, and a period average rating for the current period equal to or higher than the current representative's period average rating for the current period; (2) a representative of the same classification level, any region, and a period average rating for the current period equal to or higher than the current representative's period average rating for the current period; (3) a representative of any classification level, any region, and a period average rating for the current period equal to or higher than the current representative's period average rating for the current period. If no qualifying representative is found under any of the three criteria, the client's assignment remains unchanged and the client is notified that no replacement is available.
- **Rationale:** Clients must have recourse when dissatisfied with their representative, but only to a representative of at least equivalent quality as measured in the current period.
- **Acceptance Criteria:** The system correctly applies the three-step search in order, comparing period average ratings for the current period. When a replacement is found at any step, the client is reassigned. When no replacement is found at any step, the assignment does not change and the client is informed.
- **Verification Method:** Test

---

- **ID:** REQ-FUNC-010
- **Priority:** High
- **Title:** Periodic Representative Classification
- **Statement:** At the end of each period, the system shall evaluate every active representative's accumulated direct sales value and period average rating for that period and apply the following classification logic: (a) if the representative meets the minimum thresholds (minimum sales value and minimum average rating, as configured by the administrator for the current period via REQ-FUNC-017) for their current classification level, their classification level remains unchanged; (b) if the representative does not meet the minimum thresholds for their current classification level, they are downgraded by exactly one classification level (Master → Senior, Senior → Junior, Junior → Beginner); (c) if the representative's current classification level is Beginner and they do not meet the Beginner minimum thresholds, they are deactivated, triggering REQ-FUNC-003. The system shall produce a summary report listing, for each representative: their previous level, new level, period direct sales value, period average rating, subordinate representatives and their respective sales accumulators. The procedure shall be executable for all representatives in a specified region, or for all active representatives company-wide.
- **Rationale:** Classification governs commission rates and operating privileges. The process must be systematic, configurable, and auditable. Only downward classification changes are triggered by period-end evaluation; a representative who meets their current level's thresholds retains that level regardless of whether they would qualify for a higher level. The procedure must be executable at both regional and company scope as required by Taller 2.
- **Acceptance Criteria:** After period-end processing: a representative who meets their current level's thresholds retains that level. A representative who does not meet their current level's thresholds is downgraded by exactly one level (not more). A Beginner representative who does not meet Beginner thresholds is deactivated. The summary report is generated and accessible. Threshold comparisons use the values configured for the current period, and the period average rating is computed as the arithmetic mean of all ratings received during that period. The procedure executes correctly when scoped to a single region or to all regions.
- **Verification Method:** Test

---

- **ID:** REQ-FUNC-011
- **Priority:** High
- **Title:** Periodic Commission Calculation
- **Statement:** After period-end classification (REQ-FUNC-010), the system shall calculate the commission for each active representative by applying the commission percentage associated with their newly assigned classification level (as configured by the administrator for the current period via REQ-FUNC-017) to their own direct sales value for the period. Representatives who have been deactivated during or at the end of the period shall receive no commission, including no commission derived from the sales of the representatives they introduced. The result shall be available in a commission report listing representative identity, classification level, direct sales value, commission percentage, and commission amount in COP. The procedure shall be executable for all representatives in a specified region, or for all active representatives company-wide.
- **Rationale:** Commission computation must reflect the post-classification level and apply only to the representative's own direct sales, not to accumulated values from subordinates. Deactivated representatives receive no commission per NatAmE's business rule. The procedure must be executable at both regional and company scope as required by Taller 2.
- **Acceptance Criteria:** Commission amounts are computed for all active representatives immediately after classification. Values satisfy the formula: commission amount = direct sales value × commission percentage configured for the period. Deactivated representatives appear in the report with zero commission. The report is accessible to authorized users. The procedure executes correctly when scoped to a single region or to all regions.
- **Verification Method:** Test

---

- **ID:** REQ-FUNC-012
- **Priority:** High
- **Title:** Period Management
- **Statement:** The system shall support the concept of operating periods used to scope sales accumulation, representative ratings, classification, and commission calculation. Each period corresponds to one calendar month and has a defined start date and a defined end date. Periods shall not overlap: the system shall permit opening a new period only after the current period has been closed. The administrator shall be able to open a new period and close the current period. Closing the current period shall trigger the periodic classification process (REQ-FUNC-010) and the commission calculation process (REQ-FUNC-011). Once a period is closed, its data (accumulators, ratings, classification results, and commission values) shall be immutable.
- **Rationale:** The business requires periodic evaluation of representative performance and commission payouts. The period lifecycle must be administrator-controlled, and period data must be preserved for auditing and statistics. Non-overlapping periods ensure that each order, rating, and accumulator value belongs unambiguously to exactly one period.
- **Acceptance Criteria:** The administrator can open a new period and close the current period through the system. The system rejects an attempt to open a new period while the current period is still open. Each period is correctly identified by its calendar month, start date, and end date. Closing a period correctly triggers classification and commission processes for all active representatives. Period-level data is correctly scoped to the period in which it was generated and cannot be modified after period closure.
- **Verification Method:** Test

---

- **ID:** REQ-FUNC-013
- **Priority:** Medium
- **Title:** Periodic Statistics Generation
- **Statement:** The system shall generate the following statistics for each completed period: (a) a ranked list of the top-N sales representatives by direct sales value, where N is a value specified by the user at the time of the query; (b) a ranked list of all regions by total sales value; (c) the product with the highest total sales volume for the period.
- **Rationale:** Management requires periodic visibility into performance across representatives, regions, and products.
- **Acceptance Criteria:** Statistics are available for any completed period. The top-N list is correctly ranked by direct sales value and reflects the user-specified N. Regional and product rankings are accurate against order records for the period.
- **Verification Method:** Test

---

- **ID:** REQ-FUNC-014
- **Priority:** High
- **Title:** Product and Inventory Catalog Management
- **Statement:** The system shall allow the administrator to manage the product catalog for each region independently. This includes: (a) creating, editing, and deactivating product categories; (b) creating, editing, and deactivating subcategories within a category; (c) adding, editing, and deactivating individual products within a subcategory. Each product shall belong to exactly one subcategory, which belongs to exactly one category, within a specific regional inventory. Regional inventories shall not be shared across regions.
- **Rationale:** The case study establishes that each region maintains its own product inventory organized by categories and subcategories. Without catalog management, orders cannot reference products. The administrator is the designated user class for catalog management.
- **Acceptance Criteria:** The administrator can create, edit, and deactivate categories, subcategories, and products. A product added to one region's inventory is not visible in another region's inventory. Products appear correctly in the order creation flow for clients whose representative belongs to that region. Attempts to perform catalog management actions by any role other than the administrator are rejected.
- **Verification Method:** Test

---

- **ID:** REQ-FUNC-015
- **Priority:** High
- **Title:** Order Totalization with IVA
- **Statement:** When a client reviews or proceeds to pay an order, the system shall calculate and display the order total including: (a) the subtotal (sum of product prices multiplied by quantities); (b) the applicable IVA amount, computed using the IVA rate configured by the administrator for the current period (see REQ-FUNC-017); (c) the final total (subtotal + IVA). The IVA rate is not specified in this document; it is configured per period by the administrator.
- **Rationale:** Taller 2 explicitly requires the cart to be totalized including IVA calculation. Colombian tax law requires IVA to be applied to sales transactions.
- **Acceptance Criteria:** Before payment, the client sees a correctly computed subtotal, IVA amount, and final total. The IVA amount equals the subtotal multiplied by the IVA rate configured for the current period. Changes to cart contents cause the totals to recalculate.
- **Verification Method:** Test

---

- **ID:** REQ-FUNC-016
- **Priority:** Medium
- **Title:** Invoice Generation upon Payment
- **Statement:** Upon successful payment of an order, the system shall generate a sales invoice in PDF format and make it available to the client as a downloadable file. The invoice shall include: order identifier, client name and identification number, date and time of payment, list of products purchased with unit price and quantity for each, order subtotal (before IVA), IVA rate and IVA amount, and total amount paid in COP.
- **Rationale:** Taller 2 explicitly requires the generation of a sales invoice as part of the payment workflow. This is also a standard legal requirement for commercial transactions in Colombia.
- **Acceptance Criteria:** After a successful payment, the system generates a PDF invoice containing all required fields computed correctly. The PDF is immediately available to the client as a downloadable file. The same PDF invoice is accessible for subsequent retrieval by the client and by authorized internal roles. A client who did not download the invoice at payment time can retrieve it from their order history.
- **Verification Method:** Test

---

- **ID:** REQ-FUNC-017
- **Priority:** High
- **Title:** Administrator Configuration of Period Parameters
- **Statement:** The system shall allow the administrator to configure, for each period before it is closed, the following parameters: (a) the minimum direct sales value threshold for each classification level (Beginner, Junior, Senior, Master); (b) the minimum average rating threshold for each classification level; (c) the commission percentage associated with each classification level; (d) the IVA rate to be applied to all order totals within the period. These configured values shall be stored per period and used exclusively by REQ-FUNC-010, REQ-FUNC-011, REQ-FUNC-015, and REQ-FUNC-016 for that period. The specific values for any of these parameters are not prescribed by this document; they are defined by the company for each period.
- **Rationale:** The case study explicitly states that thresholds are "definidos por la empresa en cada periodo." The IVA rate is similarly an operational decision. The system must provide the configuration mechanism; the actual values are supplied by the company each period.
- **Acceptance Criteria:** The administrator can set all threshold, commission, and IVA rate parameters for the current period before closing it. REQ-FUNC-010, REQ-FUNC-011, REQ-FUNC-015, and REQ-FUNC-016 use only the values configured for the period being processed. Values from a previous period do not carry over unless explicitly re-entered by the administrator.
- **Verification Method:** Test

---

- **ID:** REQ-FUNC-018
- **Priority:** High
- **Title:** Payment Failure Handling
- **Statement:** The system shall handle all non-successful payment outcomes in a way that prevents an inconsistent system state. Specifically:
  (a) *Gateway-reported failure:* If the payment gateway returns an explicit failure response (e.g., declined card, insufficient funds, rejected transfer), the system shall leave the order in pending-payment state, shall not apply any sales accumulation, and shall display a descriptive failure message to the client.
  (b) *Gateway unreachable or timeout:* If the payment gateway does not respond within a defined timeout period, the system shall treat the outcome as unconfirmed, leave the order in pending-payment state, shall not apply any sales accumulation, and shall notify the client that the payment outcome is unknown and that they must verify their payment status before retrying.
  (c) *Ambiguous or partial response:* If the gateway response is malformed, incomplete, or cannot be interpreted as a definitive success or failure, the system shall treat the outcome as unconfirmed and apply the same behaviour as (b).
  In all cases, the system shall not record an order as paid unless it has received an explicit, unambiguous success confirmation from the payment gateway. The atomicity requirement in REQ-FUNC-006 ensures that payment recording and sales accumulation are never applied partially.
- **Rationale:** A payment interaction that is interrupted, times out, or fails must not leave the system with an order recorded as paid but without corresponding sales accumulation, or with accumulation applied but the order unpaid. These inconsistent states would corrupt period accumulators, classification, and commission calculations. The client must also be informed of any non-successful outcome so they can take appropriate action.
- **Acceptance Criteria:** When the payment gateway returns an explicit failure, the order status is pending-payment, no accumulator values change, and the client receives a failure notification. When the gateway is unreachable or the request times out, the order status is pending-payment, no accumulator values change, and the client receives an unconfirmed-outcome notification. When the gateway returns a malformed or ambiguous response, the system behaves identically to the timeout case. Under no circumstance does the system record an order as paid without an explicit gateway success confirmation. An order left in pending-payment state after a failed attempt remains cancellable by the client.
- **Verification Method:** Test

---

### 3.3 Quality of Service

#### 3.3.1 Performance

No specific performance targets are defined in the source documents.

#### 3.3.2 Security

- **REQ-SEC-001** *(Priority: High)***:** The system shall enforce authentication for all user roles (administrator, clients, sales representatives) before granting access to any function provided by the database.

- **REQ-SEC-002** *(Priority: High)***:** The system shall enforce role-based access control aligned with the user classes defined in §2.4. The following permissions shall apply:
  - **Administrator:** Open and close periods; configure period parameters (thresholds, commission rates, IVA rate) per period (REQ-FUNC-017); register master representatives (REQ-FUNC-001); designate regional directors (REQ-FUNC-001); manage the product and inventory catalog (REQ-FUNC-014); view all statistics and reports.
  - **Master Representative:** Register new sales representatives (REQ-FUNC-002); perform all actions available to lower-level representatives.
  - **All active representatives (Beginner / Junior / Senior / Master):** Register clients (REQ-FUNC-004); view their own sales data, ratings, and downline information.
  - **Client:** Create and manage their own orders (REQ-FUNC-005); rate their assigned representative (REQ-FUNC-007); request a representative change (REQ-FUNC-009); view their own order history and invoices (REQ-FUNC-016).
  - No role shall access data belonging to other roles beyond what is explicitly enumerated above.

- **REQ-SEC-003** *(Priority: High)***:** The system shall process all client payment transactions exclusively through the integrated external payment gateways (PSE, credit card) and shall not store raw payment credentials.

- **REQ-SEC-004** *(Priority: High)***:** The system shall enforce access control at the database object level. Each application role shall be granted only the database privileges (on tables, views, sequences, and stored procedures) required to perform its permitted actions. The application shall propagate database-level security violation errors to the user interface with a descriptive message, without exposing internal system details.

#### 3.3.3 Reliability

No specific reliability metrics are defined in the source documents.

#### 3.3.4 Availability

No specific availability targets are defined in the source documents.

#### 3.3.5 Auditability

- **REQ-AUD-001** *(Priority: Medium)***:** The system shall maintain an audit log recording all changes to the following sensitive data: (a) representative ratings; (b) representative periodic sales accumulators; (c) representative commission values; (d) representative classification level changes. Each audit record shall capture the affected entity identifier, the previous value, the new value, the timestamp of the change, and the actor or process that initiated the change. Audit records shall be immutable once written and accessible only to the administrator role.
- **Rationale:** Taller 2 explicitly requires auditing of changes to sensitive data, including representative ratings, sales accumulators, and commission values.
- **Verification Method:** Inspection and Test.

### 3.4 Compliance

No specific regulatory, legal, or contractual compliance requirements beyond Colombian IVA applicability (addressed in REQ-FUNC-015 and REQ-FUNC-016) are identified in the source documents.

### 3.5 Design and Implementation Constraints

The following constraints are derived directly from the source documents and are binding on the implementation. They are recorded here as constraints, not as design decisions.

- The system shall be implemented as a web application with a three-layer architecture (presentation, business logic, data), as required by Taller 1.
- The data layer shall use a relational database management system. The database's native security module shall be used to enforce user, role, and privilege management; application-level security tables are not an acceptable substitute for the database's built-in access control, as specified in Taller 1.
- The application shall handle exceptions arising from database-level security violations and surface meaningful error messages to the user interface, as required by Taller 1.
- Business logic that requires transactional integrity, concurrency control, and auditability shall be implemented using stored procedures, functions, and triggers in the database's procedural language, as required by Taller 2.
- All stored procedures and functions shall be packaged and documented, as required by Taller 2.

---

## 4. Verification

| Requirement ID | Priority | Verification Method | Test / Artifact | Status | Evidence |
|----------------|----------|---------------------|-----------------|--------|----------|
| REQ-FUNC-001 | High | Test | — | Pending | — |
| REQ-FUNC-002 | High | Test | — | Pending | — |
| REQ-FUNC-003 | High | Test | — | Pending | — |
| REQ-FUNC-004 | High | Test | — | Pending | — |
| REQ-FUNC-005 | High | Test | — | Pending | — |
| REQ-FUNC-006 | High | Test | — | Pending | — |
| REQ-FUNC-007 | High | Test | — | Pending | — |
| REQ-FUNC-008 | High | Test | — | Pending | — |
| REQ-FUNC-009 | Medium | Test | — | Pending | — |
| REQ-FUNC-010 | High | Test | — | Pending | — |
| REQ-FUNC-011 | High | Test | — | Pending | — |
| REQ-FUNC-012 | High | Test | — | Pending | — |
| REQ-FUNC-013 | Medium | Test | — | Pending | — |
| REQ-FUNC-014 | High | Test | — | Pending | — |
| REQ-FUNC-015 | High | Test | — | Pending | — |
| REQ-FUNC-016 | Medium | Test | — | Pending | — |
| REQ-FUNC-017 | High | Test | — | Pending | — |
| REQ-FUNC-018 | High | Test | — | Pending | — |
| REQ-SEC-001 | High | Test | — | Pending | — |
| REQ-SEC-002 | High | Test | — | Pending | — |
| REQ-SEC-003 | High | Inspection | — | Pending | — |
| REQ-SEC-004 | High | Inspection and Test | — | Pending | — |
| REQ-AUD-001 | Medium | Inspection and Test | — | Pending | — |

---

## 5. Appendixes

### Appendix A: Classification and Commission Structure

The table below defines the **structure** of the classification levels and their associated parameters. **No specific values are provided in this document.** All threshold and commission values shall be configured by the administrator per period as required by REQ-FUNC-017, consistent with the case study's statement that these parameters are "definidos por la empresa en cada periodo."

| Level | Min. Direct Sales Value (COP / period) | Min. Average Rating | Commission Rate |
|-------|----------------------------------------|---------------------|-----------------|
| Beginner | *Configured per period* | *Configured per period* | *Configured per period* |
| Junior | *Configured per period* | *Configured per period* | *Configured per period* |
| Senior | *Configured per period* | *Configured per period* | *Configured per period* |
| Master | *Configured per period* | *Configured per period* | *Configured per period* |
| Deactivated | Below Beginner minimum sales value **or** below Beginner minimum average rating | — | None |

The system shall enforce that the minimum sales value and minimum average rating thresholds increase monotonically from Beginner to Master, and that commission rates increase monotonically from Beginner to Master. Classification changes are governed by Rule (ii) as defined in REQ-FUNC-010: a representative who does not meet the minimum thresholds for their current level is downgraded by exactly one level; a Beginner who does not meet Beginner thresholds is deactivated. A representative who meets their current level's thresholds retains that level; no automatic promotion to a higher level occurs through the period-end evaluation process.

> **Note:** Appendices B (Best Representative Selection Criterion) and D (Period Lifecycle Rules) from version 0.3 have been removed. Those appendices contained rules not present in any source document. A-OPN-04 (deactivation consequences) and A-OPN-01 (period duration) have been resolved in version 0.5 and are documented in §2.5.

---

### Appendix B: Representative Change Search Priority

Used in REQ-FUNC-009. The search stops at the first step that yields a qualifying candidate. This priority order is derived directly from the case study.

| Priority | Criteria |
|----------|----------|
| 1 | Same classification level **and** same region, with average rating ≥ current representative's average rating |
| 2 | Same classification level, **any** region, with average rating ≥ current representative's average rating |
| 3 | Any classification level, **any** region, with average rating ≥ current representative's average rating |
| — | No match found → client remains with current representative; client is notified that no replacement is available |

---

### Appendix C: Regions in Colombia

Each region maintains its own independent product inventory. Derived directly from the case study.

| Region (English) | Region (Spanish) |
|------------------|-----------------|
| Caribbean Region | Región Caribe |
| Pacific Region | Región Pacífica |
| Andean Region | Región Andina |
| Eastern Plains | Llanos Orientales |
| Amazonia | Amazonía |
