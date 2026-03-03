> Source: https://www.odoo.com/documentation/19.0/applications/websites/ecommerce/performance.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/websites/ecommerce/performance.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/websites/ecommerce/performance.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/websites/ecommerce/performance.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/websites/ecommerce/performance.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/websites/ecommerce/performance.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/websites/ecommerce/performance.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/websites/ecommerce/performance.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/websites/ecommerce/performance.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/websites/ecommerce/performance.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/websites/ecommerce/performance.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/websites/ecommerce/performance.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/websites/ecommerce/performance.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/websites/ecommerce/performance.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/websites/ecommerce/performance.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/websites/ecommerce/performance.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/websites/ecommerce/performance.html)

- [Master](https://www.odoo.com/documentation/master/applications/websites/ecommerce/performance.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/websites/ecommerce/performance.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/websites/ecommerce/performance.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/websites/ecommerce/performance.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](google_merchant_center.html)|
- [previous](order_handling.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Websites](../../websites.html)»
- [eCommerce](../ecommerce.html)»
- [Performance management]()

# Performance management[](#performance-management)

Odoo integrates a variety of tools to analyze and improve the performance of your e-commerce website.

## Data monitoring[](#data-monitoring)

**Website** allows monitoring and analysis of the sales performance of your e-commerce. To access the** reporting view**, go to Website ‣ Reporting ‣ eCommerce. This dashboard helps you monitor everything related to sales, such as sales performance per product, category, day, etc.

By clicking Measures, you can select the type of measurement used, such as:

- 

Margin;

- 

Qty Invoiced;

- 

Untaxed Total;

- 

Volume;

- 

…

Other options include** multiple views (Pivot, etc.), comparison** by periods or years, and directly insert in spreadsheet, etc.

## Analytics[](#analytics)

It is possible to link your Odoo website with[ Plausible.io](../website/reporting/analytics.html#analytics-plausible)and[ Google Analytics](../website/reporting/analytics.html#analytics-google-analytics).

## Email queue optimization[](#email-queue-optimization)

For websites handling flash sales (e.g., event ticket sales) or experiencing high traffic spikes, order confirmation emails can become a performance bottleneck, potentially slowing down the checkout process for other customers.

To improve performance, these emails can be queued and processed separately from the order confirmation flow. This is managed by the Sales: Send pending emails scheduled action, which sends queued emails as soon as possible.

To enable asynchronous email sending:

- 

Enable the[ developer mode](../../general/developer_mode.html).

- 

Go to Settings ‣ Technical ‣ System Parameters and set the sale.async_emails system parameter to` True`.

- 

Go to Settings ‣ Technical ‣ Scheduled Actions and ensure that the Sales: Send pending emails scheduled action is enabled.

Caution

 Enabling this feature may delay order confirmation and invoice emails by a few minutes. It is recommended only for high-traffic websites, as it can introduce unnecessary delays for e-commerce websites with moderate traffic.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/websites/ecommerce/performance.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](google_merchant_center.html)|
- [previous](order_handling.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Websites](../../websites.html)»
- [eCommerce](../ecommerce.html)»
- [Performance management]()