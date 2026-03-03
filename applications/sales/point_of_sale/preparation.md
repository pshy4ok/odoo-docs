> Source: https://www.odoo.com/documentation/19.0/applications/sales/point_of_sale/preparation.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/point_of_sale/preparation.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/point_of_sale/preparation.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/point_of_sale/preparation.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/point_of_sale/preparation.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/point_of_sale/preparation.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/point_of_sale/preparation.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/point_of_sale/preparation.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/point_of_sale/preparation.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/point_of_sale/preparation.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/point_of_sale/preparation.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/point_of_sale/preparation.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/point_of_sale/preparation.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/point_of_sale/preparation.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/point_of_sale/preparation.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/point_of_sale/preparation.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/point_of_sale/preparation.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/point_of_sale/preparation.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/point_of_sale/preparation.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/point_of_sale/preparation.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/point_of_sale/preparation.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](self_order.html)|
- [previous](employee_login.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Sales](../../sales.html)»
- [Point of Sale](../point_of_sale.html)»
- [Preparation display]()

# Preparation display[](#preparation-display)

The preparation display feature allows you to handle POS orders requiring preparation. Concretely,

- 

**For retail**: The preparation team is notified after a payment is completed at the POS to gather the purchased items for customer pickup.

- 

**For restaurants**: POS orders inform the kitchen of the meals to be prepared.

## Configuration[](#configuration)

To enable the preparation display feature,

- 

Go to the[ POS settings](use.html#pos-use-settings).

- 

Scroll down to the Preparation section.

- 

Check the Preparation Display option.

To create and set up a preparation display,

- 

Go to Point of Sale ‣ Orders ‣ Preparation Display

- 

 Click New.

- 

Give the display a descriptive Name(e.g.,`Main Kitchen`,`Bar`)

- 

Set it up:

  - 

Point of Sale: Select the POS that sends orders to this display.

  - 

Product categories: Specify the POS Product categories sent to this display.

  - 

Stages: Define the steps required for the orders to be ready.

    - 

Click Add a line to add a stage.

    - 

Assign specific colors to each stage for clarity (optional).

    - 

Define an Alert timer (min)for each stage to indicate the expected processing time.

Note

 To edit a pre-existing preparation display, click the vertical ellipsis button (**) on the display’s card and select Configure.

## Practical application[](#practical-application)

Go to Point of Sale ‣ Orders ‣ Preparation Display to get an overview of all your displays.

The display card shows:

- 

The configured stages.

- 

The number of orders currently In progress.

- 

The Average time employees usually take to complete an order.

Tip

 Click the Kitchen Display app icon on your Odoo Dashboard for quicker access.

### Using the preparation display[](#using-the-preparation-display)

To access the preparation display, click Preparation Screen. This interface, designed for employees, shows:

- 

**Stages and order count**: Displays the progress of orders across stages such as` To prepare`,`Ready`, and` Completed`, along with the number of orders in each stage.

- 

**Ordered products by category**: Lists all items in progress, grouped by POS categories (e.g.,`Drinks`,`Food`).

- 

**Order cards**: Summarizes individual orders, including:

  - 

Associated tables and order numbers.

  - 

Status, such as` Ready`, highlighted with the defined colors.

  - 

Waiting time, with visual indicators.

Note

 The duration indicator turns red if the elapsed time exceeds the predefined alert time.

To update order progress:

- 

Click items on the order card to cross them off individually.

- 

Click the order card itself to mark all items at once.

- 

The card automatically moves to the next stage once every item is crossed off.

- 

Click** Recall to move an order back to the previous stage if you mistakenly sent it to the next stage.

### Customer display[](#customer-display)

In parallel, click Order Status Screen to open the customer interface. This interface, designed for customers, provides an overview of orders that are:

- 

Ready for pickup.

- 

Almost there, indicating they are taken care of.

Note

 The order number can be found at the top of the customer’s receipt.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/point_of_sale/preparation.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](self_order.html)|
- [previous](employee_login.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Sales](../../sales.html)»
- [Point of Sale](../point_of_sale.html)»
- [Preparation display]()