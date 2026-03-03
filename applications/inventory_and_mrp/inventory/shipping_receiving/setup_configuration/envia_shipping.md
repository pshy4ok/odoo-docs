> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/envia_shipping.html

---

[docs](../../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/envia_shipping.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/envia_shipping.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/envia_shipping.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/envia_shipping.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/envia_shipping.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/envia_shipping.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/envia_shipping.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/envia_shipping.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/envia_shipping.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/envia_shipping.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/envia_shipping.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/envia_shipping.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/envia_shipping.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/envia_shipping.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/envia_shipping.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/envia_shipping.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/envia_shipping.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/envia_shipping.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/envia_shipping.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/envia_shipping.html)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](fedex.html)|
- [previous](easypost.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Shipping and receiving](../../shipping_receiving.html)»
- [Delivery methods](../setup_configuration.html)»
- [Envia.com integration]()

# Envia.com integration[](#envia-com-integration)

Envia.com is a shipping service that connects businesses with multiple carriers in Odoo. Key features include:

- 

**Multi-carrier & international shipping**: Compare rates across carriers and select the best option for domestic or global shipments.

- 

**Automated label generation**: Generate shipping labels at order confirmation.

- 

**Real-time rate calculation**: Fetch rates based on package details and destination.

## Setup in Envia[](#setup-in-envia)

