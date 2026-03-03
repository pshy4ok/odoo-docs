> Source: https://www.odoo.com/documentation/19.0/applications/hr/lunch/vendors.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/hr/lunch/vendors.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/hr/lunch/vendors.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/hr/lunch/vendors.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/hr/lunch/vendors.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/hr/lunch/vendors.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/hr/lunch/vendors.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/hr/lunch/vendors.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/hr/lunch/vendors.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/hr/lunch/vendors.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/hr/lunch/vendors.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/hr/lunch/vendors.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/hr/lunch/vendors.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/hr/lunch/vendors.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/hr/lunch/vendors.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/hr/lunch/vendors.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/hr/lunch/vendors.html)

- [Master](https://www.odoo.com/documentation/master/applications/hr/lunch/vendors.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/hr/lunch/vendors.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/hr/lunch/vendors.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/hr/lunch/vendors.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](products.html)|
- [previous](../lunch.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Lunch](../lunch.html)»
- [Vendors]()

# Vendors[](#vendors)

Before[ products can be added](products.html)to the** Lunch** app, the restaurants that provide the food needs to be configured.

To add a new vendor, first navigate to Lunch app ‣ Configuration ‣ Vendors. Here, all currently configured vendors for the** Lunch** app appear in a default Kanban view. To change to a list view, click the**(List)icon in the top-right corner.

Note

 No vendors are preconfigured in the** Lunch** app, so all vendors** must** be added to the database.

A placeholder Lunch Supplier card appears on the Vendors dashboard, by default. Click on this card, and configure the following fields on the vendor form:

- 

[Vendor information](#lunch-vendor-info)

- 

[Availability](#lunch-availability)

- 

[Orders](#lunch-orders)

- 

[Extras](#lunch-extras)

After the first vendor is configured, add more vendors by clicking the New button in the top-left corner, and configure the new lunch supplier form. Repeat for all needed vendors.

## Vendor information[](#vendor-information)

- 

Vendor: Enter a name for the vendor in this field.

- 

Vendor(beneath the line for vendor name): Using the drop-down menu, select the corresponding vendor in the** Contacts** app. If the vendor has not already been created, type in the vendor name, and click Create “new vendor name”to add them. Alternatively, click Create and edit…to create the vendor and edit the vendor contact form. The vendor contact form allows for more details to be entered, such as contact information.

Note

 If a selection is made to the drop-down Vendor field, the Vendor text field (above, for the vendor’s name) updates with the name of the vendor chosen from the drop-down menu.

The list of vendors that is presented in the drop-down menu is pulled from the** Contacts** application.

- 

Address: Enter the vendor’s address in the various fields.

- 

Email: Enter the vendor’s email in this field.

- 

Phone: Enter the vendor’s phone number in this field.

- 

Company: If this vendor is only available to a specific company, select the company from the drop-down menu. If this field is left blank, the vendor’s items are available to** all** companies. This field** only** appears in a multi-company database.

## Availability[](#availability)

The AVAILABILITY section presents a table with two rows. The days of the week populate the top row, and the bottom row has checkboxes. Tick the corresponding checkbox for each day of the week the vendor is available.

By default, Monday through Friday are ticked.

## Orders[](#orders)

The ORDERS section of the vendor form details which locations the vendor is available for, in addition to how and when orders are placed and received.

- 

Delivery: Using the drop-down menu, select Delivery if the vendor delivers to the office, or select No Delivery if orders must be picked up.

- 

Location: Select which locations are able to order from this vendor. Multiple locations can be selected. If this field is left blank,**all** locations can order from the vendor.

Note

 An` HQ Office` location is created by default when creating a database, and is available to select from the list.

- 

Send Order By: Click the radio button to select how orders are sent to the vendor. The available options are Phone or Email.

- 

Order Time: This field** only** appears if Email is selected in the Send Order By field. Enter the time that an order must be emailed for it to be accepted. Enter the time in the following format:`HH:MM`. Then select either AM or PM from the drop-down menu, next to the time field.

## Extras[](#extras)

When ordering an item in the** Lunch** app, optional extra items, sometimes referred to as* add-ons*, can be shown. These can be configured in any manner that suits the products being offered.

By default, Odoo allows for three types of extra items, which can be thought of as* categories*. By default, the first type (or* category*) of add-ons is labeled` Extras`, the second is labeled` Beverages`, and the third is labeled` Extra Label 3`.

Important

 When configuring the extras, it is important to keep in mind that all the extras configured appear for** every item** offered by the vendor. That means that only items which apply to** all** products from the vendor should be added.

### Configure extras[](#configure-extras)

Enter the following information for each of the three available extra sections:

- 

Extra (#) Label: Enter a name for the type of extra, such as` Toppings`. This can be thought of as a* category*.

- 

Extra (#) Quantity: Select how the extras are selected. The options are:

  - 

None or More: Select this option if the user is not required to make a selection.

  - 

One or More: Select this option to** require** the user to make** at least one** selection.

  - 

Only One: Select this option to** require** the user to make** only one** selection.

### Add extras[](#add-extras)

After the labels and quantities have been configured for an extra category, the individual extra items must be added for each category.

Click Add a line at the bottom of the list that appears on the right-hand side of the extra category. Enter the Name and Price for each item being added. The price can remain at`$0.00` if there is no cost. This is common for items like disposable silverware or condiments.

Example

 For a pizzeria that only offers personal pizzas, see their extras configured as follows:

The first extra is configured for the various toppings they offer. The Extra 1 Label is set to` Toppings`, and the Extra 1 Quantity is set to None or More. The various toppings are then added, with their corresponding costs.

The pizzeria also offers a free beverage with any purchase. To set this up, the Extra 2 Label is set to` Beverages`, and the Extra 2 Quantity is set to Only One. The various beverage choices are added, and the cost for each remains zero.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/hr/lunch/vendors.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](products.html)|
- [previous](../lunch.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Lunch](../lunch.html)»
- [Vendors]()