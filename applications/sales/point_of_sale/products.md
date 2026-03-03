> Source: https://www.odoo.com/documentation/19.0/applications/sales/point_of_sale/products.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/point_of_sale/products.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/point_of_sale/products.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/point_of_sale/products.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/point_of_sale/products.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/point_of_sale/products.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/point_of_sale/products.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/point_of_sale/products.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/point_of_sale/products.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/point_of_sale/products.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/point_of_sale/products.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/point_of_sale/products.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/point_of_sale/products.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/point_of_sale/products.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/point_of_sale/products.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/point_of_sale/products.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/point_of_sale/products.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/point_of_sale/products.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/point_of_sale/products.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/point_of_sale/products.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/point_of_sale/products.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](configuration.html)|
- [previous](use/pos_invoices.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Sales](../../sales.html)»
- [Point of Sale](../point_of_sale.html)»
- [Products]()

# Products[](#products)

Products can be created from the backend or the POS interface. To manage products from the backend, go to Point of Sale ‣ Products ‣ Products. Click New to create a product, or open an existing one to edit it. Update the fields as needed and ensure the Point of Sale checkbox is enabled at the top of the form.

To create products from the POS interface, access the POS register, click the**(hamburger menu) icon, then Create Product. Enter the product details in the pop-up window and click Save. The product is immediately available in the register.

To update an existing product from the POS register, long-click a product to open the information pop-up, and click Edit. Change the necessary product details and click Save to return to the POS register.

See also

[ Product creation (video tutorial)](https://youtu.be/b5eVusXHEvg?si=Xn3EBMmRfJ35mqyu)

## POS product categories[](#pos-product-categories)

POS product categories are used to organize products in the POS register.

To manage POS categories, follow these steps:

- 

Navigate to Point of Sale ‣ Configuration ‣ PoS Product Categories.

- 

Click New to create a category or click an existing one to update it.

- 

Classify and build a hierarchy between categories: Associate a category with a parent category by filling in the Parent Category field. A parent category groups one or more child categories (e.g., use` Drinks` to group` Hot beverages` and` Soft drinks`).

Once POS product categories are created, assign them to specific products:

- 

Go to Point of Sale ‣ Products ‣ Products and open a product form.

- 

Navigate to the Point of Sale tab and fill in the Category field with one or multiple POS categories.

To limit the categories displayed on the POS register, navigate to the[ POS settings](use.html#pos-use-settings)and select the relevant categories in the Restrict Categories field under the Product & PoS categories section.

## Product combos[](#product-combos)

A product combo is a bundle of multiple products sold together as a unit. Each product combo consists of multiple categories, known as[ combo choices](#pos-products-combo-choices), and each combo choice contains several items. When purchasing a product combo, customers can select one or more items from each combo choice.

Example

 A burger menu is offered as a product combo including three combo choices: one burger, one drink, and one portion of fries. For each combo choice, customers select one item from the available options (e.g., cheeseburger or chicken burger; soda or water; regular or large fries).

See also

[ Product combos (video tutorial)](https://youtu.be/H8e2CakLhaQ?si=yjPbvYkj00K7OP3q)

### Combo choice creation[](#combo-choice-creation)

To create the combo choices that will be added to the[ product combo](#pos-products-combo-creation), follow the next steps:

- 

Go to Point of Sale ‣ Products ‣ Combo Choices and click New.

- 

Enter a name for the Combo Choice.

- 

Set the maximum selectable items for the combo choice using the Maximum items field.

- 

Set the number of items included in the combo choice using the Includes items field.

- 

Click Add a line under the Options section to add the products that constitute the Combo Choices.

- 

If needed, click a product to add an Extra Price.

Combo Price vs. Extra Price

- 

 The Combo Price field shows the price applied to any additional product a customer might select (i.e., when the Maximum items field is set to` 2` or higher). This price is automatically calculated based on the price of the least expensive product defined in the Combo Choice.

- 

The Extra Price field is used to set an additional charge for a specific product in the combo choice, e.g., to cover higher costs or encourage upselling. This extra price is applied each time a customer selects that product within the combo choice.

### Product combo creation[](#product-combo-creation)

To create a specific product that contains[ combo choices](#pos-products-combo-choices), follow the next steps:

- 

Go to Point of Sale ‣ Products ‣ Products and click New.

- 

Enter a product name.

- 

Set the Product Type to Combo and select the relevant[ Combo Choices](#pos-products-combo-choices).

- 

Add a Sales Price.

- 

Optionally, click the Point of Sale tab to select the preferred Category.

See also

[ Product variants](../sales/products_prices/products/variants.html)

### Combo application[](#combo-application)

To apply combos, follow these steps:

- 

Open the[ POS register](use.html#pos-use-open-register).

- 

Click the desired product combo, and select the preferred items for each combo choice.

- 

Click Add to order.

- 

Continue with the order process.

Note

 The total price of the product combo, as displayed in the[ POS register](use.html#pos-use-open-register), is based on the Sales Price defined on the[ product combo’s form](#pos-products-combo-creation). Selecting several products in the combo choices and selecting a product with an Extra Price influences the total price.

Example

 The Office Combo has a Sales Price of** 300**€ and offers a selection of chairs and desks. The combo choice for chairs includes a conference chair, an office chair, and an armchair with a maximum selectable amount set to 2. The Combo Price for the chair combo choice is** 35**€ per added item because the conference chair is the least expensive product. The armchair has an Extra Price of** 100**€ because it is made of leather. Selecting the conference chair with the armchair increases the price of the Office Combo to** 435**€. Thus, selecting the armchair adds** 35**€ (Combo Price) +**100**€ (Extra Price).
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/point_of_sale/products.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](configuration.html)|
- [previous](use/pos_invoices.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Sales](../../sales.html)»
- [Point of Sale](../point_of_sale.html)»
- [Products]()