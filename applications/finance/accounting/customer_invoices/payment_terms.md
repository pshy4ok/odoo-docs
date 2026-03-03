> Source: https://www.odoo.com/documentation/19.0/applications/finance/accounting/customer_invoices/payment_terms.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/accounting/customer_invoices/payment_terms.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/accounting/customer_invoices/payment_terms.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/accounting/customer_invoices/payment_terms.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/accounting/customer_invoices/payment_terms.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/accounting/customer_invoices/payment_terms.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/accounting/customer_invoices/payment_terms.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/accounting/customer_invoices/payment_terms.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/accounting/customer_invoices/payment_terms.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/accounting/customer_invoices/payment_terms.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/accounting/customer_invoices/payment_terms.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/accounting/customer_invoices/payment_terms.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/accounting/customer_invoices/payment_terms.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/accounting/customer_invoices/payment_terms.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/accounting/customer_invoices/payment_terms.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/accounting/customer_invoices/payment_terms.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/accounting/customer_invoices/payment_terms.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/accounting/customer_invoices/payment_terms.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/accounting/customer_invoices/payment_terms.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/accounting/customer_invoices/payment_terms.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/accounting/customer_invoices/payment_terms.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](terms_conditions.html)|
- [previous](customer_addresses.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Customer invoices](../customer_invoices.html)»
- [Payment terms and installment plans]()

# Payment terms and installment plans[](#payment-terms-and-installment-plans)

**Payment terms** specify all the conditions of a sale’s payment to help ensure customers pay their invoices correctly and on time.

Payment terms are generally defined on documents such as sales orders, customer invoices, and vendor bills. Payment terms cover:

- 

The due date(s)

- 

Early payment discounts

- 

 Any other conditions on the payment

 An** installment plan** allows the customers to pay an invoice in parts, with the amounts and payment dates defined beforehand by the seller.

Example
 Immediate Payment

 The full payment is due on the day of the invoice’s issuance.
15 Days (or Net 15)

The full payment is due 15 days after the invoice date.
21 MFI

 The full payment is due by the 21st of the month following the invoice date.
30% Advance End of Following Month

 30% is due on the day of the invoice’s issuance. The remaining balance is due at the end of the following month.
2% 10, Net 30 EOM

 A 2%[cash discount](cash_discounts.html)if the payment is received within ten days. Otherwise, the full payment is due at the end of the month following the invoice date.

Note

- 

 Payment terms are not to be confused with[ down payment invoices](../../../sales/sales/invoicing/down_payment.html). If, for a specific order, you issue multiple invoices to your customer, that is neither a payment term nor an installment plan but an invoicing policy.

- 

This page is about the* payment terms* feature, not[ terms & conditions](terms_conditions.html), which can be used to declare contractual obligations regarding content use, return policies, and other policies surrounding the sale of goods and services.

See also

- 

[ Odoo Tutorials: payment terms](https://www.odoo.com/slides/slide/payment-terms-1679)

- 

[Cash discounts and tax reduction](cash_discounts.html)

## Configuration[](#configuration)

To create new payment terms, follow these steps:

- 

Go to Accounting ‣ Configuration ‣ Payment Terms and click on New.

- 

Enter a name in the Payment Terms field. This field is the name displayed both internally and on sales orders.

- 

Tick the Early Discount checkbox and fill out the discount percentage, discount days, and[ tax reduction](cash_discounts.html#cash-discounts-tax-reductions)fields to add a[ cash discount](cash_discounts.html), if desired.

- 

In the Due Terms section, add a set of rules (terms) to define what needs to be paid and by which due date(s). Defining terms automatically calculates the payments’ due date(s). This is particularly helpful for managing** installment plans**(payment terms with multiple terms).

To add a term, click on Add a line, define the discount’s value and type in the Due fields, then fill out the After fields to determine the due date.

Tip

 The Days end of the month on the option allows you to add a[ buffer period](#accounting-payment-terms-buffer)so that an invoice registered at the end of the month isn’t due at the beginning of the month that immediately follows.

- 

Enter the text to be displayed on the document (sales order, invoice, etc.) in the gray textbox in the Preview column.

- 

Tick the Show installment dates checkbox to display a breakdown of each payment and its due date on the invoice report, if desired.

Tip

 To instead specify a number of days* before the end of the month*, use a negative value in the After field.

To test that your payment terms are configured correctly, enter an invoice date on the Example line to generate the payments that would be due and their due dates using these payment terms.

Important

 Terms are computed in the order of their due dates.

Example

 In the following example, 30% is due on the day of issuance, and the remaining 70% is due at the end of the following month.

### End of the month buffer[](#end-of-the-month-buffer)

The Days end of the month on the option allows users to add a buffer period so that an invoice registered at the end of the month isn’t due at the beginning of the month that immediately follows.

When using this option, Odoo calculates the due date by taking the invoice date, adding the integer in the After field, going to the end of the resulting month, and then adding the integer from the Days on the next month field.

Example

 For example, take two invoices, one dated 5 March and the other dated 28 March. Both use the same payment terms with a single Due Terms line for 100% of the due amount, due` 5` Days end of the month on the` 1`.

For the invoice dated 5 March, the due date is computed as** 1 April** with the following calculations:

- 

5 March + 5 days = 10 March

- 

 10 March + end of the month = 31 March

- 

 31 March + on the 1 = 1 April

 For the invoice dated 28 March, the due date is computed as** 1 May** with the following calculations:

- 

28 March + 5 days = 2 April

- 

 2 April + end of the month = 30 April

- 

 30 April + on the 1 = 1 May

##  Using payment terms[](#using-payment-terms)

Payment terms can be defined using the Payment Terms field on:

- 

**Contacts:**To automatically set default payment terms on a contact’s new sales orders, invoices, and bills. This can be modified in the contact form, under the Sales & Purchase tab.

- 

**Quotations/Sales Orders:**To set specific payment terms automatically on all invoices generated from a quotation or sales order.

Payment terms can be defined using the Due Date field, with the Terms drop-down list on:

- 

**Customer invoices:**To set specific payment terms on an invoice.

- 

**Vendor bills:**To set specific payment terms on a bill.

Tip

 Setting payment terms on a vendor bill is mostly useful for managing vendor terms with multiple installments or cash discounts. Otherwise, manually setting the** due date** is enough. If payment terms are already defined, empty the field to select a date.

## Journal entries[](#journal-entries)

Invoices with specific payment terms generate different* journal entries*, with one* journal item* for every computed* due date*.

This makes for easier[ follow-ups](../payments/follow_up.html)and[ reconciliation](../bank/reconciliation.html)since Odoo takes each due date into account, rather than just the balance due date. It also helps to get an accurate[ aged receivable report](../customer_invoices.html#accounting-invoices-aging-report).

Example

 In this example, an invoice of $1000 has been issued with the following payment terms:*30% is due on the day of issuance, and the remaining 70% is due at the end of the following month.*
 | 

Account
 | 

 Due date
 | 

 Debit
 | 

 Credit
 | 

 Account Receivable
 | 

 February 21
 | 

 300
 |  | 

 Account Receivable
 | 

 March 31
 | 

 700
 |  | 

 Product Sales
 |  |  | 

 1000

 The $1000 debited to the account receivable is split into two distinct journal items. Both of them have their own due date.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/accounting/customer_invoices/payment_terms.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](terms_conditions.html)|
- [previous](customer_addresses.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Customer invoices](../customer_invoices.html)»
- [Payment terms and installment plans]()