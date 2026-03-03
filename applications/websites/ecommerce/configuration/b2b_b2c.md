> Source: https://www.odoo.com/documentation/19.0/applications/websites/ecommerce/configuration/b2b_b2c.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/websites/ecommerce/configuration/b2b_b2c.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/websites/ecommerce/configuration/b2b_b2c.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/websites/ecommerce/configuration/b2b_b2c.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/websites/ecommerce/configuration/b2b_b2c.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/websites/ecommerce/configuration/b2b_b2c.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/websites/ecommerce/configuration/b2b_b2c.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/websites/ecommerce/configuration/b2b_b2c.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/websites/ecommerce/configuration/b2b_b2c.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/websites/ecommerce/configuration/b2b_b2c.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/websites/ecommerce/configuration/b2b_b2c.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/websites/ecommerce/configuration/b2b_b2c.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/websites/ecommerce/configuration/b2b_b2c.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/websites/ecommerce/configuration/b2b_b2c.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/websites/ecommerce/configuration/b2b_b2c.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/websites/ecommerce/configuration/b2b_b2c.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/websites/ecommerce/configuration/b2b_b2c.html)

- [Master](https://www.odoo.com/documentation/master/applications/websites/ecommerce/configuration/b2b_b2c.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/websites/ecommerce/configuration/b2b_b2c.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/websites/ecommerce/configuration/b2b_b2c.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/websites/ecommerce/configuration/b2b_b2c.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../ecommerce_design.html)|
- [previous](customer_accounts.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Websites](../../../websites.html)»
- [eCommerce](../../ecommerce.html)»
- [Configuration](../configuration.html)»
- [B2B and B2C]()

# B2B and B2C[](#b2b-and-b2c)

Odoo eCommerce is designed to fulfill the needs of both B2B and B2C companies. It allows you to configure[ prices](prices.html), manage[ access](customer_accounts.html)for specific customers, and[ customize the website](#ecommerce-b2b-b2c-multiple-websites)to support B2B, B2C, or both business models.

## Prices[](#prices)

While B2C businesses sell directly to the end consumer with a[ tax-included](prices.html#ecommerce-price-management-tax-display)price, B2B businesses usually[ exclude taxes](prices.html#ecommerce-price-management-tax-display)and may even prefer to hide prices altogether, showcasing only their products instead. To configure a B2B-specific online shop, make sure the[ Tax-Excluded](prices.html#ecommerce-prices-taxes)option is enabled, and complete the configuration to[ hide the pricing](prices.html#ecommerce-prices-hide-prices).

Tip

 To make sure that only customers with an[ account and granted access](customer_accounts.html#ecommerce-customer-accounts-account-creation)can see the prices, go to Website ‣ eCommerce ‣ Customers, click the**(dropdown)icon from the search bar, and select the Archived filter. Then click the Public user card, go to the Sales & Purchase tab, and add the zero-priced pricelist configured to[ cover all countries](prices.html#ecommerce-prices-country-groups). Keep the Public User contact Archived at all times. Website visitors now see the products without prices, while only customers with an[ account invitation](customer_accounts.html#ecommerce-customer-accounts-account-creation)and an assigned[ pricelist](prices.html#ecommerce-prices-pricelists)can view the pricing in the customer portal.

See also

- 

[ B2B (tax excluded) and B2C (tax included) pricing](../../../finance/accounting/taxes/B2B_B2C.html)

- 

[Discounts](prices.html#ecommerce-prices-discounts)

## Access request[](#access-request)

When running a B2B business, you usually[ hide the pricing](#ecommerce-b2b-b2c-prices)on the web shop and make it available for[ logged-in users](customer_accounts.html#ecommerce-customer-accounts-shop-access)only. To prevent anyone from signing up freely, set the[ Customer Account](customer_accounts.html#ecommerce-customer-accounts-account-creation)setting option to On invitation. To create a page where customers request access, open the[ website editor](../../website/web_design.html),[create a form](../../website/web_design/building_blocks.html#website-building-blocks-form), customize it, and in the Action field, select Create a customer.

Tip

 You can assign tags created on a contact form under Website ‣ Configuration ‣ Customers to identify what kind of customers have submitted the form. To do so, select a field in the form while in Edit mode, click the+ Field button under the Style tab, and set the field’s Type to Tags. Toggle the tags that should be automatically assigned when a customer fills in the form and set the field’s Visibility to Hidden.

When a customer submits the form, a new contact is automatically created in the database. The contact is assigned the first pricelist from the list of available pricelists, and, if applicable, the specified tags.

Submitted requests can be found under the Website ‣ eCommerce ‣ Customers. Select the customer you want to[ grant portal access](customer_accounts.html#ecommerce-customer-accounts-grant-access)to. Once done, the selected customer is able to view the B2B prices and products. Make sure the correct pricelist is assigned to their contact form.

Tip

- 

 It is also possible to hide the entire shop from the public using the[ Ecommerce Access](customer_accounts.html#ecommerce-customer-accounts-shop-access)setting and only make it available for logged-in customers.

- 

Configure the[ checkout policy](customer_accounts.html#ecommerce-customer-accounts-checkout-access)to allow/disallow guest checkout for B2C businesses.

- 

Enable the[ Shared Customer Accounts](customer_accounts.html#ecommerce-customer-accounts-multiple-websites)feature to allow customers to use the same account on[ all](#ecommerce-b2b-b2c-multiple-websites)your websites.

See also

[ Customer accounts](customer_accounts.html)

## Multiple websites[](#multiple-websites)

Settings are website-specific, which means it is possible to configure different behaviors for each website. For example, you can set up a B2C website that allows[ guest checkout](customer_accounts.html#ecommerce-customer-accounts-checkout-access)and displays[ tax-included prices](prices.html#ecommerce-price-management-tax-display), and a B2B website that requires[ sign-in](customer_accounts.html#ecommerce-customer-accounts-checkout-access)and shows[ tax-excluded prices](prices.html#ecommerce-price-management-tax-display). However, each[ pricelist](prices.html#ecommerce-prices-pricelists)can only be assigned to one website at a time. If you want to use the same pricelist on several websites, duplicate the pricelist and assign each copy to its corresponding website.

Tip

 If you are running a B2B and B2C business, we* strongly* recommend to create two[ separate websites](../../website/configuration/multi_website.html)and assign a[ zero-priced pricelist](#ecommerce-b2b-b2c-prices)to the B2B website and a regular pricelist to the B2C website. In case, you prefer using a single website, configure it using[ country groups](prices.html#ecommerce-prices-country-groups)and assigning[ pricelists](prices.html#ecommerce-prices-pricelists)to customers, and deactivate the[ Selectable](prices.html#ecommerce-prices-selectable-pricelists)option.

## Additional features[](#additional-features)

### Invoice[](#invoice)

Depending on the type of business (B2B or B2C), you might want to issue an invoice. An invoice can either be generated automatically (for B2B) or on demand of the customer (for B2C). This process can be automated if (and when) the online payment is[ confirmed](../order_handling.html#ecommerce-handling-sales). To automate invoicing, enable the[ Automatic Invoice](../order_handling.html#ecommerce-handling-invoices)setting. If this feature has not been enabled, the customer only receives an order confirmation.

### B2B fields at checkout[](#b2b-fields-at-checkout)

On the Order summary page, open the[ website editor](../../website/web_design.html), go to the Style tab, and toggle the Show B2B Fields switch to display B2B-specific additional fields like VAT or Company Name during the[ delivery](../checkout.html#ecommerce-checkout-delivery)step.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/websites/ecommerce/configuration/b2b_b2c.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../ecommerce_design.html)|
- [previous](customer_accounts.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Websites](../../../websites.html)»
- [eCommerce](../../ecommerce.html)»
- [Configuration](../configuration.html)»
- [B2B and B2C]()