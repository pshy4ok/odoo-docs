> Source: https://www.odoo.com/documentation/19.0/applications/finance/accounting/taxes.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/accounting/taxes.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/accounting/taxes.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/accounting/taxes.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/accounting/taxes.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/accounting/taxes.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/accounting/taxes.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/accounting/taxes.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/accounting/taxes.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/accounting/taxes.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/accounting/taxes.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/accounting/taxes.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/accounting/taxes.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/accounting/taxes.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/accounting/taxes.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/accounting/taxes.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/accounting/taxes.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/accounting/taxes.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/accounting/taxes.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/accounting/taxes.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/accounting/taxes.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](taxes/cash_basis.html)|
- [previous](get_started/tax_units.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Accounting and Invoicing](../accounting.html)»
- [Taxes]()

# Taxes[](#taxes)

Tax regulations generally require companies to compute tax amounts on sales, keep a record of accumulated tax debit and credit, and periodically file this information in tax returns.

## Overview[](#overview)

In general, managing taxes in Odoo involves the following steps:

- 

Taxes are added on individual lines of documents created via the Sales, Purchase, Accounting, and Point of Sale apps.

- 

Odoo automatically computes tax amounts on the documents.

- 

On accounting documents, Odoo generates journal items to keep track of tax debit and tax credit.

- 

The total base, tax debit, and tax credit for a period can be viewed in the tax return report and used to file a tax return.

### Taxes on sales and purchases[](#taxes-on-sales-and-purchases)

Most sales and purchase documents have a Taxes field where taxes can be applied to individual lines. This includes[ invoices](customer_invoices.html)and[ vendor bills](vendor_bills.html)in the Accounting app,[sales quotations](../../sales/sales/sales_quotations.html)in the Sales app, and[ purchase orders](../../inventory_and_mrp/purchase/manage_deals/rfq.html)in the Purchase app.

