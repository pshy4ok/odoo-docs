> Source: https://www.odoo.com/documentation/19.0/applications/sales/sales/sales_quotations/optional_products.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/sales/sales_quotations/optional_products.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/sales/sales_quotations/optional_products.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/sales/sales_quotations/optional_products.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/sales/sales_quotations/optional_products.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/sales/sales_quotations/optional_products.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/sales/sales_quotations/optional_products.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/sales/sales_quotations/optional_products.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/sales/sales_quotations/optional_products.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/sales/sales_quotations/optional_products.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/sales/sales_quotations/optional_products.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/sales/sales_quotations/optional_products.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/sales/sales_quotations/optional_products.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/sales/sales_quotations/optional_products.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/sales/sales_quotations/optional_products.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/sales/sales_quotations/optional_products.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/sales/sales_quotations/optional_products.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/sales/sales_quotations/optional_products.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/sales/sales_quotations/optional_products.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/sales/sales_quotations/optional_products.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/sales/sales_quotations/optional_products.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](get_signature_to_validate.html)|
- [previous](margin.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Sales](../../sales.html)»
- [Sales quotations](../sales_quotations.html)»
- [Optional products]()

# Optional products[](#optional-products)

The use of optional products is a marketing strategy that involves the cross-selling of useful and related products alongside a desired core product. For instance, when a business configures optional products in their Odoo database, an eCommerce or Website customer could be suggested a mouse and keyboard or an extended warranty when they add a laptop to their shopping cart.

Optional products are automatically suggested during the quotation process whenever an associated core product is added to a quote. They are also suggested in eCommerce interactions when a customer adds an associated core product to their shopping cart.

Note

 Optional products differ from[ accessory and alternative products](../../../websites/ecommerce/configuration/products.html#ecommerce-products-cross-upselling)in terms of where they are displayed during the customer’s online shopping journey.

Optional products as they appear during the quotation process.[](#id1)

## Configuring optional products[](#configuring-optional-products)

With the Odoo** Sales** app, it is possible to add optional products directly to product forms. To add an optional product to a product form, navigate to Sales ‣ Products ‣ Products and choose a product.

Ensure that the product’s Sales checkbox is checked and click the Sales tab. Under Upsell & Cross-sell heading, the Optional Products drop-down menu allows for optional products to be set. Products will be displayed in alphabetical order. If the desired product isn’t readily visible, type its name in the field to bring it up, then select it to add it as an optional product.

To delete an optional product from the product form, simply click the**(Delete)icon.

Additional products can also be added to a core product by clicking Search more…. This opens the Search: Optional Products form, which displays all products in the catalog and includes the New button to create a new product. Multiple products may be selected as optional products at once when using this form by clicking their checkboxes and then clicking Select.

## Setting optional product sections in quotations[](#setting-optional-product-sections-in-quotations)

When developing a quotation for customers, entire sections of the quotation can be set as optional products, even if they haven’t been configured in the product form. To create a section, click the Add a section link and enter its desired name in the Enter a description field. Click the**(drop-down menu)and choose** Set Optional.

Once a section is set to optional, the font color changes to reflect its status. All products within that section default to a quantity of` 0`, ensuring they are not included in the total cost automatically. Both portal users (such as customers or vendors) and employees with access to create quotations and sales orders can update these quantities. Once a quantity is set to` 1` or more, the product is added to the quote total.

Once an optional product section has been created in a quotation, users who have been[ granted portal access](../../../general/users/user_portals/portal_access.html)can interact with the quotation there. They can view the quotation and decide whether or not to add the optional products to their final sales order.

See also

[ Quotation templates](quote_template.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/sales/sales_quotations/optional_products.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](get_signature_to_validate.html)|
- [previous](margin.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Sales](../../sales.html)»
- [Sales quotations](../sales_quotations.html)»
- [Optional products]()