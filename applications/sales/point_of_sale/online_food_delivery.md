> Source: https://www.odoo.com/documentation/19.0/applications/sales/point_of_sale/online_food_delivery.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/point_of_sale/online_food_delivery.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/point_of_sale/online_food_delivery.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/point_of_sale/online_food_delivery.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/point_of_sale/online_food_delivery.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/point_of_sale/online_food_delivery.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/point_of_sale/online_food_delivery.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/point_of_sale/online_food_delivery.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/point_of_sale/online_food_delivery.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/point_of_sale/online_food_delivery.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/point_of_sale/online_food_delivery.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/point_of_sale/online_food_delivery.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/point_of_sale/online_food_delivery.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/point_of_sale/online_food_delivery.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/point_of_sale/online_food_delivery.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/point_of_sale/online_food_delivery.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/point_of_sale/online_food_delivery.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/point_of_sale/online_food_delivery.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/point_of_sale/online_food_delivery.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/point_of_sale/online_food_delivery.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/point_of_sale/online_food_delivery.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](reporting.html)|
- [previous](payment_methods/terminals/worldline.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Sales](../../sales.html)»
- [Point of Sale](../point_of_sale.html)»
- [Online food delivery]()

# Online food delivery[](#online-food-delivery)

**UrbanPiper** is an order management system that integrates with multiple food delivery platforms. It consolidates orders from all connected platforms into a single interface, simplifying the delivery process.

Supported providers:

- 

