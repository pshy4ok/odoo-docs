> Source: https://www.odoo.com/documentation/19.0/applications/finance/accounting/vendor_bills/sequence.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/accounting/vendor_bills/sequence.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/accounting/vendor_bills/sequence.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/accounting/vendor_bills/sequence.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/accounting/vendor_bills/sequence.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/accounting/vendor_bills/sequence.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/accounting/vendor_bills/sequence.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/accounting/vendor_bills/sequence.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/accounting/vendor_bills/sequence.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/accounting/vendor_bills/sequence.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/accounting/vendor_bills/sequence.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/accounting/vendor_bills/sequence.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/accounting/vendor_bills/sequence.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/accounting/vendor_bills/sequence.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/accounting/vendor_bills/sequence.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/accounting/vendor_bills/sequence.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/accounting/vendor_bills/sequence.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/accounting/vendor_bills/sequence.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/accounting/vendor_bills/sequence.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/accounting/vendor_bills/sequence.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/accounting/vendor_bills/sequence.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../payments.html)|
- [previous](deferred_expenses.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Vendor bills](../vendor_bills.html)»
- [Vendor bill sequence]()

# Vendor bill sequence[](#vendor-bill-sequence)

When confirming a vendor bill, Odoo generates a unique vendor bill reference number. By default, it uses the sequence format` BILL/year/month/incrementing-number`(e.g.,`BILL/2025/01/00001`), which restarts from` 00001` each year.

However, it is possible to[ change the sequence format](#accounting-vendor-bills-resequencing)and its periodicity, and to[ mass-resequence vendor bills](#accounting-vendor-bills-mass-resequencing).

Note

 Changes made to reference numbers are logged in the chatter.

## Changing the default sequence[](#changing-the-default-sequence)

To customize the default sequence, open the last confirmed vendor bill, click Reset to Draft, and edit the vendor bill’s reference number.

Odoo then explains how the detected format will be applied to all future vendor bills. For example, if the current vendor bill’s month is withdrawn, the sequence’s periodicity will change to every year instead of every month.

Tip

 The sequence format can be edited directly when creating the first vendor bill of a given sequence period.

## Mass-resequencing vendor bills[](#mass-resequencing-vendor-bills)

It can be helpful to resequence multiple vendor bill numbers. For example, when importing vendor bills from another accounting system and the reference originates from the previous software, continuity for the current year must be maintained without restarting from the beginning.

Note

 This feature is only available to users with administrator or advisor access.

Follow these steps to resequence vendor bill numbers:

- 

Activate the[ developer mode](../../../general/developer_mode.html#developer-mode).

- 

In the vendor bills list view, select the vendor bills that need a new sequence.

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

 To indicate where the sequence change began, the first vendor bill in the new sequence is highlighted in red in the Vendor Bills list. This visual marker is permanent and purely informational.

- 

If there are any irregularities in the new sequence, such as gaps, cancelled, or deleted entries within the open period, a Gaps in the sequence message appears in the Vendor Bills journal on the Accounting dashboard. To view more details about the related vendor bill(s), click Gaps in the sequence. This visual marker is temporary and will disappear once the entry’s accounting date is on or after the lock date.

Tip

 Resequencing is not possible:

- 

When entries are before a lock date.

- 

When the sequence leads to a duplicate.

- 

When the range is invalid. For example, if the Bill Date doesn’t align with the date in the new sequence, such as using a 2024 sequence (BILL/2024/MM/XXXX) for an vendor bill dated in 2025.

In these cases, a Validation Error message appears.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/accounting/vendor_bills/sequence.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../payments.html)|
- [previous](deferred_expenses.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Vendor bills](../vendor_bills.html)»
- [Vendor bill sequence]()