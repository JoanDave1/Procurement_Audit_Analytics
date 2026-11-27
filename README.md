# Procurement Audit Analytics

## Project Overview

This project analyzes procurement transactions to assess consistency across purchasing, invoicing and goods receipt records. Using data analysis and visualization, the project investigates discrepancies that may warrant further audit examination.

## Audit Objectives
* Identify discrepancies between purchase records, invoices and goods received.
* Examine vendor-level transaction inconsistencies.
* Investigate potential overpayments and quantity variances.
* Highlight exceptions requiring further audit investigation.

## Dataset Overview
The project used a procurement and financial transaction dataset covering the 2024–2025 financial periods. The dataset consisted of 17 CSV files containing transaction records across procurement, accounts payable, general ledger, vendor management and payment processes.

For the core procurement analysis, I selected the following tables because they provided the transaction-level information needed to trace purchasing activities from order placement through receipt of goods, invoice processing and eventual payment.

* purchase_orders: Contained purchasing transaction information.

* purchase_orders_items: Individual items, quantities and item-level purchase information associated with purchase orders.	Enabled examination of ordered quantities and comparison with goods received.

* goods_receipts: Records of goods received against purchase orders.	Provided evidence of recorded deliveries and formed the basis for receipt reconciliation.

* goods_receipts_items: Item-level details of received goods, including quantities and related purchase order references.	Allowed comparison of actual recorded receipt quantities against ordered quantities.

* vendor_invoices: Vendor invoice records and associated transaction values.	Provided the financial amounts submitted by vendors for payment and invoice reconciliation.

* vendor_invoice_items: Individual items, quantities and amounts recorded on vendor invoices.	Supported item-level comparisons between invoiced goods and purchase and receipt records.

* vendors: Vendor master records and supplier identification information.	Enabled identification and examination of vendor-specific transactions, including the investigation of discrepancies associated with vendors.

* payments: Payment transaction records.	Provided supporting information for examining payment activities associated with procurement transactions.

* payments_allocations: Contained records of allocation of payments to relevant invoices or outstanding vendor balances.	Provided a basis for understanding how payments were assigned to vendor invoices.

* journal_entries: Contained general ledger postings, including document references, posting dates, GL accounts, debit and credit amounts, and transaction origin information.	Provided financial reporting context and supporting information for examining the accounting records associated with business transactions.

Supporting tables: Vendor bank account records, document-reference tables, employee records, employee transaction codes and subledger reconciliation data were also available in the source dataset. These provided additional context for vendor identification, transaction traceability, user activity and financial reconciliation.

The selection of the core procurement tables was guided by the need to examine the relationship between purchase commitments, recorded goods receipts and vendor invoices. Rather than examining each transaction independently, the objective was to compare related records and identify inconsistencies across the procurement process.

*Dataset note*: 

*The source contained 17 CSV files, covering 2024–2025, for company codes 1000 and 2000. The source data was denominated in USD. The table descriptions above reflect the available dataset structure; not every supporting table was necessarily subjected to a separate audit test.*

## Tools Used
* Power BI
* Excel + Power Query

## Audit Objectives
The analysis was undertaken to:
1. Examine procurement transactions for inconsistencies between purchase orders, goods receipts and vendor invoices.
2. Identify discrepancies in quantities ordered, received and invoiced.
3. Investigate potential vendor overpayments and invoice discrepancies.
4. Assess the consistency and reliability of procurement transaction records.
5. Highlight exceptions that may indicate weaknesses in procurement, receiving, invoice verification and payment controls.

## Audit Procedures Performed
The following procedures describe the work undertaken during the analysis.
1. Data inspection and validation
- Imported and reviewed the available procurement and supporting transaction datasets.
- Examined the structure and contents of the individual tables to understand the information available for testing.
- Reviewed the datasets for duplicate records and unnecessary columns.
- Investigated missing information and assessed the availability of the information required for transaction comparisons.
- Examined the relationships between the purchase order, goods receipt and vendor invoice records to establish a basis for reconciliation.

2. Purchase order and goods receipt reconciliation
- Examined purchase order item records against corresponding goods receipt item records.
- Compared the total quantities ordered with the quantities recorded as received.
- Investigated differences between the quantities purchased and quantities received to identify potential delivery or recording discrepancies.
- Reviewed the relevant transaction records to identify the extent of the quantity variance.

3. Goods receipt and vendor invoice reconciliation
- Compared the net amounts recorded in goods receipt records with the corresponding vendor invoice amounts.
- Examined differences between the two transaction records to identify inconsistencies in the financial values recorded.
- Reviewed the relevant procurement records to establish the extent of the difference and identify transactions requiring further investigation.

4. Vendor-level discrepancy analysis
- Examined vendor-related procurement transactions to identify discrepancies in amounts associated with individual suppliers.
- Investigated transactions relating to Vendor 0006, with particular attention to materials 6 and 7.

