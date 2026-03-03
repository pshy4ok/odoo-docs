> Source: https://www.odoo.com/documentation/19.0/applications/websites/website/reporting/analytics.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/websites/website/reporting/analytics.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/websites/website/reporting/analytics.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/websites/website/reporting/analytics.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/websites/website/reporting/analytics.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/websites/website/reporting/analytics.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/websites/website/reporting/analytics.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/websites/website/reporting/analytics.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/websites/website/reporting/analytics.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/websites/website/reporting/analytics.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/websites/website/reporting/analytics.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/websites/website/reporting/analytics.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/websites/website/reporting/analytics.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/websites/website/reporting/analytics.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/websites/website/reporting/analytics.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/websites/website/reporting/analytics.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/websites/website/reporting/analytics.html)

- [Master](https://www.odoo.com/documentation/master/applications/websites/website/reporting/analytics.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/websites/website/reporting/analytics.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/websites/website/reporting/analytics.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/websites/website/reporting/analytics.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](link_tracker.html)|
- [previous](../reporting.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Websites](../../../websites.html)»
- [Website](../../website.html)»
- [Reporting](../reporting.html)»
- [Website analytics]()

# Website analytics[](#website-analytics)

Website analytics helps website owners monitor how people use their site. It provides data on visitor demographics, behavior, and interactions, helping improve websites and marketing strategies.

You can track your Odoo website’s traffic using[ Plausible.io](#analytics-plausible)or[ Google Analytics](#analytics-google-analytics). We recommend using Plausible.io as it is privacy-friendly, lightweight, and easy to use.

The Plausible Analytics dashboard is also integrated into Odoo and can be accessed via Website ‣ Reporting ‣ Analytics.

## Plausible.io[](#plausible-io)

Odoo hosts its own Plausible.io server and provides a free and ready-to-use Plausible.io solution for** Odoo Online** databases that use the odoo.com domain. Odoo automatically creates and sets up your account. Start using it by going to Website ‣ Reporting ‣ Analytics.

Note

- 

 If you use a custom[ domain name](../configuration/domain_names.html)(e.g.,`example.com`), you need to create your own Plausible.io account and subscription.

- 

**If you already have a Plausible.io account** and you want to connect it to your Odoo Online database, you must create two` ir.config.parameters` to use Plausible.io’s servers. To do so, enable the[ developer mode](../../../general/developer_mode.html#developer-mode)and go to General Settings ‣ Technical ‣ System Parameters. Click New and fill in the following Key and Value fields:
 | 

Key
 | 

 Value
 | 

` website.plausible_script`
 | 

` https://plausible.io/js/plausible.js`
 | 

` website.plausible_server`
 | 

` https://plausible.io`

 Then, follow the steps below to connect your existing account with Plausible.io servers.

Warning

 Deactivating the free Plausible.io account linked to your** Odoo Online** database will also remove the existing keys. As a result, new keys will be generated, while all historical data will remain associated with the old keys. If you plan to deactivate the account, it is recommended to save the existing keys to preserve access to that data.

If your database is hosted on** Odoo.sh** or** On-premise**, or if you wish to use your own Plausible.io account, proceed as follows:

- 

Create or sign in to a Plausible.io account using the following link:[https://plausible.io/register](https://plausible.io/register).

- 

If you are creating a new account, go through the registration and activation steps. On the Add website info page, add the Domain of your website without including` www`(e.g.,`example.odoo.com`) and change the Reporting Timezone, if necessary. Click Install Plausible to proceed to the next step. Ignore the Manual installation instructions and click Start collecting data.

- 

Once done, click the Plausible.io logo in the upper-left part of the page to access your[ list of websites](https://plausible.io/sites), then click the**(ellipsis) icon next to the website and select** Settings from the drop-down menu.

- 

In the sidebar, select Visibility, then click Add Shared link.

- 

Enter a Name, leave the Password (optional)field empty, as the Plausible analytics dashboard integration in Odoo does not support it, then click Create shared link.

- 

Copy the shared link.

- 

In Odoo, go to Website ‣ Configuration ‣ Settings.

- 

In the SEO section, enable Plausible Analytics, then paste the Shared Link Auth and click Save.

Tip

 If you have[ multiple websites](../configuration/multi_website.html), add your websites to your Plausible.io account by going to[ https://plausible.io/sites](https://plausible.io/sites)and clicking+ Add Website. In Odoo, in the** Website settings**, make sure to select the website in the Settings of Website field at the top of the page before pasting the Shared link.

Note

 Odoo automatically pushes two custom goals:`Lead Generation` and` Shop`.

See also

[ Plausible Analytics documentation](https://plausible.io/docs)

## Google Analytics[](#google-analytics)

To follow your Odoo website’s traffic with Google Analytics:

- 

Create or sign in to a Google account using the following link:[https://analytics.google.com](https://analytics.google.com).

- 
  - 

If you are setting up Google Analytics for the first time, click Start measuring and go through the account creation step.

  - 

If you already have a Google Analytics account, sign in and click the** icon in the bottom-left corner of the page to access the** Admin** page. Then, click+ Create and select Property from the drop-down menu.

- 

Complete the next steps:[property creation](https://support.google.com/analytics/answer/9304153?hl=en/&visit_id=638278591144564289-3612494643&rd=2#property), business details and business objectives.

- 

When you reach the** Data collection** step, choose the Web platform.

- 

Set up your data stream: Specify your Website URL and a Stream name, then click Create & continue.

- 

Copy the Measurement ID.

- 

In Odoo, go to Website ‣ Configuration ‣ Settings.

- 

In the SEO section, enable Google Analytics, then paste the Measurement ID and click Save.

Tip

 If you have[ multiple websites](../configuration/multi_website.html)with separate domains, it is recommended to create[ one property](https://support.google.com/analytics/answer/9304153?hl=en/&visit_id=638278591144564289-3612494643&rd=2#property)per domain. In Odoo, in the** Website settings**, make sure to select the website in the Settings of Website field at the top of the page before pasting the Measurement ID.

See also

[ Google documentation on setting up Analytics for a website](https://support.google.com/analytics/answer/1008015?hl=en/)

## Google Tag Manager[](#google-tag-manager)

Google Tag Manager is a tag management system that allows you to easily update measurement codes and related code fragments, collectively known as tags on your website or mobile app, directly through the code injector.

Note

 GTM is not an analytics tool and does not offer reporting features; it is used to collect data and works alongside Google Analytics to provide more detailed insights. In order to use GTM properly, it is recommended to configure Google Analytics as well.

For more information refer to the[ documentation on linking Google Analytics and Google Tag Manager](https://support.google.com/tagmanager/answer/9442095?hl=en).

Warning

- 

 Some GTM tags use data layers (e.g., advanced eCommerce tracking data layers) to retrieve variables and send them to Google Analytics. Data layers are currently not managed in Odoo.

- 

Google Tag Manager may not be compliant with local data protection regulations.

To configure GTM, proceed as follows:

- 

Create or sign in to a Google account by going to[ https://tagmanager.google.com/](https://tagmanager.google.com/).

- 

In the Accounts tab, click Create Account.

- 

Enter an Account Name and select the account’s Country.

- 

Enter your website’s URL in the Container name field and select the Target platform.

- 

Click Create and agree to the Terms of Service.

- 

Copy the`<head>`and`<body>`codes from the popup window. Then, go to your website, click Edit, go to the Theme tab, scroll down to the Advanced section, then click<head>and</body>next to Code Injection to paste the codes.

Note

 The data is collected in the marketing tools used to monitor the website (e.g., Google Analytics, Plausible, Facebook Pixel), not in Odoo.

See also

[ Setting up click triggers on Google](https://support.google.com/tagmanager/answer/7679320?hl=en&ref_topic=7679108&sjid=17684856364781654579-EU)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/websites/website/reporting/analytics.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](link_tracker.html)|
- [previous](../reporting.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Websites](../../../websites.html)»
- [Website](../../website.html)»
- [Reporting](../reporting.html)»
- [Website analytics]()