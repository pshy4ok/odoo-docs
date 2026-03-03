> Source: https://www.odoo.com/documentation/19.0/applications/websites/livechat/ratings.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/websites/livechat/ratings.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/websites/livechat/ratings.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/websites/livechat/ratings.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/websites/livechat/ratings.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/websites/livechat/ratings.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/websites/livechat/ratings.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/websites/livechat/ratings.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/websites/livechat/ratings.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/websites/livechat/ratings.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/websites/livechat/ratings.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/websites/livechat/ratings.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/websites/livechat/ratings.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/websites/livechat/ratings.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/websites/livechat/ratings.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/websites/livechat/ratings.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/websites/livechat/ratings.html)

- [Master](https://www.odoo.com/documentation/master/applications/websites/livechat/ratings.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/websites/livechat/ratings.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/websites/livechat/ratings.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/websites/livechat/ratings.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](responses.html)|
- [previous](../livechat.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Websites](../../websites.html)»
- [Live Chat](../livechat.html)»
- [Ratings]()

# Ratings[](#ratings)

At the end of a** Live Chat** conversation, customers have the opportunity to rate the quality of support they received from the live chat* operator*. Customers provide ratings as soon as they close the conversation. This allows operators to receive immediate feedback on their performance. It also allows customers to share any final comments before leaving the chat window.

## Rate live chat conversations[](#rate-live-chat-conversations)

Customers end a live chat conversation by clicking the**(close)icon in the upper right-hand corner of the chat window. They are then prompted to select an icon that reflects their level of satisfaction. The icons represent the following ratings:

- 

**Satisfied**- green**(smile)icon

- 

** Okay**- yellow**(neutral)icon

- 

** Dissatisfied**- red**(frown)icon

 Note

 When customers end a conversation, a field marked Receive a copy of this conversation appears under the* ratings* icons. Customers can enter their email either before or after they submit a rating.

If the customer selects the green**(smile)icon, they are presented with a thank you message and a Close Conversation link.

If the customer selects either the yellow**(neutral)icon or the red**(frown)icon, a text box appears. Customers can add comments in this text box to explain why they chose this rating. This message, along with the rating icon, is sent to the live chat operator.

## Publish customer ratings[](#publish-customer-ratings)

To publish a channel’s ratings on the website, first navigate to a live chat channel’s record by going to the Live Chat app and clicking on the**(vertical ellipsis)icon on the Kanban card for that team. Then, click Configure Channel to open the channel details form. Then click on the Go to Website smart button. This opens the Live Chat Channel Statistics page.

In the upper right corner of the page, click the red Unpublished slider. The slider changes from Unpublished to Published.

Note

 The customer notes submitted with the rating are* not* published on the website; they are kept internal. Only a statistical overview of the operators’ performance for the* channel* appears on the website.

### Add ratings page to site[](#add-ratings-page-to-site)

Once the rating page has been published, it has to be manually added to the website. To do this, go to the main Odoo dashboard and open the** Website** application.Website app ‣ Site ‣ Pages, then click New.

This opens a New Page pop-up window. In the Page Title field, enter` livechat`. This acts as the URL for the published webpage.

Important

 The URL* must* be named` livechat` in order for the database to recognize and connect the ratings page. After the page has been published, the page title can be changed later under the Menu Editor.

Click Create, and the newly created webpage opens. The Web Editor appears in the right panel.

The page lists the names of the Live Chat Channels whose ratings pages have been published. On the left side of the channel name is an icon, which users can click on to go to the ratings page for the respective channel.

Tip

 The icon displayed on this page is configured on the live chat channel’s configuration page. To update this image, navigate to the Live Chat app and click on the**(vertical ellipsis)icon on the Kanban card for that team. Then, click Configure Channel to open the channel details form. Click the**(pencil)icon in the image box to upload an image.

Make any desired changes or additions to this page, then click Save in the top right of the webpage editor. The website editor side panel closes, and the webpage remains on the screen.

To publish the` livechat` webpage, return to the list of webpages by navigating to Site ‣ Content ‣ Pages. Click the checkbox to the left of` livechat` in the list of pages to select the page and highlight the line. Then, click the checkbox under the column labeled Is Published. The field with the checkbox is highlighted in white. Click the checkbox a second time to activate the Is Published box. The webpage is now published.

Once the page has been added to the site, ratings are set to be published by default. However, individual ratings can be manually selected to be hidden from the public. The rating is still included in internal reports, and can still be viewed by internal teams. However, public website visitors and portal users do not have access.

See[ Hide individual ratings](#livechat-overview-hide-ratings)for more information.

## Customer ratings report[](#customer-ratings-report)

The Customer Ratings report (Live Chat ‣ Report ‣ Customer Ratings) displays an overview of the ratings received on live chat conversations, as well as any additional comments submitted with the rating.

The report defaults to a Kanban view, with each rating represented by a different card. To switch to a different view, click on one of the icons in the upper-right corner of the screen. The report is available in* list* view,*pivot* view, and* graph* view.

Click on an individual rating to see additional details about the conversation, and the rating.

### Hide individual ratings[](#hide-individual-ratings)

Ratings are set to be published by default. However, individual ratings can be manually selected to be hidden from the public. The rating is still included in internal reports, and can still be viewed by internal teams. However, public website visitors and portal users do not have access.

To hide a rating, go to Live Chat app ‣ Report ‣ Customer Ratings. Click on the Kanban card for the rating to be hidden. On the individual rating’s detail page, check the box labeled Visible Internally Only.

See also

- 

[ Live Chat](../livechat.html)

- 

[Commands and canned responses](responses.html)

- 

[Website](../website.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/websites/livechat/ratings.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](responses.html)|
- [previous](../livechat.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Websites](../../websites.html)»
- [Live Chat](../livechat.html)»
- [Ratings]()