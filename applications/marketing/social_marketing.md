> Source: https://www.odoo.com/documentation/19.0/applications/marketing/social_marketing.html

---

[docs](../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/marketing/social_marketing.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/marketing/social_marketing.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/marketing/social_marketing.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/marketing/social_marketing.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/marketing/social_marketing.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/marketing/social_marketing.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/marketing/social_marketing.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/marketing/social_marketing.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/marketing/social_marketing.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/marketing/social_marketing.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/marketing/social_marketing.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/marketing/social_marketing.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/marketing/social_marketing.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/marketing/social_marketing.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/marketing/social_marketing.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/marketing/social_marketing.html)

- [Master](https://www.odoo.com/documentation/master/applications/marketing/social_marketing.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/marketing/social_marketing.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/marketing/social_marketing.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/marketing/social_marketing.html)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](social_marketing/social_posts.html)|
- [previous](surveys/analysis.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Marketing](../marketing.html)»
- [Social Marketing]()

# Social Marketing[](#social-marketing)

Odoo’s* Social Marketing* application helps content marketers create and schedule posts, manage various social media accounts, analyze content effectiveness, and engage directly with social media followers in one, centralized location.

See also

- 

[ Odoo Tutorials: Marketing](https://www.odoo.com/slides/marketing-27)
[

#### Social posts

 Discover everything there is to know about how to create and customize social media posts using Odoo.
](social_marketing/social_posts.html)[

#### Social campaigns

 Learn about all the different campaign and marketing tools this application has to offer.
](social_marketing/social_campaigns.html)

## Social media accounts[](#social-media-accounts)

In order to create social posts and analyze content with Odoo* Social Marketing*, social media accounts** must** be added as a* stream* on the application’s main dashboard.

Note

 Be aware that personal profiles** cannot** be added as a stream. The main use of Odoo* Social Marketing* is to manage and analyze business accounts on social media platforms.

Warning

 Odoo* Social Marketing* has some limitations in regards to social media accounts. For example, Odoo** cannot** handle a large quantity of various pages (e.g. ~40 pages) under the same company. The same limitations are present in a multi-company environment because of how the API is constructed.

Warning

 In multi-company environments, if every company doesn’t activate a page at once, it will result in a permission error.

For example, if Company 1 is the only company selected from the main Odoo dashboard, and activates* Facebook Page 1* and* Facebook Page 2*, then those pages will be accesible on the* Social Marketing* dashboard.

However, if on that same database, the user adds Company 2 from the company drop-down menu in the header, and attempts to add those same streams, it results in a permission error.

## Social media streams[](#social-media-streams)

To add a social media business account as a stream, navigate to Social Marketing app and select the Add A Stream button located in the upper-left corner. Doing so reveals an Add a Stream pop-up window.

In the Add a Stream pop-up window, choose to Link a new account for a business from any of the following popular social media platforms:Facebook,Instagram,LinkedIn,Twitter, and YouTube.

After clicking the desired social media outlet from the Add a Stream pop-up window, Odoo navigates directly to that specific social media outlet’s authorization page, where permission must be granted, in order for Odoo to add that particular social media account as a stream to the* Social Marketing* application.

Once permission is granted, Odoo navigates back to the Feed on the main Social Marketing dashboard, and a new column, with that account’s posts, is added. Accounts/streams can be added at any time.

Important

 A Facebook page can be added as long as the Facebook account that grants permission is the administrator for the page. It should also be noted that different pages can be added for different streams.

Note

 Instagram accounts are added through a Facebook login because it uses the same API. This means, an Instagram account needs to be linked to a Facebook account in order for it to show up as a stream in Odoo.

## Social media page[](#social-media-page)

Another way to quickly link social media accounts to Odoo* Social Marketing* can be done on the Social Media page. To access the Social Media page, navigate to Social Marketing app ‣ Configuration ‣ Social Media.

On the Social Media page there is a collection of all social media options, each complete with a Link account button:Facebook,Instagram,LinkedIn,Twitter,YouTube, and Push Notifications.

## Social accounts page[](#social-accounts-page)

To see a list of all social accounts and websites linked to the database, go to Social Marketing app ‣ Configuration ‣ Social Accounts. This Social Accounts display the Name, the Handle/Short Name, the Social Media platform, who it was Created by, and the Company to which it is associated.

To edit/modify any of the social accounts on this page, simply select the desired account from the list on this page, and proceed to make any adjustments necessary.

## Social streams page[](#social-streams-page)

To view a separate page with all the social media streams that have been added to the main* Social Marketing* dashboard, navigate to Social Marketing app ‣ Configuration ‣ Social Streams.

Here, the social stream information is organized in a list with the Social Media, the Title of the stream, the Type of the stream (e.g.Posts,Keyword, etc.), who it was Created by, and the Company to which it is associated.

To modify any stream’s information, simply click the desired stream from the list, and proceed to make any necessary adjustments.

## Visitors[](#visitors)

To see a complete overview of all the people who have visited the website(s) connected to the database, navigate to Social Marketing app ‣ Visitors.

Here, Odoo provides a detailed layout of all the visitors’ pertinent information in a default kanban view. If visitors already have contact information in the database, the option to send them an Email and/or an SMS is available.

This same visitor data can also be viewed as a list or a graph. Those view options are located in the upper-right corner of the Visitors page.

- [Social posts](#)
  - [Posts page](#)
    - [Posts](social_marketing/social_posts.html#posts)
    - [Create leads from comments](social_marketing/social_posts.html#create-leads-from-comments)
    - [Insights](social_marketing/social_posts.html#insights)
  - [Create and post social media content](#)
    - [Post detail form](#)
      - [Company](social_marketing/social_posts.html#company)
      - [Post on](social_marketing/social_posts.html#post-on)
      - [Message](social_marketing/social_posts.html#message)
      - [Attach Images](social_marketing/social_posts.html#attach-images)
      - [Campaign](social_marketing/social_posts.html#campaign)
      - [When](social_marketing/social_posts.html#when)
      - [Push Notification Options](social_marketing/social_posts.html#push-notification-options)
- [Social marketing campaigns](#)
  - [Campaigns page](social_marketing/social_campaigns.html#campaigns-page)
  - [Create social marketing campaigns](social_marketing/social_campaigns.html#create-social-marketing-campaigns)
  - [Edit social marketing campaigns](social_marketing/social_campaigns.html#edit-social-marketing-campaigns)
  - [Social marketing campaign templates](social_marketing/social_campaigns.html#social-marketing-campaign-templates)
  - [Add content and communications to campaigns](social_marketing/social_campaigns.html#add-content-and-communications-to-campaigns)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/marketing/social_marketing.rst)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](social_marketing/social_posts.html)|
- [previous](surveys/analysis.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Marketing](../marketing.html)»
- [Social Marketing]()