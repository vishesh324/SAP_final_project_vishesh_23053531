# 📦 Procure-to-Pay (P2P) – Full Purchasing Cycle in SAP MM

> **SAP BTP Academic Project** | B. Tech CSE | KIIT University
>
> A complete end-to-end documentation of the Procure-to-Pay (P2P) cycle within the SAP Materials Management (SAP MM) module, submitted as part of the SAP Business Technology Platform (BTP) academic curriculum. The cycle spans from the moment an organization identifies a need for goods or services to the point where the supplier is paid and the transaction is fully recorded in the accounting system.

---

## 👤 Author Details

| Field | Details |
|-------|---------|
| Name | Vishesh |
| Roll Number | 23053531 |
| Program | SAP BTP Developer |
| Branch | B. Tech CSE |
| Batch | 2023 – 2027 |
| Submission Date | 19th April 2026 |

---

## 📄 About This Project

This project documents the **Procure-to-Pay (P2P)** business process as implemented in **SAP MM/FI** modules. In modern organizations, procurement functions must be well-coordinated, as purchasing decisions have a direct impact on cash flow, inventory management, production processes, and supplier relationships.

**The core problem this project addresses:**
Without a structured system, purchase requests get lost in email chains, invoices arrive that do not match what was ordered, and payments are delayed because approvals were never properly tracked. This leads to strained vendor relationships, unreliable inventory records, and a finance team that struggles to close accounts at month end.

SAP MM integrates all these interconnected activities into a single streamlined system — where every step is systematically recorded, every document is linked to the previous one, and the financial impact of each transaction is captured automatically in real time.

---

## 🔄 P2P Process Flow

```
                    PROCURE-TO-PAY (P2P) CYCLE

[ME51N]  Purchase Requisition  ← Internal request raised by department
           ↓  Auto Trigger
[ME54N]  PR Approval           ← Single-level or multi-level release
           ↓  Auto Trigger
[ME41]   Request for Quotation ← Sent to minimum 3 vendors
           ↓  Auto Trigger
[ME21N]  Purchase Order        ← Legal document sent to selected vendor
           ↓  Auto Trigger
[MIGO]   Goods Receipt         ← Movement Type 101, stock updated
           ↓  Auto Trigger
[MIRO]   Invoice Verification  ← 3-Way Match: PO × GR × Invoice
           ↓  Auto Trigger
[F110]   Automatic Payment Run ← Vendor account cleared
           ↓
✅  Cycle Complete – Vendor Paid & Cleared in SAP
```

---

## 📋 Report Structure

| Section | Title |
|---------|-------|
| 1 | Title & Introduction |
| 2 | Problem Statement |
| 3 | Role of SAP MM in Automating P2P |
| 4 | Step-by-Step P2P Process (with Screenshots) |
| 5 | Tech Stack |
| 6 | Unique Points |
| 7 | Future Improvements |
| 8 | Conclusion |

---

## 🔧 SAP Transactions Covered

| Step | T-Code | Description |
|------|--------|-------------|
| 1 | `ME51N` | Create Purchase Requisition |
| 2 | `ME54N` | Approve / Release Purchase Requisition |
| 3 | `ME41` | Create Request for Quotation |
| 4 | `ME47` | Maintain Quotation from Vendor |
| 5 | `ME49` | Price Comparison List |
| 6 | `ME21N` | Create Purchase Order |
| 7 | `MIGO` | Post Goods Receipt (Movement Type 101) |
| 8 | `MIRO` | Vendor Invoice Verification (3-Way Match) |
| 9 | `F110` | Automatic Payment Run |
| 10 | `F-53` | Manual Payment |
| 11 | `FBL1N` | View Vendor Line Items & Payment Status |

---

## 💾 Tech Stack

| Component | Role |
|-----------|------|
| SAP ECC 6.0 / S/4HANA | Core ERP platform running the entire P2P workflow |
| SAP MM | Primary module — from PR creation to invoice verification |
| SAP FI | Automatic financial postings at GR, Invoice, and Payment stages |
| SAP GUI | Desktop interface for executing all transactions |
| SAP BTP | Extends ERP with custom workflows and real-time dashboards |

---

## 📁 Repository Contents

```
SAP_final_project_vishesh-23053531/
├── README.md                                  ← You are here
├── sap_btp_p2p.zip                            ← Project source files
└── SAP_final_project_vishesh-23053531_.pdf    ← Full Project Report
```

---

## 🔑 Key Concepts Demonstrated

- **Three-Way Match** — PO × Goods Receipt × Invoice reconciliation that blocks incorrect payments at system level
- **Document Flow** — Every document links back to the previous one: Payment → Invoice → GR → PO → PR
- **Release Strategy** — SAP-enforced approval workflows based on order value and material type; low-value orders use single-level, high-value use multi-level
- **Real-Time FI Integration** — GR/IR entry at Goods Receipt, vendor liability at Invoice Verification, clearing entry at Payment — all automatic
- **Automated Payment** — F110 selects all due invoices and processes bulk payment per agreed terms; open items cleared instantly
- **Types of Purchase Orders** — Standard PO, Subcontracting PO, Consignment PO, and Stock Transfer PO all covered

---

## ⚠️ Real Challenges Documented

- Incomplete vendor master configuration caused errors during Purchase Order creation
- GR/IR account imbalances appeared at period end when goods were received but invoices were not yet posted
- These are live SAP environment issues, not textbook scenarios

---

## 🚀 Future Improvements

| Improvement | Description |
|-------------|-------------|
| SAP S/4HANA Migration | Universal Journal, Fiori-based approvals, embedded analytics |
| SAP Ariba Integration | Fully collaborative vendor portal for electronic POs and invoices |
| Intelligent Document Processing | ML models to auto-extract invoice fields and post matched invoices |
| Workflow-Driven Approvals | Structured escalation replacing email-based approval chains |
| Advanced Analytics | Power BI / SAP Analytics Cloud for real-time spend visibility |
| AI in Procurement | Predictive demand forecasting and autonomous PR creation |

---

## 📌 Topic Reference

This project follows **Topic (i)** from the KIIT SAP Project Work Guidance:

> *Procure-to-Pay (P2P) — Full Purchasing Cycle (SAP MM)*

---

## 📋 Disclaimer

This project is submitted for academic purposes as part of the **KIIT SAP BTP Programme**. All SAP screenshots used are sourced from publicly available SAP tutorial resources for educational demonstration.
