> Source: https://www.odoo.com/documentation/19.0/applications/finance/accounting/customer_invoices/sequence.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/accounting/customer_invoices/sequence.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/accounting/customer_invoices/sequence.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/accounting/customer_invoices/sequence.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/accounting/customer_invoices/sequence.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/accounting/customer_invoices/sequence.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/accounting/customer_invoices/sequence.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/accounting/customer_invoices/sequence.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/accounting/customer_invoices/sequence.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/accounting/customer_invoices/sequence.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/accounting/customer_invoices/sequence.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/accounting/customer_invoices/sequence.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/accounting/customer_invoices/sequence.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/accounting/customer_invoices/sequence.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/accounting/customer_invoices/sequence.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/accounting/customer_invoices/sequence.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/accounting/customer_invoices/sequence.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/accounting/customer_invoices/sequence.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/accounting/customer_invoices/sequence.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/accounting/customer_invoices/sequence.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/accounting/customer_invoices/sequence.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](snailmail.html)|
- [previous](electronic_invoicing.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Customer invoices](../customer_invoices.html)»
- [Invoice sequence]()

# Invoice sequence[](#invoice-sequence)

When confirming an invoice, Odoo generates a unique invoice reference number. By default, it uses the sequence format` INV/year/incrementing-number`(e.g.,`INV/2025/00001`), which restarts from` 00001` each year.

However, it is possible to[ change the sequence format](#accounting-invoice-resequencing)and its periodicity, and to[ mass-resequence invoices](#accounting-invoice-mass-resequencing).

Note

 Changes made to reference numbers are logged in the chatter.

## Changing the default sequence[](#changing-the-default-sequence)

To customize the default sequence, open the last confirmed invoice, click Reset to Draft, and edit the invoice’s reference number.

Odoo then explains how the detected format will be applied to all future invoices. For example, if the current invoice’s month is added, the sequence’s periodicity will change to every month instead of every year.

Tip

 The sequence format can be edited directly when creating the first invoice of a given sequence period.

## Mass-resequencing invoices[](#mass-resequencing-invoices)

It can be helpful to resequence multiple invoice numbers. For example, when importing invoices from another invoicing or accounting system and the reference originates from the previous software, continuity for the current year must be maintained without restarting from the beginning.

Note

 This feature is only available to users with administrator or advisor access.

Follow these steps to resequence invoice numbers:

- 

Activate the[ developer mode](../../../general/developer_mode.html#developer-mode).

- 

From the Accounting Dashboard, open the Customer Invoices journal.

- 

Select the invoices that need a new sequence.

- 

Click the** Actions menu and select Resequence.

- 

In the Ordering field, choose to

  - 

 Keep current order: The order of the numbers remains the same.

  - 

Reorder by accounting date: The number is reordered by accounting date.

- 

Set the First New Sequence.

- 

Preview Modifications and click Confirm.

Note

- 

 To indicate where the sequence change began, the first invoice in the new sequence is highlighted in red in the Customer Invoices list. This visual marker is permanent and purely informational.

- 

If there are any irregularities in the new sequence, such as gaps, cancelled, or deleted entries within the open period, a Gaps in the sequence message appears in the Customer Invoices journal on the Accounting dashboard. To view more details about the related invoice(s), click Gaps in the sequence. This visual marker is temporary and will disappear once the entry’s accounting date is on or after the lock date.

Tip

 Resequencing is not possible:

- 

When entries are before a lock date.

- 

When the sequence leads to a duplicate.

- 

When the range is invalid. For example, if the Invoice Date doesn’t align with the date in the new sequence, such as using a 2024 sequence (INV/2024/XXXXX) for an invoice dated in 2025.

In these cases, a Validation Error message appears.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/accounting/customer_invoices/sequence.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](snailmail.html)|
- [previous](electronic_invoicing.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Customer invoices](../customer_invoices.html)»
- [Invoice sequence]()