To integrate[ Envia.com](https://www.envia.com)with Odoo, first create an account and activate the necessary shipping carriers. Then, obtain the API credentials, which is used to connect Envia.com to the Odoo database.

### Create an account and activate carriers[](#create-an-account-and-activate-carriers)

Begin by going to[ Envia.com](https://www.envia.com).

After signing in, in the left sidebar, click Settings ‣ Print Options and Carriers. Next, select the country to set the currency and display available shipping carriers.

Important

 When signing up, make sure to select the correct language** and** country in the upper right-hand corner. This affects the currency of the account!

After deciding on the desired carrier, click Activate, then click Services to select the carrier’s available shipping options.

Tip

 Billing is always processed in the currency of the country that matches the primary billing address. If the company operates in multiple countries, consider creating separate accounts for each location.

Note

 Envia will send an SMS or WhatsApp message to confirm the email address and phone number.

### Generate Envia.com credentials[](#generate-envia-com-credentials)

Go to[ Envia.com](https://www.envia.com), navigate to Developers ‣ API Keys, on the left menu, then click add to generate a new key.

This key is required to authenticate Odoo’s connection with Envia.com. Retrieve it at any time by returning to the API Keys section.

## Setup in Odoo[](#setup-in-odoo)

[Install](../../../../general/apps_modules.html#general-install)the Envia Shipping(`delivery_envia`) module, and proceed to the following sections to configure the integration in Odoo.

### Envia.com shipping connector configuration[](#envia-com-shipping-connector-configuration)

After activating the Envia.com connector, create a delivery method by going to Inventory ‣ Configuration ‣ Delivery Methods and click New.

Fill out the following form fields:

- 

Shipping Method: Name of the shipping method, e.g.`Envia.com`.

- 

Provider: Select Envia from the drop-down menu.

- 

Delivery Product: The product listed on the sales order as the delivery charge. A specific delivery product for Envia.com must be created.

- 

In the Envia Configuration tab, enter the Envia Production Access Token.

- 

In the Envia Configuration tab, enter the Envia Sandbox Access Token.

- 

Insurance percentage: If insurance is needed, place a percentage of the value to insure. If not, leave it as 0. Keep in mind that the insurance price is calculated only after the label has been generated, including for LTL shipments.

Tip

 It is mandatory to fill both the production and sandbox tokens, but it could be left as a random character as it is not validated at this point.

Additional considerations for the Envia Default Package:

- 

The package is specified in mm and kg. The weight refers to the container itself, not its contents. Leave the weight as` 0` if no weight is reported, and set the max weight to` 0` if there is no specified limit.

- 

Envia Package Type: Set to Box by default. Ensure the correct type is selected, as it affects the available carriers and options displayed, which vary depending on this selection.

Once previous fields are properly set, navigate to the Envia Configuration tab, and in the Envia.com Service Name field, click the**(refresh)icon to sync the carriers. In the pop-up window that appears, select a carrier and a service level from the list.

Important

 Envia keeps the main currency of the account fixed. In order to provide more precise conversions for the costs of shipping, specify the currency that is set for the account on Envia. If necessary, Odoo offers the option to change the country. By default it uses the country associated with the company.

Note

 If more than one shipping option is needed, create more shipping methods in Odoo and modify any parameter like the package, carrier, or service.

### Shipping information[](#shipping-information)

To use Envia.com to generate shipping labels, the following information** must** be filled out accurately and completely in Odoo:

- 

**Customer information**: When creating a quotation, ensure the selected Customer has a valid phone number, email address, and shipping address.

To verify, select the Customer field to open their contact page. Here, add their shipping address in the Contact field, along with their Mobile number and Email address.

- 

**Product weight**: Ensure all products in a delivery order have a specified Weight in the Inventory tab of their product form. Refer to the[ Product weight section](third_party_shipper.html#inventory-shipping-receiving-configure-weight)of this article for detailed instructions.

- 

**Warehouse address**: By default all packages are sent from the specified address in the warehouse, make sure to set the address for correct label generation.

### Address filling guide[](#address-filling-guide)

Each country has rules regarding how an address is filled. This is a comprehensive guide of each country’s expected fields exceptions:
 | 

Country
 | 

 Street
 | 

 Street 2
 | 

 City
 | 

 State_id
 | 

 Argentina
 | 

 Street and number
 | 

 Locality
 | 

 City
 | 

 Province
 | 

 Brazil
 | 

 Exception
 | 

 Neighborhood
 | 

 City
 | 

 State
 | 

 Chile
 | 

 Street and number
 | 

 City
 | 

 Commune
 | 

 Region
 | 

 Colombia
 | 

 Street and number
 | 

 Not needed
 | 

 Municipality
 | 

 Department
 | 

 Guatemala
 | 

 Street and number
 | 

 Neighborhood
 | 

 City
 | 

 State
 | 

 Mexico
 | 

 Street and number
 | 

 Neighborhood
 | 

 City
 | 

 State
 | 

 Uruguay
 | 

 Street and number
 | 

 Complementary info
 | 

 Locality
 | 

 State

 Countries not listed here should be entered normally.

Note

 For some countries, the zip code is not commonly requested. If empty, Odoo will use Envia’s zip approximation services to get the zip code.

For Colombia, the zip code is extracted from the city selected in` city_id` if the localization is installed, otherwise Odoo will use the zip field.

Note

 Colombia and Mexico have a list of cities referred to as` city_id` in Odoo. If` city_id` is set, it is used as the city field. If not set, then Odoo will try to use the city field.

Note

 In Mexico, some carriers might require the Colony field, commonly known as neighborhood. It is not always mandatory, but when using the** EDI for Mexico (Advanced Features)**module, the Colony field is required.

Note

 In Brazil the address is split to comply with regulation, so` street_name` is used for the street name only.`street_number1` is used for the street number and` street_number2` is used for the complement. This logic also applies if the Extended Addresses module is installed.

## Generate labels with Envia[](#generate-labels-with-envia)

When creating a quotation in Odoo, add shipping and the Envia.com shipping product. Then,Validate the delivery. Shipping label documents are automatically generated in the chatter, which include the following:

- 

Shipping label(s)depending on the number of packages.

- 

Return label(s)if the Envia.com connector is configured for returns.

Important

 When labels are created, Envia.com automatically charges the configured account and the final amount is logged in the chatter. If multi-currency operations occur, the amount logged is calculated using Odoo’s rate. Actual rates may vary.

Additionally, the tracking number is now available.

Note

 Brazilian Authorities might request the invoice related to the shipping (NFe). It is recommended to physically attach the invoice of the order along with the label.

### International shipping[](#international-shipping)

For international shipments it is required to fill both the HS code and the country of Origin of Goods, both can be found on the product’s Inventory tab.

### LTL shipments[](#ltl-shipments)

LTL shipment labels can be generated through the Envia connector. The insurance for LTL shipments is based on the* insurance percentage* specified in the delivery method’s form.

Important

 For Mexico, since a* Bill of Landing* needs to be created for the shipment, Odoo is required to send the UNSPSC code of the contents, as well as a unit of measure for transportation which is** X8A - Pallet de madera** by default.

Note

 Additional services are available when selecting` pallet` as a Envia Package Type on the delivery method, which allows selecting additional services like lift assistance and deliveries during weekends.

## Tracking and cancellation[](#tracking-and-cancellation)

Shipments registered with Envia can be tracked using the Tracking smart button from the delivery order or using the tracking link from the[ customer portal](../../../../general/users/user_portals.html).

## FAQ[](#faq)

### Measuring volumetric weight[](#measuring-volumetric-weight)

Many carriers have several measurements for weight. There is the actual weight of the products in the parcel, and the volumetric weight. Volumetric weight is the volume that a package occupies when in transit, i.e. the physical size of a package.

Note

 Due to volumetric weight, it is possible that the actual weight in the label is higher than the calculated value.

### Which printing options are available?[](#which-printing-options-are-available)

On Envia.com in Settings ‣ Print options and Carriers printing options for each of the carriers displayed, make sure to use the appropriate format for the chosen carrier.

### The needed service is not available[](#the-needed-service-is-not-available)

For available carriers, make sure that they are enabled through Envia.

### Who will pay customs duties?[](#who-will-pay-customs-duties)

It’s important to make sure that if there are exports to other countries, use Envia’s carrier settings to configure whether it is paid by the sender or the receiver.

### What is “Envia error”?[](#what-is-envia-error)

It’s a message that appears when there’s an error in Envia. This message mentions what went wrong in their platform so it can be addressed.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/envia_shipping.rst)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](fedex.html)|
- [previous](easypost.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Shipping and receiving](../../shipping_receiving.html)»
- [Delivery methods](../setup_configuration.html)»
- [Envia.com integration]()