> Source: https://www.odoo.com/documentation/19.0/applications/finance/accounting/customer_invoices/cash_discounts.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/accounting/customer_invoices/cash_discounts.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/accounting/customer_invoices/cash_discounts.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/accounting/customer_invoices/cash_discounts.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/accounting/customer_invoices/cash_discounts.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/accounting/customer_invoices/cash_discounts.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/accounting/customer_invoices/cash_discounts.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/accounting/customer_invoices/cash_discounts.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/accounting/customer_invoices/cash_discounts.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/accounting/customer_invoices/cash_discounts.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/accounting/customer_invoices/cash_discounts.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/accounting/customer_invoices/cash_discounts.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/accounting/customer_invoices/cash_discounts.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/accounting/customer_invoices/cash_discounts.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/accounting/customer_invoices/cash_discounts.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/accounting/customer_invoices/cash_discounts.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/accounting/customer_invoices/cash_discounts.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/accounting/customer_invoices/cash_discounts.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/accounting/customer_invoices/cash_discounts.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/accounting/customer_invoices/cash_discounts.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/accounting/customer_invoices/cash_discounts.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](credit_notes.html)|
- [previous](terms_conditions.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Customer invoices](../customer_invoices.html)»
- [Cash discounts and tax reduction]()

# Cash discounts and tax reduction[](#cash-discounts-and-tax-reduction)

**Cash discounts** are reductions in the amount a customer must pay for goods or services offered as an incentive for paying their invoice promptly. These discounts are typically a percentage of the total invoice amount and are applied if the customer pays within a specified time. Cash discounts can help a company maintain a steady cash flow.

Example

 You issue a €100 invoice on the 1st of January. The full payment is due within 30 days, and you also offer a 2% discount if your customer pays you within seven days.

The customer can pay €98 up to the 8th of January. After that date, they would have to pay €100 by the 31st of January.

A[ tax reduction](#cash-discounts-tax-reductions)can also be applied depending on the country or region.

See also

- 

[ Payment terms and installment plans](payment_terms.html)

- 

[Payments](../payments.html)

## Configuration[](#configuration)

To grant cash discounts to customers, you must first verify the[ gain and loss accounts](#cash-discounts-gain-loss-accounts). Then, configure[ payment terms](#cash-discounts-payment-terms)and add a cash discount by checking the Early Discount checkbox and filling in the discount percentage, discount days, and[ tax reduction](#cash-discounts-tax-reductions)fields.

### Cash discount gain/loss accounts[](#cash-discount-gain-loss-accounts)

With a cash discount, the amount you earn depends on whether the customer benefits from the cash discount or not. This inevitably leads to gains and losses, which are recorded on default accounts.

To modify these accounts, go to Accounting ‣ Configuration ‣ Settings, and, in the Default Accounts section, select the accounts you want to use for the Cash Discount Gain account and Cash Discount Loss account.

### Payment terms[](#payment-terms)

Cash discounts are defined on[ payment terms](payment_terms.html). Configure them to your liking by going to Accounting ‣ Configuration ‣ Payment Terms, and make sure to fill out the discount percentage, discount days, and[ tax reduction](#cash-discounts-tax-reductions)fields.

### Tax reductions[](#tax-reductions)

Depending on the country or region, the base amount used to compute the tax can vary, which can lead to a** tax reduction**. Since tax reductions are set on individual payment terms, each term can use a specific tax reduction.

To configure how the tax reduction is applied, go to a payment term with the Early Discount checkbox enabled, and select one of the three following options:

- Always (upon invoice)

The tax is always reduced. The base amount used to compute the tax is the discounted amount, whether the customer benefits from the discount or not.

- On early payment

 The tax is reduced only if the customer pays early. The base amount used to compute the tax is the same as the sale: if the customer benefits from the reduction, then the tax is reduced. This means that, depending on the customer, the tax amount can vary after the invoice is issued.

- Never

 The tax is never reduced. The base amount used to compute the tax is the full amount, whether the customer benefits from the discount or not.

Example

 You issue a €100 invoice (tax-excluded) on the 1st of January, with a 21% tax rate. The full payment is due within 30 days, and you also offer a 2% discount if your customer pays you within seven days.
 | 

Due date
 | 

 Total amount due
 | 

 Computation
 | 

 8th of January
 | 

€118.58
 | 

€98 + (21% of €98)
 | 

31st of January
 | 

€120.58
 | 

€100 + (21% of €98)
 | 

Due date
 | 

 Total amount due
 | 

 Computation
 | 

 8th of January
 | 

€118.58
 | 

€98 + (21% of €98)
 | 

31st of January
 | 

€121.00
 | 

€100 + (21% of €100)
 | 

Due date
 | 

 Total amount due
 | 

 Computation
 | 

 8th of January
 | 

€119.00
 | 

€98 + (21% of €100)
 | 

31st of January
 | 

€121.00
 | 

€100 + (21% of €100)

Note

- 

[ Tax grids](../reporting/tax_returns.html#accounting-tax-returns-tax-grids), which are used for the tax report, are correctly computed according to the[ type of tax reduction](#cash-discounts-tax-reductions)you configured.

- 

The** type of cash discount tax reduction** may be correctly pre-configured, depending on your[ fiscal localization package](../../fiscal_localizations.html#fiscal-localizations-packages).

## Apply a cash discount to a customer invoice[](#apply-a-cash-discount-to-a-customer-invoice)

On a customer invoice, apply a cash discount by selecting the[ payment terms you created](#cash-discounts-payment-terms). Odoo automatically computes the correct amounts, tax amounts, due dates, and accounting records.

Under the Journal Items tab, you can display the discount details by clicking on the “toggle” button and adding the Discount Date and Discount Amount columns.

The discount amount and due date are also displayed on the generated invoice report sent to the customer if the Show installment dates option is checked on the payment terms.

### Payment reconciliation[](#payment-reconciliation)

When you record a[ payment](../payments.html)or[ reconcile your bank transactions](../bank/reconciliation.html), Odoo takes the customer payment’s date into account to determine if the customer can benefit from the cash discount or not.

Note

 If your customer pays the discount amount* after* the discount date, you can always decide to mark the invoice as fully paid with a write-off or as partially paid.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/accounting/customer_invoices/cash_discounts.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](credit_notes.html)|
- [previous](terms_conditions.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Customer invoices](../customer_invoices.html)»
- [Cash discounts and tax reduction]()