> Source: https://www.odoo.com/documentation/19.0/applications/finance/accounting/customer_invoices/credit_notes.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/accounting/customer_invoices/credit_notes.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/accounting/customer_invoices/credit_notes.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/accounting/customer_invoices/credit_notes.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/accounting/customer_invoices/credit_notes.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/accounting/customer_invoices/credit_notes.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/accounting/customer_invoices/credit_notes.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/accounting/customer_invoices/credit_notes.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/accounting/customer_invoices/credit_notes.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/accounting/customer_invoices/credit_notes.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/accounting/customer_invoices/credit_notes.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/accounting/customer_invoices/credit_notes.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/accounting/customer_invoices/credit_notes.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/accounting/customer_invoices/credit_notes.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/accounting/customer_invoices/credit_notes.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/accounting/customer_invoices/credit_notes.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/accounting/customer_invoices/credit_notes.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/accounting/customer_invoices/credit_notes.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/accounting/customer_invoices/credit_notes.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/accounting/customer_invoices/credit_notes.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/accounting/customer_invoices/credit_notes.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](cash_rounding.html)|
- [previous](cash_discounts.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Customer invoices](../customer_invoices.html)»
- [Credit notes and refunds]()

# Credit notes and refunds[](#credit-notes-and-refunds)

A credit/debit note, or credit/debit memo, is a document sent to a customer to inform them that they have been* credited/debited* a certain amount.

Several use cases can lead to a credit note, such as:

- 

a mistake in the invoice or vendor bill

- 

 a return of the goods, or a rejection of the services

- 

 the goods delivered are damaged

 Debit notes are less common but are most frequently used to track debts owed by customers or to vendors because of modifications to confirmed customer invoices or vendor bills.

Note

 Issuing a credit/debit note is the only legal method for canceling, refunding, or modifying a validated invoice. Make sure to** register the payment** afterward if money is being refunded to the customer and/or validate the[ return](../../../sales/sales/products_prices/returns.html)if a storable product is being returned.

## Issue a customer credit note[](#issue-a-customer-credit-note)

In most cases, credit notes are created directly from the corresponding invoices. To do so, go to Accounting ‣ Customers ‣ Invoices, open the relevant invoice, and click Credit Note.

In the Credit Note window, fill in the Reason displayed on Credit Note and update the Journal and Reversal date if needed. There are two options:

- 

Click Reverse to open a draft credit note prefilled with the exact details from the original invoice. Update the Product and Quantity and click Confirm. This option allows for a partial refund or modifications to the credit note.

- 

Click Reverse and Create invoice to create a credit note, validate it automatically, reconcile it with the related invoice, and open a new draft invoice prefilled with the exact details from the original invoice.

To create a credit note from scratch, go to Accounting ‣ Customers ‣ Credit Notes, and click New. Filling out a credit note follows the same process as completing an[ invoice](../customer_invoices.html#accounting-invoice-creation).

Note

 A credit note sequence starts with` R` and is followed by the related document number (e.g., RINV/2025/0004 is associated with the invoice INV/2025/0004).

## Issue a customer debit note[](#issue-a-customer-debit-note)

In most cases, debit notes are created directly from the corresponding invoices. To do so, go to Accounting ‣ Customers ‣ Invoices, open the relevant invoice, and click Debit Note. Then, follow these steps:

- 

In the Create Debit Note window, fill in the Reason and update the Use Specific Journal and Debit Note Date fields if needed.

- 

Enable the Copy Lines option to copy the invoice lines and click Create Debit Note.

- 

In the debit note, update the Product and Quantity and click Confirm.

Tip

 To create a debit note from the invoice list view, select the desired invoice(s), click** Actions, and select Create Debit Note.

## Record a vendor refund[](#record-a-vendor-refund)

Vendor refunds or vendor credit notes are recorded the same way as[ credit notes](#accounting-credit-notes-issue-credit-note):

To record a vendor refund or a vendor credit note directly from the corresponding vendor bill, go to Accounting ‣ Vendors ‣ Bills, open the relevant vendor bill, and click Credit Note.

To record it from scratch, go to Accounting ‣ Vendors ‣ Refund, and click on New.

## Record a vendor debit note[](#record-a-vendor-debit-note)

Debit notes from vendors are recorded the same way[ debit notes are issued to customers](#accounting-credit-notes-issue-debit-note).

To record a debit note, go to Accounting ‣ Vendors ‣ Bills open the relevant vendor bill, and click Debit Note.

Tip

 To create a debit note from the vendor bill list view, select the desired vendor bill(s), click** Actions and select Create Debit Note.

## Journal entries[](#journal-entries)

Creating a credit/debit note from an invoice/bill generates a** reverse entry** that cancels out the journal items from the original invoice/bill.

Example

 The journal entry of an invoice:

The credit note’s journal entry generated to reverse the original invoice above:
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/accounting/customer_invoices/credit_notes.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](cash_rounding.html)|
- [previous](cash_discounts.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Customer invoices](../customer_invoices.html)»
- [Credit notes and refunds]()