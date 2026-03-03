> Source: https://www.odoo.com/documentation/19.0/applications/websites/ecommerce/configuration/prices.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/websites/ecommerce/configuration/prices.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/websites/ecommerce/configuration/prices.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/websites/ecommerce/configuration/prices.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/websites/ecommerce/configuration/prices.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/websites/ecommerce/configuration/prices.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/websites/ecommerce/configuration/prices.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/websites/ecommerce/configuration/prices.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/websites/ecommerce/configuration/prices.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/websites/ecommerce/configuration/prices.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/websites/ecommerce/configuration/prices.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/websites/ecommerce/configuration/prices.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/websites/ecommerce/configuration/prices.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/websites/ecommerce/configuration/prices.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/websites/ecommerce/configuration/prices.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/websites/ecommerce/configuration/prices.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/websites/ecommerce/configuration/prices.html)

- [Master](https://www.odoo.com/documentation/master/applications/websites/ecommerce/configuration/prices.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/websites/ecommerce/configuration/prices.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/websites/ecommerce/configuration/prices.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/websites/ecommerce/configuration/prices.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](customer_accounts.html)|
- [previous](categories_variants.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Websites](../../../websites.html)»
- [eCommerce](../../ecommerce.html)»
- [Configuration](../configuration.html)»
- [Prices]()

# Prices[](#prices)

Odoo offers multiple options to configure prices on the e-commerce. For example, you can apply[ prices per unit](#ecommerce-prices-price-per-unit), offer[ discounts](#ecommerce-prices-discounts), and set up[ pricelists](#ecommerce-prices-pricelists).

## Taxes[](#taxes)

To add a tax on a product, you can either set a tax in the Sales Taxes field of the product form or use[ fiscal positions](../../../finance/accounting/taxes/fiscal_positions.html).

See also

- 

[ Taxes](../../../finance/accounting/taxes.html)

- 

[AvaTax integration](../../../finance/accounting/taxes/avatax.html)

Choosing the displayed price tax usually depends on a country’s regulations or the type of customers ([B2B vs. B2C](b2b_b2c.html)). To select the type of price displayed, go to Website ‣ Configuration ‣ Settings, select the website, scroll down to the eCommerce section, and under Display Product Prices select between:

- 

Tax Excluded: the price displayed on the website is tax-excluded, and the tax is computed at the[ order summary](../checkout.html#ecommerce-checkout-review-order)step;

- 

Tax Included: the price displayed on the website is tax-included.

Note

 This setting is website-specific and can therefore be configured independently for every website in the database.

Tip

- 

 Switch the[ Tax indication](../ecommerce_design/product_page.html#ecommerce-design-product-page-customization)toggle on in the website editor to explicitly indicate if the price is` Tax excluded` or` Tax included` on the[ product page](../ecommerce_design/product_page.html).

- 

Enable specific[ B2B fields](b2b_b2c.html#ecommerce-b2b-b2c-b2b-fields)in the[ delivery step](../checkout.html#ecommerce-checkout-delivery)during the checkout using the[ website editor](../../website/web_design.html).

## Price per unit[](#price-per-unit)

To display a[ price per unit](../../../inventory_and_mrp/inventory/product_management/configure/uom.html)alongside the sales price on the product page, follow these steps:

- 

Go to Website ‣ Configuration ‣ Settings, scroll to the eCommerce section, and enable Product Reference Price.

- 

[Navigate to the product form](products.html#ecommerce-products-product-creation).

- 

Set the product’s Sales Price and select the unit (e.g.,Units).

- 

In the Base Unit Count field, enter the number of units in the product, then select the relevant unit from the dropdown list.

Example

 Imagine you want to sell a 2-liter bucket of paint for $60, i.e., $30 per liter.

The price per units, in this case per liter, is shown next to the sales price on the product page.

Note

 The price per unit may be mandatory in some countries.

See also

[ Units of measure](../../../inventory_and_mrp/inventory/product_management/configure/uom.html)

## Pricelists[](#pricelists)

Pricelists in Odoo allow to manage flexible pricing rules and to offer different prices and discounts based on currencies, time periods, purchase volumes,[customers’ location](#ecommerce-prices-geoip), and/or customer type. To enable pricelists for eCommerce, go to Website ‣ Configuration ‣ Settings, scroll down to the eCommerce section, enable Pricelists, and Save. Then, click Pricelists or go to Website ‣ eCommerce ‣ Pricelists and[ configure](../../../sales/sales/products_prices/prices/pricing.html#sales-products-pricelist-configuration)the relevant pricelists.

In the Ecommerce tab, configure options specific to online sales, such as assigning a Website to a pricelist, allowing customers to[ select it](#ecommerce-prices-selectable-pricelists), and/or adding an[ E-commerce Promotional Code](#ecommerce-prices-promotional-code).

Tip

- 

 If you are using several websites and you want to use the same pricelist on several of them, you need to duplicate the pricelist for each website. If you do not assign any website, the pricelist will not be used, unless it is[ selectable](#ecommerce-prices-selectable-pricelists).

- 

Pricelists can also be[ assigned to a specific customer](../../../sales/sales/products_prices/prices/pricing.html#sales-products-customer-pricelist-application).

Note

- 

 When pricelists are enabled in the Sales app, they are automatically enabled in the eCommerce app, and vice versa.

- 

In the list of pricelists, order the pricelists by priority: the first takes precedence over the second, the second over the third, and so on.

- 

It is also possible to create specific pricelists for[ variants](../../../sales/sales/products_prices/products/variants.html#products-variants-configure-variants).

See also

[ Pricelists](../../../sales/sales/products_prices/prices/pricing.html)

### Selectable pricelists[](#selectable-pricelists)

Selectable pricelists are useful, for example, when selling products in[ multiple currencies](../../../sales/sales/products_prices/prices/currencies.html)and allow customers to choose a pricelist using the catalog’s pricelist selector located next to the[ search bar](../ecommerce_design/catalog.html#ecommerce-catalog-toolbar-and-filters).

To make a pricelist selectable, enable Selectable.

Note

- 

 If a pricelist is designated as Selectable, and is not assigned to a specific website, then the pricelist is selectable on** all** websites.

- 

If a pricelist does* not* appear in the selector, it may be due to the following situations:

  - 

Only one pricelist is defined as Selectable and the[ contact has a pricelist assigned](../../../sales/sales/products_prices/prices/pricing.html#sales-products-customer-pricelist-application).

  - 

Multiple selectable pricelists exist, but only those matching the customer’s[ country group](#ecommerce-prices-country-groups)are shown. It is strongly recommended to disable the Selectable option when using pricelists with country groups on the e-commerce.

See also

[ Currency-specific pricelists](../../../sales/sales/products_prices/prices/currencies.html#sales-products-currencies-currency-specific-pricelists)

### GeoIP & country groups[](#geoip-country-groups)

It is possible to display a specific pricelist based on the visitor’s location and IP address by assigning[ country groups](#ecommerce-prices-country-groups)to pricelists.

To do so,[navigate to the relevant pricelist form](#ecommerce-prices-pricelists)and select the appropriate Country Groups. Create or edit as many pricelists for specific regions as needed. For instance, select European Union to apply the pricelist to all EU member states.

To create a new country group, click Search more in the dropdown list, then New. Add a Group Name and select the relevant Countries. Use[ Custom filters](../../../essentials/search.html#search-custom-filters)if needed.

Note

 Each country group must contain at least one country.

Example

 Use the following filter if you want to add all non-EU countries to the country group.

`Country Groups`+`is not equal to`+`European Union`

 Important

- 

 When using GeoIP to determine the appropriate pricelist,**all** pricelists used on the e-commerce must have a country group assigned.

- 

It is strongly recommended to disable the Selectable option when using pricelists with country groups. Indeed, all pricelists with the relevant country group are automatically applied to the catalog but if one of them is marked as[ Selectable](#ecommerce-prices-selectable-pricelists), the others will disappear as soon as customers select the selectable pricelist.

Example

 Imagine you create three pricelists:

  - 

`EU regular prices` with the` EU` country group assigned

  - 

` EU prices with discounts` with the` EU` country group assigned

  - 

` US prices` with the` US` country group assigned

 If the Selectable option is enabled for` EU regular prices` and` US prices`, and the customer is from the European Union, only the pricelists` EU regular prices` and` EU prices with discounts` will be available. However, since the` EU prices with discount` list is not selectable, it will disappear once the customer selects the` EU regular prices` list and prices will be displayed based on the` EU regular prices` pricelist on the catalog.

### Pricelist application[](#pricelist-application)

On the e-commerce, the* default* pricelist is automatically selected for public, non-logged in users when no country group is assigned. If[ GeoIP and country groups](#ecommerce-prices-geoip)are used, public users see the pricelist of their country group by default.[Logged-in users](customer_accounts.html#ecommerce-customer-accounts-shop-access)with[ assigned pricelists](../../../sales/sales/products_prices/prices/pricing.html#sales-products-customer-pricelist-application)see the assigned pricelist by default** if it is assigned to the website** they are visiting. If not, the website’s default pricelist is applied (i.e., the first available pricelist assigned to the website and without a country group, following the sequence order).

Assigned pricelists take precedence over country-based pricelists, when applicable, unless the assigned pricelist is linked to a different country group.

Example

 A customer from the United States visits the website. They do not have a portal account. The United States pricelist is applied.

A different visitor, also from the United States, has the Loyal Customer Discount pricelist assigned in their contact form. This assignment takes precedence over the country group assignation, so the Loyal Customer Discount is applied.

## Discounts[](#discounts)

### Discounts programs[](#discounts-programs)

To enable[ discount programs](../../../sales/sales/products_prices/loyalty_discount.html)for your e-commerce, go to Website ‣ Configuration ‣ Settings, scroll down to the eCommerce section, and enable the Discounts, Loyalty & Gift Card feature.

[Configure](../../../sales/sales/products_prices/loyalty_discount.html#sales-products-loyalty-programs)the discount program, make sure the Website option is enabled, and add the relevant[ Pricelist](#ecommerce-prices-pricelists)and Website on the program form, if needed.

### Permanent product discount[](#permanent-product-discount)

If the price of a specific product has been permanently reduced, the strikethrough strategy is commonly used. This involves showing the new discounted price, with the original price crossed out alongside it.

To display a permanently discounted price, navigate to Website ‣ Configuration ‣ Settings, scroll down to the eCommerce, enable the Comparison Price option, and Save. Then,[go to the product form](products.html#ecommerce-products-product-creation), enter the new (discounted) price in the Sales Price field and the original one (strikethrough) in the Compare to Price field.

Note

 The Compare to Price field must contain a price that is higher than the Sales Price for the original price to appear with a strikethrough.

Important

 The Compare to Price is not displayed if discounted pricelists apply. If you want to use the Compare to price with another discount, configure a pricelist with a[ promotional code](#ecommerce-prices-promotional-code).

### Discounted pricelists[](#discounted-pricelists)

It is also possible to create[ pricelists with discounts](../../../sales/sales/products_prices/prices/pricing.html#sales-products-price-rules). To do so,[create a pricelist](../../../sales/sales/products_prices/prices/pricing.html#sales-products-pricelist-configuration)and[ configure the discount](../../../sales/sales/products_prices/prices/pricing.html#sales-products-price-rules).

If a[ pricelist](#ecommerce-prices-pricelists)contains a[ Discount](../../../sales/sales/products_prices/prices/pricing.html#sales-products-price-rules)price type, the price is striked through for applicable customers, even if the[ Comparison Price](#ecommerce-prices-permanent-discounts)feature has not been enabled.

Note

 If using pricelists with[ country groups](#ecommerce-prices-geoip), the discounted pricelist must be assigned the same country group as the one used for the non-discounted pricelist.

### E-commerce promotional code[](#e-commerce-promotional-code)

To offer a discounted pricelist for customers with a specific discount code, access the relevant[ pricelist form](#ecommerce-prices-pricelists), go to the Ecommerce tab, and add an E-commerce Promotional Code, e.g.,`SUMMERSALE10%`. Then, go to the Sales Price tab, click Add a line, and[ configure the discount](../../../sales/sales/products_prices/prices/pricing.html#sales-products-price-rules). When a customer inserts the code during the[ checkout process](../checkout.html#ecommerce-checkout-review-order), this discount is granted according to the Sales Price configuration.

Note

 Make sure that the[ Promo Code](../checkout.html#ecommerce-checkout-review-order)option in the website editor is enabled and, if using[ country groups](#ecommerce-prices-country-groups), that the discounted pricelist has the same country group assigned as the non-discounted pricelist.

## Hide prices[](#hide-prices)

Some businesses, such as[ B2B shops](b2b_b2c.html#ecommerce-b2b-b2c-prices)or companies that sell luxury or custom items, often prefer to showcase their products online without displaying their prices.

To hide product prices on the e-commerce, go to Website ‣ Configuration ‣ Settings, enable Prevent Sale of Zero Priced Product in the eCommerce section, and enter a redirect URL in the Button URL field. The Add to Cart button on the product page is then replaced by a Contact us button, which can be[ customized](../checkout.html#ecommerce-checkout-prevent-sale)if needed.

After enabling this feature, either set the price to` 0` for all desired products or create a[ pricelist](#ecommerce-prices-pricelists)with all product prices set to` 0`. Ensure the pricelist is assigned to the correct website and is listed first among the website’s pricelists.

Tip

- 

 Ensure no pricelist used on the e-commerce has been marked as Selectable to prevent accidentally displaying the zero-priced pricelist.

- 

To hide prices from public visitors while keeping them visible to logged-in customers, create a zero-priced pricelist to be used for non-logged-in customers and[ assign](../../../sales/sales/products_prices/prices/pricing.html#sales-products-customer-pricelist-application)a regular pricelist (with actual prices) to customers with[ portal access](../../../general/users/user_portals/portal_access.html).

See also

[ Customer accounts](customer_accounts.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/websites/ecommerce/configuration/prices.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](customer_accounts.html)|
- [previous](categories_variants.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Websites](../../../websites.html)»
- [eCommerce](../../ecommerce.html)»
- [Configuration](../configuration.html)»
- [Prices]()