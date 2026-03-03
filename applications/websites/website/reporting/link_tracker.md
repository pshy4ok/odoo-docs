> Source: https://www.odoo.com/documentation/19.0/applications/websites/website/reporting/link_tracker.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/websites/website/reporting/link_tracker.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/websites/website/reporting/link_tracker.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/websites/website/reporting/link_tracker.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/websites/website/reporting/link_tracker.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/websites/website/reporting/link_tracker.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/websites/website/reporting/link_tracker.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/websites/website/reporting/link_tracker.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/websites/website/reporting/link_tracker.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/websites/website/reporting/link_tracker.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/websites/website/reporting/link_tracker.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/websites/website/reporting/link_tracker.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/websites/website/reporting/link_tracker.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/websites/website/reporting/link_tracker.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/websites/website/reporting/link_tracker.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/websites/website/reporting/link_tracker.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/websites/website/reporting/link_tracker.html)

- [Master](https://www.odoo.com/documentation/master/applications/websites/website/reporting/link_tracker.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/websites/website/reporting/link_tracker.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/websites/website/reporting/link_tracker.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/websites/website/reporting/link_tracker.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../mail_groups.html)|
- [previous](analytics.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Websites](../../../websites.html)»
- [Website](../../website.html)»
- [Reporting](../reporting.html)»
- [Link tracker]()

# Link tracker[](#link-tracker)

The link tracker allow you to create tracked links to measure your marketing campaigns’ effectiveness. They let you determine which channels bring you the most visitors and make informed decisions.

## Configuration[](#configuration)

The Link Tracker module is not installed by default. You need to enable the Email Marketing option by going to Website ‣ Configuration ‣ Settings.Alternatively, you can[ install](../../../general/apps_modules.html)the Link Tracker module itself or one of the marketing apps.

## Create a traceable URL[](#create-a-traceable-url)

To create and manage tracked links, navigate to Website ‣ Site ‣ Link Tracker. Fill in the following information and click Get tracked link to generate a tracking URL.

- 

URL: The URL which is the target of the campaign. It is automatically populated with the URL from where you access the menu.

- 

Campaign: The specific campaign the link should be associated with. This parameter is used to distinguish the different campaigns.

- 

Medium: The medium describes the category or method through which the visitor arrives at your site, such as organic search, paid search, social media ad, email, etc.

- 

Source: The source identifies the precise platform or website that referred the visitor, such as a search engine, a newsletter, or a website.

The Campaign,Medium, and Source are called UTM parameters. They are incorporated in the tracked URL.

Tip

 You can customize the[ visibility](../web_design/visibility.html#website-visibility-conditions)of building blocks using the UTM parameters, amongst other conditions.

## Tracked links overview[](#tracked-links-overview)

To get an overview of your tracked links, go to Website ‣ Site ‣ Link Tracker and scroll down to Your tracked links section.

### Statistics[](#statistics)

To measure the performance of tracked links, click the Stats button.

Scroll down to the Statistics section to get an overview of the number of clicks of your tracked links. You can display information for a specific period by clicking the All Time,Last Month, or Last Week options.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/websites/website/reporting/link_tracker.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../mail_groups.html)|
- [previous](analytics.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Websites](../../../websites.html)»
- [Website](../../website.html)»
- [Reporting](../reporting.html)»
- [Link tracker]()