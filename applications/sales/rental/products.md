> Source: https://www.odoo.com/documentation/19.0/applications/sales/rental/products.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/rental/products.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/rental/products.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/rental/products.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/rental/products.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/rental/products.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/rental/products.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/rental/products.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/rental/products.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/rental/products.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/rental/products.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/rental/products.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/rental/products.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/rental/products.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/rental/products.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/rental/products.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/rental/products.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/rental/products.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/rental/products.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/rental/products.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/rental/products.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](service_products.html)|
- [previous](../rental.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Sales](../../sales.html)»
- [Rental](../rental.html)»
- [Physical rental products]()

# Physical rental products[](#physical-rental-products)

Odoo** Rental** app allows users to customize the scheduling, pricing, and inventory for rental physical products. Users can set up multiple pickup and drop-off locations and track rental products by serial number.

## Settings[](#settings)

To configure default settings on rental products, navigate to Rental app ‣ Configuration ‣ Settings.

In the** Rental** section, under the Default Delay Costs subsection, fill in the Apply after field.

Note

 For finer control, configure the costs of late returns for the Per Hour and Per Day fields at the product level. If the defaults apply to all products, leave the Product field blank.

In the Default Padding Time section, fill in the Padding field. Next, enable Rental Transfers.

In the Rent Online section, fill in the Minimal Rental Duration field and designate Unavailability days.

Click** Save** to apply the changes.

## Rental products[](#rental-products)

To view all products that can be rented in the database, navigate to Rentals app ‣ Products. By default, the Rental filter appears in the search bar, and the view is Kanban.

Each product Kanban card displays the name of the product, rental rate, amount of units on hand, and product image (if applicable).

## Create a new physical product[](#create-a-new-physical-product)

To set up a new physical rental product, go to the Rental app ‣ Products, then click New. In the new product window, the Rental checkbox is already ticked by default.

Select the Product Type as Goods and tick the Track Inventory checkbox. Next to the Track Inventory checkbox, select the By Unique Serial Number from the drop-down menu. For the Category field, select Goods from the drop-down menu or create a new category by typing in the name and clicking Create.

Click the Rental prices tab and in the Pricing section, click Add a price to enter a new rental rate. Choose a* pricing period*(the unit of duration of the rental) in the Period column, or create a new pricing period by typing in the name and clicking Create and edit.

Note

 Creating a new pricing period opens a pop-up Create period window. Fill in the Name,Duration, and Unit, and click Save. The new pricing period automatically applies.

Next, enter the Price for that specific Period. To apply the configured rental rate to an existing pricelist, click in the Pricelist column and select the desired list from the drop-down menu.

In the Reservations section, fill in the Hourly Fine,Daily Fine, and the Reserve product time. These values are automatically populated from the Default Delay Costs section, provided they have been configured in the Rental app ‣ Configuration ‣ Settings.

Click the**(Save manually)icon near the top to save.

Example

 A bike rental business only rents out tandem bikes for the local park for two hours. The hourly rental rate for their tandem bikes is $20, but since tandem bikes are popular they want to set a fixed price of $35. To ensure the business gets their bikes returned on time they set the late return fee as $20 per hour and $160 per day ($20 x 8 hrs).

Create a new pricing period by navigating to Rental app ‣ Configuration ‣ Rental periods. Click New and configure a the period for 2 hours.

Navigate to the tandem bike product and in the Rental prices tab and add the 2 hour period set at $35. Manually save to apply changes.

## Create a rental order[](#create-a-rental-order)

To create a rental order in the* Rental* app, navigate to Rental app ‣ Orders ‣ Orders, and click New. Doing so reveals a blank rental order form.

Start by adding a Customer, then configure the desired duration of the rental in the Rental period field.

To adjust the rental duration, click the first date in the Rental period field, and select the range of dates and time to represent the rental duration from the pop-up calendar form that appears.

Once complete, click Apply in the calendar pop-up form. Following that, the pop-up form disappears, and the designated time period of the rental is represented in the Duration field.

Next, add a rental product in the Order Lines tab, by clicking Add a product, and selecting the desired rental product to add to the form.

Note

 If a rental product is added* before* the Rental period field has been properly configured, the user can* still* adjust the Rental period field accordingly.

Select the desired range of dates to represent the duration of the rental, then click Update Rental Prices in the Duration field.

Doing so reveals a Confirmation pop-up window. If everything is correct, click Ok, and Odoo recalculates the rental price accordingly.

Once all the information has been entered correctly on the rental order form, click Send to send the quotation to the customer and when the customer confirms the quotation, click Confirm to confirm the order. A Pickup banner displays on the rental order.

