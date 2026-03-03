> Source: https://www.odoo.com/documentation/19.0/applications/services/field_service/planning_itinerary.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/services/field_service/planning_itinerary.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/services/field_service/planning_itinerary.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/services/field_service/planning_itinerary.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/services/field_service/planning_itinerary.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/services/field_service/planning_itinerary.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/services/field_service/planning_itinerary.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/services/field_service/planning_itinerary.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/services/field_service/planning_itinerary.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/services/field_service/planning_itinerary.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/services/field_service/planning_itinerary.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/services/field_service/planning_itinerary.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/services/field_service/planning_itinerary.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/services/field_service/planning_itinerary.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/services/field_service/planning_itinerary.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/services/field_service/planning_itinerary.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/services/field_service/planning_itinerary.html)

- [Master](https://www.odoo.com/documentation/master/applications/services/field_service/planning_itinerary.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/services/field_service/planning_itinerary.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/services/field_service/planning_itinerary.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/services/field_service/planning_itinerary.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](worksheets.html)|
- [previous](product_management.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Services](../../services.html)»
- [Field Service](../field_service.html)»
- [Planning an itinerary]()

# Planning an itinerary[](#planning-an-itinerary)

By default,**Odoo Field Service** shows a static map where all task locations for the day are pinned. To make it more useful for the field service workers, it is possible to display an itinerary on the map using MapBox. To do so, enable the** Map Routes** feature as follows:

- 

Create or sign in to a MapBox account using the following link:[https://www.mapbox.com/](https://www.mapbox.com/).

- 

[Create a token](https://docs.mapbox.com/help/getting-started/access-tokens/#adding-url-restrictions-to-access-tokens).

- 

Go to the[ Access tokens page on Mapbox](https://account.mapbox.com/access-tokens/)and copy your token.

- 

In Odoo, go to the Settings app and scroll down to the Integrations section. Paste your Mapbox access token in the Token field under Map Routes, and click Save.

## Displaying your itinerary on a map[](#displaying-your-itinerary-on-a-map)

Important

 For a field service task to be featured on the map, a** valid address** must be provided for the customer.

To display your tasks on a map, go to Field Service ‣ My Tasks ‣ Map. To create your itinerary, Odoo sorts out your field service tasks based on their Planned Date to show the way from one location to the next.

To open your itinerary on the Google Maps website or app, click View in Google Maps. Google Maps includes your current location as a starting point for your itinerary.

Tip

- 

 By default, the map shows today’s tasks. Remove the Today filter in the search bar to display all tasks. Your tasks are then sorted by date in the left column.

- 

Click your task in the left column or the map pin to display the task’s details. From there, you can Open the task or click Navigate to to get an itinerary from your current location to this specific task’s location.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/services/field_service/planning_itinerary.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](worksheets.html)|
- [previous](product_management.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Services](../../services.html)»
- [Field Service](../field_service.html)»
- [Planning an itinerary]()