[Careem](https://www.careem.com)

- 

[Cari](https://getcari.com/)

- 

[ChowNow](https://www.chownow.com)

- 

[Deliveroo](https://deliveroo.co.uk/)

- 

[DoorDash](https://www.doordash.com)

- 

[EatEasy](https://www.eateasy.ae/dubai)

- 

[Glovo](https://glovoapp.com)

- 

[Grubhub](https://www.grubhub.com)

- 

[HungryPanda](https://www.hungrypanda.co)

- 

[HungerStation](https://hungerstation.com)

- 

[Jahez](https://www.jahez.net/)

- 

[Just Eat](https://www.just-eat.ie/)

- 

[Keeta](https://www.keeta-global.com/SA/en)

- 

[Mrsool](https://mrsool.co)

- 

[Ninja](https://ananinja.com/)

- 

[NoonFood](https://www.noon.com)

- 

[Postmates](https://www.postmates.com)

- 

[Rafeeq](https://www.gorafeeq.com/en)

- 

[Rappi](https://about.rappi.com/)

- 

[SkipTheDishes](https://www.skipthedishes.com/)

- 

[Swiggy](https://www.swiggy.com)

- 

[Talabat](https://www.talabat.com)

- 

[UberEats](https://www.ubereats.com)

- 

[Wolt](https://wolt.com/)

- 

[Zomato](https://www.zomato.com)

## Configuration[](#configuration)

### Prerequisites[](#prerequisites)

To use the UrbanPiper integration in a live production environment, ensure the following requirements are satisfied:

- 

**UrbanPiper subscription:**A valid UrbanPiper subscription is mandatory.

Note

 For any concerns or queries regarding your UrbanPiper subscription, please reach out to the account manager linked to your Odoo database.

- 

**Odoo requirements:**

  - 

**Odoo subscription:**An active Odoo Enterprise subscription is required. Odoo Community does not support this integration.

  - 

**Odoo version:**Odoo Enterprise version 18.0 or above.

  - 

**Odoo platform:**All Odoo platforms are supported, including Odoo Online, Odoo.sh, and On-Premise installations.

- 

**Delivery platform reseller account:**A registered reseller account is required with each delivery platform to be integrated (e.g., Uber Eats, DoorDash, Careem, Deliveroo, Zomato).

### UrbanPiper credentials[](#urbanpiper-credentials)

- 

Get your Atlas credentials:

  - 

Go to the[ POS settings](use.html#pos-use-settings).

  - 

Scroll down to the Food Delivery Connector section.

  - 

Click Fill this form to get Username & Api key and fill out the survey.

- 

[Go to your Atlas account](https://atlas.urbanpiper.com)and retrieve your API key and username by navigating to Settings ‣ API Access.

### Point of Sale[](#point-of-sale)

- 

Enable the Urban Piper setting:

  - 

Go to the[ POS settings](use.html#pos-use-settings).

  - 

Scroll down to the Food Delivery Connector section.

  - 

Check the Urban Piper setting.

- 

Set up UrbanPiper:

  - 

Fill in the Username and Api Key fields with your[ UrbanPiper credentials](#online-food-delivery-credentials).

  - 

Select the desired delivery providers in the Food Delivery Platforms field under the Urban Piper Location section (i.e., Zomato, Uber Eats).

- 

Save the settings.

- 

Click the+ Create Store button. Doing so creates a new location on the UrbanPiper Atlas platform.

Note

- 

 The Pricelist and Fiscal Position fields are automatically selected after saving.

- 

A successful store creation triggers a notification.

- 

The store creation process may take 2–3 minutes to reflect changes on the UrbanPiper Atlas platform.

- 

The store is automatically named after your point of sale name.

### Store timings[](#store-timings)

Configure the store timings to define when the delivery services are available:

- 

Navigate to Point of Sale ‣ Configuration ‣ Store Timings.

- 

Add a new timing record by clicking New to add a line, or edit an existing line.

- 

Fill in the Week Day,Starting Hour,Ending Hour, and Point of Sale associated with this timing columns.

### Products[](#products)

To make products available individually,

- 

Go to Point of Sale ‣ Products ‣ Products.

- 

Select any product to open its product form.

- 

Go to the Point of Sale tab.

- 

Complete the Urban Piper section:

  - 

Fill in the Available on Food Delivery with the desired POS.

  - 

Optionally, set up the Meal Type field and enable the Is Recommended and Is Alcoholic buttons.

To make multiple products available for food delivery at once,

- 

Go to Point of Sale ‣ Products ‣ Products.

- 

Click the list icon (**) to switch to the list view.

- 

Select the products.

- 

Enter the desired POS in the Available on Food Delivery column.

Note

- 

 Currently, UrbanPiper does not support combo products.

- 

As a workaround, create a product and define combo choices as[ Attributes & Variants](../sales/products_prices/products/variants.html).

### Synchronization[](#synchronization)

To make products available on food delivery platforms, synchronize with your UrbanPiper account:

- 

Go to the[ POS settings](use.html#pos-use-settings).

- 

Scroll down the Food Delivery Connector section.

- 

Click the Sync Menu button.

  - 

The Last Sync on timestamp below the Create Store and Sync Menu buttons updates.

Note

- 

 A successful synchronization triggers a notification.

- 

The synchronization process may take 2–3 minutes to reflect changes on the UrbanPiper Atlas platform.

### Go live[](#go-live)

- 

[Go to the Locations tab](https://atlas.urbanpiper.com/locations)of your Atlas account.

- 

Select the location to activate, then click Request to go Live.

- 

In the popup window:

  - 

Select the platform(s) to activate and click Next.

  - 

Enter the Platform ID and Platform URL in the corresponding fields to establish the connection between the platform and UrbanPiper.

  - 

Click the Request to Go Live button.

Note

 To find the location’s Platform ID and Platform URL,

  - 

Click the location to open its setup form.

  - 

The location’s parameters are available in the HUB tab.

- 

Verify that your location is live:

  - 

[Go to the Locations tab](https://atlas.urbanpiper.com/locations)of your Atlas account.

  - 

Select any provider in the Assoc. platform(s)column to review the status of that platform for this location.

## Order flow[](#order-flow)

An order placed via the configured delivery platform triggers a notification. To manage these orders, open the orders’ list view by:

- 

Clicking Review Orders on the notification popup.

- 

Clicking the bag-shaped icon for online orders and New.

Note

  - 

 Clicking this icon displays the number of orders at each stage:New,Ongoing, and Done.

  - 

The New button indicates newly placed orders,Ongoing is for accepted orders, and Done is for orders ready to be delivered.

Then,

- 

Select the desired order.

- 

Click the Accept button.

- 

When an order is accepted, its Order Status switches from Placed to Acknowledged and is automatically displayed on the preparation display.

When the order is ready,

- 

Open the orders’ list view.

- 

Select the order.

- 

Click the Mark as ready button. Its Order Status switches from Acknowledged to Food Ready, and its Status switches from Ongoing to Paid.

### Order rejection[](#order-rejection)

Sometimes, the shop or restaurant may want to** reject** an order. In this case, open the orders’ list view,

- 

Select the desired order.

- 

Click the Reject button.

- 

Select one of the reasons from the popup window.

Important

** Swiggy** orders cannot be directly rejected. Attempting to reject one prompts Swiggy customer support to contact the restaurant. Similarly,**Deliveroo**,**JustEat**, and** HungerStation** do not allow order rejection. Always follow the respective provider’s guidelines for handling such cases.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/point_of_sale/online_food_delivery.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](reporting.html)|
- [previous](payment_methods/terminals/worldline.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Sales](../../sales.html)»
- [Point of Sale](../point_of_sale.html)»
- [Online food delivery]()