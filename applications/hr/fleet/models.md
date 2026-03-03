> Source: https://www.odoo.com/documentation/19.0/applications/hr/fleet/models.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/hr/fleet/models.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/hr/fleet/models.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/hr/fleet/models.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/hr/fleet/models.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/hr/fleet/models.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/hr/fleet/models.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/hr/fleet/models.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/hr/fleet/models.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/hr/fleet/models.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/hr/fleet/models.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/hr/fleet/models.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/hr/fleet/models.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/hr/fleet/models.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/hr/fleet/models.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/hr/fleet/models.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/hr/fleet/models.html)

- [Master](https://www.odoo.com/documentation/master/applications/hr/fleet/models.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/hr/fleet/models.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/hr/fleet/models.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/hr/fleet/models.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](new_vehicle.html)|
- [previous](../fleet.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Fleet](../fleet.html)»
- [Models & manufacturers]()

# Models & manufacturers[](#models-manufacturers)

Odoo’s** Fleet** app categorizes each vehicle by* manufacturer* and* model*(e.g.`BMW`,`X2`). Before a vehicle can be added to the Odoo database, its[ manufacturer](#fleet-manufacturers)and[ model](#fleet-add-model)record must already exist in the database.

## Manufacturers[](#manufacturers)

Odoo’s** Fleet** app comes preconfigured with sixty-seven commonly used car and bicycle manufacturers in the database, along with their logos. To view the pre-loaded manufacturers, go to Fleet app ‣ Configuration ‣ Manufacturers, and the Manufacturers dashboard loads.

The default filter,With Models, displays only manufacturers that already have vehicle models. Remove the default filter to view* all* manufacturers.

Manufacturers are listed alphabetically, and each card shows how many specific[ models](#fleet-models)are configured for each particular manufacturer.

### Add a manufacturer[](#add-a-manufacturer)

To add a new manufacturer to the database, click New in the upper-left corner of the Manufacturers dashboard, and a blank manufacturers form loads. Type the name of the manufacturer in the Name field, and select an image to upload for the Logo.

## Models[](#models)

When adding a vehicle to the fleet, specify the vehicle model to maintain updated records, which keeps track of specific details, like vehicle capacity and parts compatibility.

Unlike[ manufacturers](#fleet-manufacturers), models do** not** come preconfigured in the** Fleet** app. When a new vehicle model joins the fleet, the model (and, if necessary, the manufacturer)**must** be[ added to the database](#fleet-add-model).

### Add a model[](#add-a-model)

To add a new vehicle model, navigate to Fleet app ‣ Configuration ‣ Models. Click New in the upper-left corner, and enter the following information on the new model form.

Note

 Depending on the installed[ localization](../../finance/fiscal_localizations.html), some fields or sections may not appear.

- 

Model name: Enter the model name in the field.

- 

Manufacturer: Using the drop-down menu, select the manufacturer. If it is not configured,[add the manufacturer](#fleet-add-manufacturers)

- 

Vehicle Type: Using the drop-down menu, select one of two preconfigured vehicle types, either Car or Bike.

Important

 Additional vehicle types can** not** be added.**Fleet** keeps them fixed to preserve its** Payroll** integration, where vehicles may count as employee benefits.

- 

Category: Using the drop-down menu, select a[ category](#fleet-categories)for the vehicle or[ create a new one](#fleet-new-category).

Note

 No categories come preconfigured in Odoo’s** Fleet** app. All categories must be added to the database.

### Information tab[](#information-tab)

In the Information tab, specify details about the car model, such as the car size, passenger capacity, and engine information.

#### Model[](#model)

- 

Model Year: Enter the year the vehicle was manufactured.

- 

Seating Capacity: Enter how many passengers the vehicle can accommodate.

- 

Number of Doors: Enter the number of doors the vehicle has.

- 

Color: Enter the color of the vehicle.

- 

Trailer Hitch: Tick this checkbox if the vehicle has a trailer hitch installed.

#### Salary[](#salary)

The Salary section** only** appears if the company has their localization setting set to Belgium. The cost values are all* monthly*, with the exception of the Catalog Value (VAT Incl.).

- 

Can be requested: Enable this checkbox if employees can request this model vehicle, if a vehicle is part of their employee contract.

- 

Catalog Value (VAT Incl.): Enter the MSRP for the vehicle at the time of purchase or lease.

- 

C02 fee: Represents the carbon dioxide emission fee paid to the Belgian government. This value is automatically calculated, based on Belgian laws and regulations, and** cannot** be modified. The value is based on the figure entered in the CO2 Emissions field (in the Engine section of the Information tab) on the vehicle form.

Important

 Modifying the CO2 Emissions field adjusts the value in the CO2 fee field.

- 

Cost (Depreciated): Enter the monthly vehicle cost, which appears in the salary configurator for future employees. This value impacts the gross and net salary of the employee assigned to the vehicle. This figure is depreciated over time, according to local tax laws. The Cost (Depreciated)does** not** depreciate automatically on the* vehicle model*, it only depreciates based on the* contract* linked to a specific vehicle.

- 

Total Cost (Depreciated): This value is the combination of the Cost (Depreciated)and the C02 fee fields. It also depreciated over time.

#### Engine[](#engine)

- 

Fuel Type: Using the drop-down menu, select the type of fuel the vehicle uses. The default options are Diesel,Gasoline,Full Hybrid Plug-in Hybrid Diesel,Plug-in Hybrid Gasoline,CNG,LPG,Hydrogen, or Electric.

- 

Range: Enter the distance the vehicle can travel on one tank of gas, or one battery charge, in miles (mi) or kilometers (km). To change the unit of distance, click the drop-down next to the km or mi field, and select the desired unit of distance.

- 

CO2 Emissions: Enter the average carbon dioxide emissions the vehicle produces in grams per kilometer (g/km) or miles (g/mi). This information is provided by the car manufacturer.

- 

Emission Standard: Enter the regulatory test procedure or guideline used to determine the CO2 Emissions, such as the EPA or Euro 6.

- 

Transmission: Using the drop-down menu, select the type of transmission, either Manual or Automatic.

- 

Power Unit: Using the drop-down menu, select how the vehicle’s power is measured, either in kilowatts or horsepower.

- 

Power: If the vehicle is electric or hybrid, enter the power the vehicle uses in kilowatts (kW). This field only appears if kW is selected for the Power field.

- 

Horsepower: Enter the vehicle’s horsepower (hp) in this field. This field only appears if Horsepower is selected for the Power field.

- 

Horsepower Taxation: Enter the amount of taxes incurred according to the engine specifications. The number is dependent on the local tax laws, therefore it is recommended to check with the accounting department to ensure the correct taxation amount is entered. This field only appears if the Power field is set to Horsepower(which changes the Power field to Range) .

- 

Tax Deduction: The percentage that can be deducted from taxes is populated based on the localization, and** cannot** be modified. This field only appears for certain localizations.

### Vendors tab[](#vendors-tab)

Specify the vendors a vehicle can be purchased from in this tab. With proper setup,[requests for quotations](../../inventory_and_mrp/purchase/manage_deals/rfq.html)for vehicles can be created through Odoo’s** Purchase** app.

To add a vendor, click the Add Vendors block in the Vendors tab. This opens an Add: Vendors pop-up window, with a list of all the vendors currently in the database. Add any preexisting vendors by clicking the checkbox next to the vendor name, then click Select. No limitations exist on the number of vendors that can be added to this list.

If a vendor is* not* already in the database, add a new vendor by clicking New in the bottom-left of the Add: Vendors pop-up window. In the Create Vendors form that appears,[enter the necessary information](../../essentials/contacts.html), then click Save & Close to add the vendor, or click Save & New to add the current vendor and create another new vendor.

Tip

 Vendors are stored in the** Contacts** application.

## Model category[](#model-category)

To aid with fleet organization, it is recommended to have vehicle models housed under a specific category. Model categories are set on the[ vehicle model form](#fleet-add-model).

Odoo does** not** come with any categories preconfigured; all categories** must** be added.

To view any categories currently set up in the database, navigate to Fleet app ‣ Configuration ‣ Categories. All categories are displayed in a list view.

### Add a new model category[](#add-a-new-model-category)

To add a new category, click the New button in the top-left corner of the Categories dashboard. A new entry line appears at the bottom of the list. Type in the new category, then either click Save, or click anywhere on the screen, to save the entry.

To reorganize how the categories appear in the list, click on the**(draggable)icon to the left of any desired category name, and drag the line to the desired position.

The order of the list does* not* affect the database in any way. However, it may be preferable to view the vehicle categories in a specific order, for example, by size, or the number of passengers the vehicle can carry.

Note

 When used with the** Inventory** app, the Max Weight and Max Volume fields track a vehicle’s capacity. This helps manage in-house deliveries by[ showing how much space and weight remain for loading products](../../inventory_and_mrp/inventory/shipping_receiving/setup_configuration/dispatch.html).
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/hr/fleet/models.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](new_vehicle.html)|
- [previous](../fleet.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Fleet](../fleet.html)»
- [Models & manufacturers]()