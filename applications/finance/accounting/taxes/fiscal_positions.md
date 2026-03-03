> Source: https://www.odoo.com/documentation/19.0/applications/finance/accounting/taxes/fiscal_positions.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/accounting/taxes/fiscal_positions.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/accounting/taxes/fiscal_positions.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/accounting/taxes/fiscal_positions.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/accounting/taxes/fiscal_positions.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/accounting/taxes/fiscal_positions.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/accounting/taxes/fiscal_positions.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/accounting/taxes/fiscal_positions.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/accounting/taxes/fiscal_positions.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/accounting/taxes/fiscal_positions.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/accounting/taxes/fiscal_positions.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/accounting/taxes/fiscal_positions.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/accounting/taxes/fiscal_positions.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/accounting/taxes/fiscal_positions.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/accounting/taxes/fiscal_positions.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/accounting/taxes/fiscal_positions.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/accounting/taxes/fiscal_positions.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/accounting/taxes/fiscal_positions.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/accounting/taxes/fiscal_positions.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/accounting/taxes/fiscal_positions.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/accounting/taxes/fiscal_positions.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](avatax.html)|
- [previous](vat_verification.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Taxes](../taxes.html)»
- [Fiscal positions (tax and account mapping)]()

# Fiscal positions (tax and account mapping)[](#fiscal-positions-tax-and-account-mapping)

Default taxes and accounts are set on products and customers to create new transactions on the fly. However, depending on the customers’ and vendors’ location and business type, using different taxes and accounts for a transaction might be necessary.

**Fiscal positions** allow the creation of rules to adapt the taxes and the income and expense accounts used for a transaction automatically.

They can be applied[ automatically](#fiscal-positions-automatic),[manually](#fiscal-positions-manual), or[ assigned to a partner](#fiscal-positions-partner).

Note

 Several default fiscal positions are available as part of your[ fiscal localization package](../../fiscal_localizations.html#fiscal-localizations-packages).

## Configuration[](#configuration)

To edit or create a fiscal position, go to Accounting ‣ Configuration ‣ Fiscal Positions, and open the record to modify or click New.

Tip

 If any notes are legally required when using this fiscal position, add them in the Legal Notes…field below the[ tax mapping](#fiscal-positions-tax-mapping)section to display them on quotations, sales orders, invoices, and bills.

### Tax mapping[](#tax-mapping)

Fiscal positions are required to map taxes.[Tax mapping](../taxes.html#taxes-tax-mapping)is configured on taxes themselves.

### Account mapping[](#account-mapping)

Account mapping is based on the income and expense accounts defined on the product or product category. To map to another account, select the account to be replaced in the left column (Account on Product) and select the account to use instead in the right column (Account to Use Instead).

## Application[](#application)

### Automatic application[](#automatic-application)

To automatically apply a fiscal position following a set of conditions, go to Accounting ‣ Configuration ‣ Fiscal Positions, open the fiscal position to modify, and tick Detect Automatically.

From there, several conditions can be activated:

- 

VAT Required: the customer’s VAT number must be present on their contact form.

- 

Country Group and Country: the fiscal position is only applied to the selected country or country group.

Note

- 

 If the[ Verify VAT Numbers](vat_verification.html)feature is enabled, any fiscal positions with VAT required enabled will require Intra-Community valid VAT numbers to apply automatically.

- 

Taxes on** eCommerce orders** are automatically updated once the customer has logged in or filled out their billing details.

Important

 The fiscal positions’**sequence** defines which fiscal position is applied if all conditions set on multiple fiscal positions are met simultaneously.

For example, suppose the first fiscal position in a sequence targets* country A* while the second fiscal position targets a* country group* that comprises* country A*. In that case, only the first fiscal position will be applied to customers from* country A*.

### Manual application[](#manual-application)

To manually select a fiscal position, open a sales order, purchase order, invoice, or bill, go to the Other Info tab and select the desired Fiscal Position before adding product lines.

### Assign to a partner[](#assign-to-a-partner)

To define which fiscal position must be used by default for a specific partner, go to Accounting ‣ Customers ‣ Customers, select the partner, open the Sales & Purchase tab, and select the Fiscal Position.

Tip

 To view all partners at once instead of only customers, remove the Customer Invoices filter or use the** Contacts** application.

See also

- 

[ Taxes](../taxes.html)

- 

[B2B (tax excluded) and B2C (tax included) pricing](B2B_B2C.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/accounting/taxes/fiscal_positions.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](avatax.html)|
- [previous](vat_verification.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Taxes](../taxes.html)»
- [Fiscal positions (tax and account mapping)]()