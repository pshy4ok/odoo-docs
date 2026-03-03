> Source: https://www.odoo.com/documentation/19.0/applications/sales/point_of_sale/pricing/electronic_labels.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/point_of_sale/pricing/electronic_labels.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/point_of_sale/pricing/electronic_labels.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/point_of_sale/pricing/electronic_labels.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/point_of_sale/pricing/electronic_labels.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/point_of_sale/pricing/electronic_labels.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/point_of_sale/pricing/electronic_labels.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/point_of_sale/pricing/electronic_labels.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/point_of_sale/pricing/electronic_labels.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/point_of_sale/pricing/electronic_labels.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/point_of_sale/pricing/electronic_labels.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/point_of_sale/pricing/electronic_labels.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/point_of_sale/pricing/electronic_labels.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/point_of_sale/pricing/electronic_labels.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/point_of_sale/pricing/electronic_labels.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/point_of_sale/pricing/electronic_labels.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/point_of_sale/pricing/electronic_labels.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/point_of_sale/pricing/electronic_labels.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/point_of_sale/pricing/electronic_labels.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/point_of_sale/pricing/electronic_labels.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/point_of_sale/pricing/electronic_labels.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../payment_methods.html)|
- [previous](cash_rounding.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Point of Sale](../../point_of_sale.html)»
- [Pricing features](../pricing.html)»
- [Electronic shelf labels]()

# Electronic shelf labels[](#electronic-shelf-labels)

Electronic shelf labels allow you to display product information like prices and barcodes on store shelves and to synchronize them remotely from the backend. This removes the need to print new labels when product information changes.

Note

 Odoo uses electronic labels from[ Pricer](https://www.pricer.com/).

## Configuration[](#configuration)

### Pricer setup[](#pricer-setup)

- 

[Get in touch with Pricer](https://www.pricer.com/contact)to create and configure your Pricer account.

- 

Create your stores: one pricer store equates to one physical store.

- 

Link as many transceivers as needed to the Pricer store(s).

- 

Create the following variables to share product information between your Odoo database system and Pricer. These variables act like placeholders on the label template.

  - 

`itemId`: this holds the unique internal identifier assigned to each product

  - 

` itemName`: the actual name of the product

  - 

` price`: the selling price of the product, including any applicable taxes

  - 

` presentation`: the template name used in Pricer for displaying the product information on the label

  - 

` currency`: the currency of your company (e.g., USD, EUR)

  - 

`barcode`: the barcode number associated with each product

 Important

 The names for these variables must be** identical** in your Pricer database.

- 

Create a template named` NORMAL`. This template is used to display information on your digital tags.

Once your account, stores, variables, and template are configured on Pricer, you can proceed with the setup of your Odoo database.

Important

 The account associated with your Pricer store must have access to send API requests to Pricer.

### Odoo setup[](#odoo-setup)

As a pre-requisite,[activate](../../../general/apps_modules.html#general-install)the POS Pricer module*(technical name: pos_pricer)*to have all the required features to use Pricer electronic tags.

Once the module is activated, configure your[ pricer stores](#pricer-tags-stores)and associate[ Pricer tags](#pricer-tags-tags)with your products.

#### Pricer stores[](#pricer-stores)

Similarly to the configuration in Pricer, you need to create one pricer store per physical location. To do so, go to Point of Sale ‣ Configuration ‣ Pricer Stores, click New, and fill in the line with the required information:

- 

Store Name: you can put any name of your liking.

- 

Pricer Tenant Name: the name of your company account in Pricer, usually followed by`-country_code`. This value is provided by Pricer.

- 

Pricer Login: the login of your Pricer account.

- 

Pricer Password: the password of your Pricer account.

- 

Pricer Store ID: the ID of the related Pricer store as defined on your Pricer database.

Note

- 

 The Pricer Tags column is updated automatically when a label is linked to a product.

- 

The Last Update and Last Update Status columns are updated automatically when the tags are updated.

#### Pricer tags[](#pricer-tags)

For a label to display specific product information, the label needs to be associated with the product. To do so:

- 

Open the product form by going to Point of Sale ‣ Products ‣ Products and clicking New or selecting an existing product.

Note

 If you are creating a new product, configure and save it before associating any Pricer tags.

- 

Go to the Sales tab, scroll to the Pricer section, and select the corresponding Pricer Store.

- 

Fill in the Pricer tags ids field by copying the label’s ID from the label itself or scanning its barcode.

Note

 Pricer tag IDs are composed of a letter followed by 16 digits.

Tip

- 

 We recommended using a barcode scanner to speed up the encoding process.

- 

When setting up Pricer with Odoo for the first time, it is recommended that you configure only one product first. Before configuring more products, ensure you can display their information on a Pricer tag.

Now that you have a product associated with a Pricer tag, we can send its information to Pricer.

### Practical application[](#practical-application)

Odoo automatically sends requests to Pricer to synchronize the tags every 12 hours if you make any modifications to:

- 

Product name, price, barcode, or customer taxes

- 

 Currency

- 

 Associated Pricer store or Pricer tags

 To force the update, activate the[ developer mode](../../../general/developer_mode.html#developer-mode). Then:

- 

Go to Point of Sale ‣ Configuration ‣ Pricer Store.

- 

Select the desired store(s).

- 

Click Update tags to update all tags affected by changes to:

  - 

Product name, price, barcode, or customer taxes

  - 

 Currency

  - 

 Associated Pricer store or Pricer tags

 Alternatively, click Update all tags to force the update of every tag, regardless of whether changes were made.

If Pricer has processed and accepted the request, the status field shows Update successfully sent to Pricer. If there is any issue, the system displays an error message.

Warning

 If a request sent to Pricer fails, Odoo still considers that the product has been updated. In that case, we recommend forcing the update of all tags.

### Discount labels[](#discount-labels)

To display a discount label on a Pricer Tag, you need to link a[ pricelist](pricelists.html)to the product variant associated with the tag.

To do so, open the product variant form:

- 

Go to Point of Sale ‣ Products ‣ Product Variants.

- 

Select the product you want to apply a discount to.

Then, set the desired pricelist:

- 

Go to the General Information tab.

- 

Select a pricelist in the Pricer Sales Pricelist field.

Once a pricelist is set, the On Sale Price field appears, showing the Sales Price with the discount applied.

After updating your electronic labels, a` PROMO` tag should appear on the electronic label, displaying both the old, crossed-out price and the discounted price.

Note

- 

 Currently, pricelists that offer discounts for purchasing multiple units or derive their prices from other pricelists are not supported.

- 

Assigning a pricelist to a product variant only affects the electronic label display. Scanning the product at the point of sale does not automatically apply the discount.

See also

[ Discounts](discounts.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/point_of_sale/pricing/electronic_labels.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../payment_methods.html)|
- [previous](cash_rounding.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Point of Sale](../../point_of_sale.html)»
- [Pricing features](../pricing.html)»
- [Electronic shelf labels]()