Note

 When adding a product to a sale or purchase line, the taxes[ assigned to the product](#taxes-product)are automatically applied to the line.

In the[ Point of Sale](../../sales/point_of_sale.html)app, the taxes[ assigned to the products](#taxes-product)are applied directly to the order and cannot be changed except by a[ fiscal position](taxes/fiscal_positions.html).

### Automatic computation of tax amounts[](#automatic-computation-of-tax-amounts)

Applying a tax to a sale or purchase line allows Odoo to automatically compute the tax amount based on the sale or purchase line’s subtotal and the tax’s configuration. The details of the computation are explained in the[ Tax computation documentation](taxes/tax_computation.html).

### Automatic generation of tax journal items[](#automatic-generation-of-tax-journal-items)

Upon applying a tax on an[ invoice](customer_invoices.html)or[ vendor bill](vendor_bills.html), a tax payable journal item is automatically generated with the tax amount. This keeps track of the tax debit or credit associated with the transaction.

Furthermore, the tax amount is added to the amount due on the receivable or payable journal item.

Finally,[Tax Grids](reporting/tax_returns.html#accounting-tax-returns-tax-grids)are added both to the automatically created tax payable journal item and to the invoice line on which the tax is applied. These tags are used to retrieve the journal items corresponding to the tax’s base and tax amount in the[ Tax Return](reporting/tax_returns.html)report.

Note

 If[ Cash Basis](taxes/cash_basis.html)is enabled, upon reconciling the invoice or vendor bill with the payment, an additional journal entry is created to represent the creation of the tax debit or credit at that point in time.

### Filing tax returns[](#filing-tax-returns)

The[ Tax Return](reporting/tax_returns.html)report aggregates the base and tax amounts from invoices and vendor bills over a given period and presents it in a format tailored to the[ fiscal localization](../fiscal_localizations.html).

The amounts presented in the tax return report can be used to complete tax declarations that need to be periodically submitted to the government. In most cases, there is a one-to-one correspondence between the lines of the tax return and the official tax declaration, allowing amounts to simply be copied from one to the other.

## Basic tax configuration[](#basic-tax-configuration)

Follow these basic steps to set up taxes:

- 

Enable any relevant[ company-wide options](#taxes-configuration-company).

- 

Activate any needed[ pre-configured taxes](#taxes-list-activation).

- 

Assign taxes on your[ products](#taxes-product).

### Company-wide options[](#company-wide-options)

To access these configuration options, go to Accounting ‣ Configuration ‣ Settings and scroll down to Taxes.

#### Default taxes[](#default-taxes)

The default Sales Tax and Purchase Tax are automatically set on products when creating new products.

If[ Accounting Firms](../accounting.html#accounting-fiduciaries)mode is enabled, the default sales tax is automatically set on new invoice lines, and the default purchase tax is automatically set on new vendor bill lines.

Prices can be changed to Tax Included to treat all taxes as[ tax included](taxes/tax_computation.html#taxes-included-in-price)by default. This would be appropriate if all of a company’s pricing is done tax-included. If only some of a company’s pricing is tax-included, individual taxes can be set as Tax Included.

#### EU intra-community distance selling[](#eu-intra-community-distance-selling)

Activate this option if you are based in the EU and sell to consumers in other EU countries to apply local VAT rates.

See also

[ EU intra-community distance selling](taxes/eu_distance_selling.html)

#### Cash basis[](#cash-basis)

Activate this option if taxes must be accounted for on a cash rather than accruals basis. Some countries mandate cash basis accounting; in that case, this option will be activated by default by the[ fiscal localization package](../fiscal_localizations.html).

See also

[ Cash basis](taxes/cash_basis.html)

### Activate pre-configured taxes[](#activate-pre-configured-taxes)

The list of taxes can be accessed by going to Accounting ‣ Configuration ‣ Taxes.

Generally, inactive taxes are created for most sales tax rates by the[ fiscal localization](../fiscal_localizations.html)package, but only the main tax rate is active by default. To activate an inactive tax, click the toggle in the Active column.

### Assign taxes on products[](#assign-taxes-on-products)

To configure the taxes used for each product, go to Accounting ‣ Customers ‣ Products, select the product to configure, and fill the Sales Taxes and Purchase Taxes fields. These taxes are automatically applied when adding the product to an invoice, vendor bill, sales order, purchase order, or point of sale order.

Tip

 Use the[ Default Taxes](#taxes-default)company-wide setting to automatically fill these fields on new products.

## Advanced tax configuration[](#advanced-tax-configuration)

The following aspects of a tax can be customized:

- 

How the tax[ appears in the backend](#taxes-configuration-back-end)

- 

How the tax[ appears to customers](#taxes-configuration-customer)

- 

The details of the[ tax computation](taxes/tax_computation.html)

- 

How tax payable journal items are[ created](#taxes-definition-tab)

- 

How to configure the tax to[ replace](#taxes-tax-mapping)other taxes according to[ fiscal positions](taxes/fiscal_positions.html).

To open a tax’s configuration, go to Accounting ‣ Configuration ‣ Taxes, then click the tax name.

### Configure backend appearance and availability[](#configure-backend-appearance-and-availability)

The following options determine how a tax is displayed to users in the Odoo back-end.

#### Tax name[](#tax-name)

The Tax Name appears for backend users in the Taxes field in[ sales orders](../../sales/sales.html),[invoices](customer_invoices.html), product forms, etc.

#### Tax type[](#tax-type)

The Tax Type determines where the tax is available to be selected.

- 

**Sales**: Customer invoices, product customer taxes, etc.

- 

**Purchase**: Vendor bills, product vendor taxes, etc.

- 

**None**

 Tip

 Use None for taxes that you want to include in a[ Group of Taxes](taxes/tax_computation.html#taxes-computation)but that you do not want to list along with other sales or purchase taxes.

#### Tax scope[](#tax-scope)

The Tax Scope restricts the use of taxes to a type of product, either** goods** or** services**.

#### Description[](#description)

The Description can be edited for the purpose of internal documentation.

### Configure how the tax appears to customers[](#configure-how-the-tax-appears-to-customers)

#### Label on invoices[](#label-on-invoices)

The Label on Invoices appears on invoice lines in invoice PDFs and on the customer portal.

#### Tax group[](#tax-group)

The Tax Group is shown in the totals section of the invoice, in invoice PDFs and on the customer portal. Multiple taxes that belong to the same tax group are aggregated together into a single tax amount.

### Configure how tax journal items are created[](#configure-how-tax-journal-items-are-created)

The Distribution for Invoices and Distribution for Refunds sections control the generation of tax payable journal items in invoices and credit notes, respectively. They also determine which[ tax grids](reporting/tax_returns.html#accounting-tax-returns-tax-grids)are set on invoice lines when this tax is applied.

Each of these sections should contain one Base line, one or more% of tax lines amounting to 100% (e.g. one 100% line, or two 50% lines), and optionally, one or more% of tax lines amounting to -100.00%.

The Base line can have one or more Tax Grids set, which are added to the invoice line on which the tax is applied.

The% of tax lines control the creation of tax payable journal items. The tax amount is distributed according to the percentages on these lines, and each line is then used as a template to create a tax payable journal item with the same Account and Tax Grids. If the Account is not specified, it defaults to the account of the original invoice line on which the tax is applied.

Typical cases include:

- 

one 100% of tax line: this is the most common case where the tax amount should appear on a single tax payable journal item.

- 

one 100% of tax and one-100% of tax line: this is appropriate if the tax simultaneously generates both a tax debit and a tax credit which cancel each other out (e.g. EU intra-community reverse-charge VAT).

- 

one 50% of tax line that specifies a tax payable account and another 50% of tax line that does not specify an account: this is appropriate for partially deductible purchase VAT, where part of the tax must be considered an expense rather than a tax credit asset that can offset tax liability.

### Tax mapping[](#tax-mapping)

Taxes can be combined with[ fiscal positions](taxes/fiscal_positions.html)to map taxes to each other so that the correct tax is applied based on the customer’s or vendor’s location and business type.

When configuring a tax, leave the Fiscal Position field blank to make the tax immediately available across all fiscal positions, or select specific fiscal positions where this tax should be used to replace other taxes with it. If one or more fiscal positions are selected, use the Replaces field to select all of the taxes that this tax should replace for the selected fiscal position(s).

To replace one tax with multiple other taxes, configure each of the replacement taxes to replace the default product tax.

Example

 As a sales tax, the 0% Exports tax applies to quotations, sales orders, and invoices that use the Foreign Trade fiscal position. On those records, any time that the 15%tax would be used, the 0% Exports tax is used instead.

Note

 Since the first fiscal position in the sequence is considered the company’s default, the taxes set on products are expected to be used with that fiscal position, so the Replaces field is not displayed on it.

Tip

 To more easily view which taxes are replaced, use the** adjust settings in the taxes list view and display the Replaces field.

Note

 Tax mapping only works with[ active](#taxes-list-activation)taxes.

## Extra taxes[](#extra-taxes)

“Extra taxes” is a broad term referring to additional taxes beyond the standard or basic taxes imposed by governments. These extra taxes can be** luxury** taxes,**environmental** taxes,**import** or** export duties** taxes, etc.

Note

 The method to compute these taxes varies across different countries. We recommend consulting your country’s regulations to understand how to calculate them for your business.

To compute an extra tax in Odoo,[create a tax](#taxes-configuration), enter a tax name, select a[ Tax Computation](#taxes-configuration), set an Amount, and in the Advanced Options tab, enable Affect Base of Subsequent Taxes. Then, drag and drop the taxes in the[ order they should be computed](taxes/tax_computation.html#taxes-base-subsequent).

Example

- 

 In Belgium, the formula to compute an environmental tax is:`(product price+environmental tax)x sales tax`. Therefore, our environmental tax has to come* before* the sales tax in the computation sequence.

- 

In our case, we created a 5% environmental tax (Ecotax) and put it* before* the Belgian base tax of 21%.

See also

- 

[ Tax computation](taxes/tax_computation.html)

- 

[Fiscal positions (tax and account mapping)](taxes/fiscal_positions.html)

- 

[B2B (tax excluded) and B2C (tax included) pricing](taxes/B2B_B2C.html)

- 

[Tax return (VAT report)](reporting/tax_returns.html)

- [Cash basis taxes](taxes/cash_basis.html)
- [Tax computation](taxes/tax_computation.html)
- [Withholding taxes](taxes/retention.html)
- [VAT numbers verification (VIES)](taxes/vat_verification.html)
- [Fiscal positions (tax and account mapping)](taxes/fiscal_positions.html)
- [AvaTax integration](taxes/avatax.html)
  - [AvaTax use](taxes/avatax/avatax_use.html)
  - [Avalara (Avatax) portal](taxes/avatax/avalara_portal.html)
- [EU intra-community distance selling](taxes/eu_distance_selling.html)
- [B2B (tax excluded) and B2C (tax included) pricing](taxes/B2B_B2C.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/accounting/taxes.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](taxes/cash_basis.html)|
- [previous](get_started/tax_units.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Accounting and Invoicing](../accounting.html)»
- [Taxes]()