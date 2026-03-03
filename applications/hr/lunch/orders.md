> Source: https://www.odoo.com/documentation/19.0/applications/hr/lunch/orders.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/hr/lunch/orders.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/hr/lunch/orders.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/hr/lunch/orders.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/hr/lunch/orders.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/hr/lunch/orders.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/hr/lunch/orders.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/hr/lunch/orders.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/hr/lunch/orders.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/hr/lunch/orders.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/hr/lunch/orders.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/hr/lunch/orders.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/hr/lunch/orders.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/hr/lunch/orders.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/hr/lunch/orders.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/hr/lunch/orders.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/hr/lunch/orders.html)

- [Master](https://www.odoo.com/documentation/master/applications/hr/lunch/orders.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/hr/lunch/orders.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/hr/lunch/orders.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/hr/lunch/orders.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](user-accounts.html)|
- [previous](products.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Lunch](../lunch.html)»
- [Orders]()

# Orders[](#orders)

The** Lunch** app lets employees place lunch orders, see what is available each day, and check their account balance, all from one place.

When the** Lunch** application is opened, the Order Your Lunch dashboard loads. This view is also accessible by navigating to Lunch app ‣ My Lunch ‣ New Order.

The Order Your Lunch dashboard provides a summary of lunch offerings, the user’s account information, and the current day’s orders, along with their statuses.

## Order Your Lunch[](#order-your-lunch)

On the main Order Your Lunch dashboard, all the necessary information needed to place an order is visible. The default filter is for the current day (example:**Wednesday), which shows only products that can be purchased that day, based on the[ vendor’s availability](vendors.html#lunch-availability).

The left-side of the dashboard displays the various Categories of products available, along with the Vendors supplying the products. To the right of each line is a number, indicating how many products are associated with that category or vendor.

To filter the products by categories or vendors, click the checkbox next to the desired category or vendor to view only items within those selections. Multiple selections can be made in each section.

Note

 If multiple selections are made,**only** products that fall under** all** the selected options are shown.

The right side of the dashboard, which serves as an account hub, displays the user, their location, the current date, their account balance (located in the** Available Balance field), and order details for the current day, if any orders have been placed.

The middle section displays all the products in a default Kanban view. Each product card displays the name, cost, vendor, photo, and description of the product. If the product is configured as new, it also displays a green New tag.

Note

 Anywhere a vendor’s name is listed in the** Lunch** app, such as on Kanban product cards, their phone number is listed, as well.

## Placing orders[](#placing-orders)

To place a lunch order, navigate to the main Order Your Lunch dashboard by either opening the** Lunch** app or by navigating to Lunch app ‣ My Lunch ‣ New Order.

### Select the location[](#select-the-location)

Ensure the location set in the account hub on the right-side of the Order Your Lunch dashboard is correct. Click the Location drop-down menu to view all** Lunch** app locations, and select the user’s current location (or the location the user wants their lunch delivered to).

Important

 The user’s work schedule, which indicates where they work each day, is** not** reflected in the Location field. Every available location must be configured in the** lunch** app, and all locations are available to all users in the database, regardless of work location. This way, users can order lunch and have it delivered to the location where they* will be* during lunchtime.

For example, an employee works in the factory and has a lunch meeting with their supervisor at the main office, two blocks away. The employee selects the main office as their location in the** Lunch** app, and their order is delivered to the main office rather than the factory.

### Select the date[](#select-the-date)

The** Lunch** app allows for placing orders not only for the current day, but also for ordering future meals. This feature allows users to plan meals in advance, without having to place daily orders.

Click the date on the right side of the Order Your Lunch dashboard to open a calendar pop-up window. Click on the desired date to select it. Any products added are for delivery on the selected date.

Multiple products with multiple delivery dates can be ordered at once; each day does not need to be processed separately.

### Add products to an order[](#add-products-to-an-order)

From the Order Your Lunch dashboard, click on a desired product to add it to an order; it appears in the* Configure Your Order* pop-up window.

At the top of the pop-up window is the product image, name, and price. Beneath that, there are potential Extras fields that showcase any[ extra items or options](vendors.html#lunch-extras), such as toppings or drinks. Click the checkbox next to any desired extras present in the Extras fields to add them to the order.

Each extra option is organized by a category, complete with its name and price. As extras are selected, the displayed price at the top of the pop-up window updates to reflect all current selections.

Beneath the Extras field is the Description of the product, followed by a Notes field. The Notes field is used to enter vital information that is then sent to the vendor regarding the order, such as any special requests or food allergies.

When all selections for the product have been made, click the Add To Cart button in the lower-left of the pop-up window. To cancel the order, click the Discard button.

#### Errors[](#errors)

There can be several reasons why an order cannot be placed: a[ lack of funds](#lunch-insufficient-funds), an[ incomplete order](#lunch-incomplete), or being outside the vendors[ operating hours](#lunch-outside-hours).

##### Insufficient funds[](#insufficient-funds)

If the price for the item in the Configure Your Order pop-up window exceeds the Available Balance for the user, the following error appears:

`Your wallet does not contain enough money to order that.To add some money to your wallet,please contact your lunch manager.`

Additionally, the Add To Cart button is hidden, and only the Discard button appears.

If this error appears, the user must[ add funds to their lunch account](user-accounts.html)through a** Lunch** app administrator before placing the order.

##### Incomplete orders[](#incomplete-orders)

Depending on how the various[ extras](vendors.html#lunch-configure-extras)are configured for a vendor, it is possible to receive an error when attempting to add products to the cart.

An error occurs when a configured product** requires** the user to select an option in the Extras field, but the user neglects to make one.

When this occurs, a Validation Error pop-up window appears. The error is briefly explained in the pop-up window. Click Close to close the window, and make any necessary changes to the Configure Your Order pop-up window.

Example

 The vendor, The Pizza Palace, provides a free beverage with any purchase. Their products are configured so that a beverage selection is** required** in the Extras field* before* adding one of their products to the cart.

If a selection is** not** made, an error occurs. The message that appears is` You have to order one and only one Free Beverage with Purchase`.

##### Outside vendor hours[](#outside-vendor-hours)

Each vendor in the** Lunch** app has their[ availability](vendors.html#lunch-availability)configured, with both their operating hours as well as the deadline for sending orders via email.

If a user clicks on a product for a vendor who is either closed or whose order window is closed, the following message appears on the* Configure Your Product* pop-up window:`The orders for this vendor have already been sent.`

Click the Discard button, and make a selection from another vendor.

### Order summary[](#order-summary)

When items are added to an order, the items appear in the Your Order summary, located on the right-side of the Order Your Lunch dashboard.

Each product is listed in its own Kanban card, with the product name, the user’s location, any extras added, the quantity, a status tag, the delivery date for the order, and the total amount.

The available tags that can be displayed for each item in the Your Order section are:

- 

To Order: The product has been added to the cart, but has not been purchased yet by the user yet. This tag appears in gray.

- 

Ordered: The product has been purchased by the user and is waiting to be sent to the vendor by a** Lunch** app manager. This tag appears in purple.

Product quantities can be adjusted by clicking the**(plus)or**(minus)icons beneath the listed product. The product price adjusts in real-time to reflect the cost for the currently selected quantity of the product.

Beneath the Your Order section is a summary of the purchasing information, including the following:

- 

Total: This field displays the total amount for the entire day’s lunch order, including all items already ordered, received, and all pending orders.

- 

Already Paid: This field indicates how much has been paid that day towards the Total amount.

- 

To Pay: This field displays how much of the remaining Total amount must be paid in order to place the currently configured order (items with a tag of To Order).

Tip

 Users can place multiple orders throughout the day, and are not restricted to a single lunch order per day. Multiple orders might need to be placed, due to users forgetting to add items to an order, or because there are multiple meals available for purchase for the office (not just lunch), and so on.

Depending on the various vendors, and how the vendors and products are configured, it is possible to order breakfast, lunch, dinner, coffee, and snacks.

### Cancel an order[](#cancel-an-order)

Orders can be cancelled at any time, as long as the orders have** not** been sent to the vendor. All orders that appear in the Your Order section can be cancelled. All orders that have been sent appear in the Passed orders section, and are ineligible for cancellation.

Orders can be cancelled in two ways,[individually](#lunch-cancel-one), or[ in bulk](#lunch-cancel-all).

Tip

 To check and ensure an order is cancelled, navigate to Lunch app ‣ My Lunch ‣ My Order History. A gray Cancelled icon appears next to any cancelled orders.

### Cancel an individual item[](#cancel-an-individual-item)

On the Order Your Lunch dashboard, click the**(minus)icon beneath the desired product in the Your Order section, until the quantity is zero. The order is cancelled, and the product disappears from the Your Order section.

### Cancel all items[](#cancel-all-items)

All items in the Your Order section of the Order Your Lunch dashboard can be cancelled at one time. Click the Clear Order button at the bottom of the right-side of the dashboard, and all products are cancelled.

### Submit an order[](#submit-an-order)

To place the order, click the Order Now button on the right side of the Order Your Lunch dashboard, located at the bottom. The user is charged the amount that is displayed in the To Pay field, and the cost is deducted from their** Lunch** account balance.

Once the order is placed, the tags for the purchased items in the Your Order section change from gray To Order tags to purple Ordered tags.

### Track an order[](#track-an-order)

When orders have been sent to the vendors, the products move to the Passed orders section, located on the right-side of the Order Your Lunch dashboard. All Passed orders are collapsed, by default. Click the**(expand)icon and all past orders appear in their own Kanban card.

Each Kanban card displays the product name, cost, and delivery location and date for the product.

Additionally, each Kanban card has one of the following status tags:

- 

Ordered: This tag appears in blue and indicates the order was sent to the vendor, but has not been received yet.

- 

Received: This tag appears in green, and indicates that the order has arrived at the location, and has been verified by the** Lunch** app administrator.

### Receive an order[](#receive-an-order)

When orders are received at the delivery location, the** Lunch** app manager confirms them, and a notification is sent to the employee who ordered the food via email.

## My Orders[](#my-orders)

To view a full list of all orders placed in the** Lunch** app for the currently signed-in user, navigate to Lunch app ‣ My Lunch ‣ My Order History. This navigates to the My Orders dashboard. The data is filtered by My Orders and grouped by Order Date: Day, by default, both of which are located in the search bar.

All products appear in a list view, organized by date. The list displays the Order Date,Vendor,Product,Extras,Notes,User,Lunch Location,Price, and Status information. If in a multi-company database, a Company column also appears.

The total cost for each day’s orders is displayed on the top line containing the order date. At the bottom of the list, beneath all the lines, the overall total amount paid for all the orders appears, under the Price column.

At the end of each product line with a status of Ordered,To Order, or Sent, a** Cancel button appears. Click** Cancel to cancel that product order. Once a product order has been cancelled, the money paid for that product is refunded and appears in the user’s account.

At the end of each product line with a status of Received, a** Re-order button appears. Click** Re-order to instantly reorder that same product, with the same extras, if applicable. The new order appears in the list, under the current date, and the product is paid for, with money deducted from the user’s account.

Any order with a status of Cancelled has a** Reset button at the end of the line. To un-cancel and order, click the** Reset button, and the product status changes to Ordered.

## My Account[](#my-account)

To view a summary of all transactions in the user’s account, navigate to Lunch app ‣ My Lunch ‣ My Account History. Doing so reveals the My Account dashboard.

The default presentation of the My Account dashboard displays all entries, from newest to oldest. The Date,Description, and Amount are the only fields displayed in the list.

Entries with a negative figure listed in the Amount column represent products purchased in the** Lunch** app. These appear in a`$-XX.XX` format.

Entries with a positive balance either represent funds added to the user’s lunch account, or cancelled orders that were eventually refunded to the user. These appear in a`$XX.XX` format.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/hr/lunch/orders.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](user-accounts.html)|
- [previous](products.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Lunch](../lunch.html)»
- [Orders]()