5. Dashboard development and exception reporting
- Consolidated the relevant analytical results into Power BI.
- Developed visualisations and KPI summaries to communicate procurement activity, transaction discrepancies and vendor-level exceptions.
- Used the dashboard to present the results in a format that supports review of procurement performance and identification of transactions requiring further audit attention.

6. Other procedures
- Examined the journal entry dataset to assess the availability of transaction reference information.
- Identified journal entry records with blank or null values in the reference field.
- Isolated the affected records to determine the extent of missing reference information.
- Assessed the availability of alternative transaction identifiers, including document IDs, company codes, fiscal years and document types.
- Considered the relationships between journal entries and supporting procurement records, including vendor invoices, payments, goods receipts and purchase orders, to establish whether transactions could be independently linked to their originating documents.

## Key Findings
The analysis identified discrepancies across vendor transactions, purchase quantities and goods receipt and invoice values. The following were the principal exceptions identified: 

1. Potential vendor overpayment — Vendor 0006
An overpayment discrepancy of 28,282.98 was identified in transactions relating to Vendor 0006, specifically for the supply of materials 6 and 7. This highlighted a potential inconsistency between the amounts associated with the vendor's procurement transactions and the amounts that should have been recognized or settled. Could lead to potential financial loss arising from incorrect invoice processing or vendor payment, if the discrepancy is confirmed as an overpayment.

2. Variance between goods receipt and vendor invoice amounts
The comparison of goods receipt records against vendor invoice records revealed a difference of 175.96 in their respective net amounts. This indicates an inconsistency between the financial value recorded for goods received and the amount reflected in the corresponding vendor invoices. 

3. Discrepancy between purchased and received quantities
The analysis identified a difference between the total quantities purchased and the quantities recorded as received. Total quantity purchased was 4,921 while total quantity received	4,927 having a net quantity difference +6. The recorded quantity received exceeded the total quantity purchased by six units. This represents a potential discrepancy in procurement and receiving records that requires further reconciliation.

4. Overall procurement transaction visibility
The analysis brought together information from purchase orders, goods receipts and vendor invoices to provide visibility into transaction inconsistencies that may not be readily apparent when the records are examined independently.

5. Journal entry records with missing references
The review identified 4,408 journal entry records with blank or null values in the reference field. The absence of these references limits the ability to directly trace the affected accounting entries to their originating transactions and supporting documentation. 

These exceptions may indicate weaknesses in the organization's procurement-to-payment control environment, particularly in the reconciliation of purchase orders, goods received and vendor invoices. They also highlight the importance of maintaining accurate transaction records and ensuring that procurement and payment activities are supported by appropriate documentation.

## Recommendations

1. Implement a mandatory three-way matching process between purchase orders, goods receipt records and vendor invoices before invoices are approved for payment.
- Verify that invoiced quantities do not exceed approved purchase quantities or accepted receipt quantities without documented authorization.
- Investigate discrepancies in invoice values before payment processing.
- Configure the accounts payable process to flag transactions that fall outside approved matching tolerances.

2. Strengthen vendor payment review procedures to minimise the risk of duplicate, excessive or inaccurate payments.
- Reconcile vendor invoices against approved purchase orders and goods receipt documentation.
- Require independent review and authorization of payment amounts.
- Investigate identified discrepancies, particularly the transactions relating to Vendor 0006 and materials 6 and 7.
- Maintain a documented record of resolved vendor payment exceptions.

3. Establish stronger controls over the recording and verification of goods received.
- Require receiving personnel to verify delivered quantities against approved purchase orders.
- Document shortages, excess deliveries, damaged goods and other delivery discrepancies.
- Ensure that adjustments to received quantities are supported by appropriate documentation and authorization.
- Conduct periodic reconciliations between purchase order records, goods receipt records and inventory records.

4. Introduce periodic reporting to support continuous monitoring of purchasing activities. These reports should highlight:
- Differences between purchase order and goods receipt quantities.
- Differences between goods receipt and vendor invoice values.
- Potential vendor overpayments.
- Unusual or inconsistent procurement transactions.
- Outstanding discrepancies that have not been investigated or resolved.

A centralised exception register should also be maintained, documenting the nature of each discrepancy, responsible personnel, investigation status and corrective action taken.

5. Ensure that responsibilities for purchase order approval, goods receipt confirmation, invoice verification and payment authorization are appropriately separated.


<img width="1507" height="858" alt="image" src="https://github.com/user-attachments/assets/c47f1b7d-626f-4c88-90c7-3c88fd6f4f7c" />


<img width="1507" height="858" alt="image" src="https://github.com/user-attachments/assets/7e24fb59-9428-4087-9244-abe01e756358" />


<img width="1507" height="858" alt="image" src="https://github.com/user-attachments/assets/5a1c7668-f4c4-4e7f-8910-ba7714a723f5" />


<img width="1507" height="858" alt="image" src="https://github.com/user-attachments/assets/1590afde-f4ae-494d-ac17-37eb297f8c45" />