## Create an invoice[](#create-an-invoice)

Navigate to the desired invoice by navigating to** Rental** app and on the Rental Orders dashboard, in the INVOICE STATUS section, click To Invoice to view all the rental orders that require to be sent.

Click on the desired rental order and click Create Invoice. Select Regular invoice from the Create invoice(s)window and click Create Draft.

If all the details are correct, click Confirm and click Send to email the invoice to the customer or Print and then click Pay if the customer is in person. In the Pay pop-up window, select a Journal and click Create Payment.

Click on the Payments smart button that appears on the top of the rental order. Click Validate on the Payment page.

## Customer signature[](#customer-signature)

Odoo has the ability to request the customer sign a rental agreement, outlining the arrangement between the company and customer,*before* they pick up the rental products. Such documents can ensure everything is returned on-time and in its original condition.

Note

 Requesting a signature can be done during any stage of the order. This feature also requires the[ Sign](../../productivity/sign.html)app.

If signatures are required, go to the** Rental** app and from the default Rental Orders dashboard, select the desired rental order. To go the**(Actions)icon, and click Request Signature.

A Sign Documents pop-up window displays. Select the desired document from the Template drop-down menu.

Doing so reveals a New Signature Request pop-up window. Upon confirming the information in the New Signature Request pop-up form, click Send to initiate the signing process.

A link to the signature request will appear in the record’s chatter. The document is accessible to the customer via the customer portal or email.

When the customer clicks Sign document, a separate page is then revealed, showcasing the document to be signed. The customer begins the process by clicking Click to start. The app guides the signee to the required signature locations and allows them to create electronic signatures to complete the form.

Once the document has been signed and completed, click Validate & Send Completed Document at the bottom of the document. Odoo presents the option to download the signed document for record-keeping purposes, if necessary.

See also

[ Odoo Tutorials: Sign](https://www.odoo.com/slides/sign-61)

## Multi-location management and transfers[](#multi-location-management-and-transfers)

Tracking the location of high-value physical products between locations is essential. The** Rental** app helps with the* Rental Transfers* feature. Activating rental transfers means the system treats rental movements similarly to sales, requiring a receipt and a delivery order every time a physical product is rented or returned.

For multi-location management and rental item transfer tracking, navigate to the Rental app > Configuration > Settings and in the Rental section, tick the Rental Transfers checkbox.

Note

 The** Inventory** app automatically creates an internal default location once the* Rental Transfers* feature is enabled. Odoo uses the new default location,Customer/Rental, to track products during the rental period (moving them from Stock to Customer/Rental upon rental, and back upon return). Do not modify to avoid corrupting inventory tracking.

Next, go to the Inventory app ‣ Configuration ‣ Settings and in the Warehouse section, tick the Storage Locations checkbox. Click Save to apply the changes.

To configure new locations, navigate to Inventory app ‣ Configuration ‣ Locations. Click New to configure a new internal location.

On the new location page, enter the Location Name and ensure the Parent Location field is set to WH. Click the** Save manually icon near the top to save.

Example

 A bike rental business has two store locations within the same city. Both locations allow for pick-up and drop-off of their bikes. The company wants to track its bikes accurately at each location.

Ensure the** Rental** and** Inventory** apps are configured by enabling Rental Transfers in the** Rental app** and Storage Locations in the** Inventory** app.

Next, go to the Inventory app > Configuration > Locations. Create a new location for each storefront.

## Pickup products[](#pickup-products)

When a customer picks up products, navigate to the appropriate rental order, click Pickup. The** Rental** app displays a warehouse delivery form listing the reserved rental products. Click Validate to move the order to the Done stage.

Doing so places a Pickedup status banner on the rental order.

## Return products[](#return-products)

When a customer returns products, navigate to the desired rental order, click Return. The** Rental** app displays a warehouse receipt form listing the checked out rental products.

Enter the same amount of products the customer returned in the Quantity column. If any of the products have serial numbers, enter them into the Serial Numbers column.

Click Validate to move the order to the Done stage. A Returned status banner appears on the rental order.

## Print pickup and return receipts[](#print-pickup-and-return-receipts)

Pickup and return receipts can be printed for customers when they pick up and/or return rental products.

To print pickup and/or return receipts, navigate to the appropriate rental order, click the**(Actions)icon to reveal a drop-down menu.

From this drop-down menu, hover over the Print option to reveal a sub-menu. Then select Pickup and Return Receipt.

Odoo generates and downloads a PDF, detailing all information about the current status of the rented items.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/rental/products.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](service_products.html)|
- [previous](../rental.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Sales](../../sales.html)»
- [Rental](../rental.html)»
- [Physical rental products]()