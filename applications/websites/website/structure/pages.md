> Source: https://www.odoo.com/documentation/19.0/applications/websites/website/structure/pages.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/websites/website/structure/pages.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/websites/website/structure/pages.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/websites/website/structure/pages.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/websites/website/structure/pages.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/websites/website/structure/pages.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/websites/website/structure/pages.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/websites/website/structure/pages.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/websites/website/structure/pages.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/websites/website/structure/pages.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/websites/website/structure/pages.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/websites/website/structure/pages.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/websites/website/structure/pages.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/websites/website/structure/pages.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/websites/website/structure/pages.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/websites/website/structure/pages.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/websites/website/structure/pages.html)

- [Master](https://www.odoo.com/documentation/master/applications/websites/website/structure/pages.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/websites/website/structure/pages.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/websites/website/structure/pages.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/websites/website/structure/pages.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](header_footer.html)|
- [previous](../structure.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Websites](../../../websites.html)»
- [Website](../../website.html)»
- [Structure](../structure.html)»
- [Pages]()

# Pages[](#pages)

Odoo allows you to create pages for your website and customize their content and appearance to your needs.

**Static** pages, such as the homepage or any[ custom-created](#website-pages-page-creation), contain fixed content that does not change dynamically. You can manually create these pages, define their URLs, and adapt their[ properties](#website-pages-page-management)as needed.**Dynamic** pages, on the other hand, are generated dynamically. All pages generated automatically by Odoo, for example, when you install an app or module (e.g.,`/shop` or`/blog`) or publish a new product or[ blog post](../../blog.html), are dynamic pages and are therefore managed differently.

## Page creation[](#page-creation)

Website pages can be created from the** frontend** and the** backend**. To create a new website page, proceed as follows:

- 
  - 

Either open the** Website** app, click+ New in the top-right corner, then select Page;

  - 

Or go to Website ‣ Site ‣ Pages and click New.

- 

In the New Page selection menu, click on a template. They are sorted by type:

  - 

Basic: Multi-purpose page. A blank page is also available to start from scratch.

  - 

About: Information about your brand.

  - 

Landing Pages: Summary of company content and info.

  - 

Gallery: Photos and media showcase.

  - 

Services: Focus on what you’re selling and contact.

  - 

Pricing Plans: Highlight on subscription and prices.

  - 

Team: The people behind your company.

  - 

Custom: To select a custom template. To add a template to this category, open the page you want to save as a template, then go to Site ‣ Properties, enter the Page Title,[edit the page’s properties](#website-pages-page-properties), enable Is a template, and click Save.

- 

Enter a Page Title; this title is used in the menu and the page’s URL.

- 

Click Create.

- 

If needed,[customize the page’s content and appearance](../web_design.html)using the website editor, then click Save.

- 

[Publish](#website-pages-un-publish-page)the page.

Tip

 Disable Add to menu if the page should not appear in the menu.

## Page management[](#page-management)

### Publishing/unpublishing pages[](#publishing-unpublishing-pages)

Pages need to be published to make them visible to website visitors. To publish or unpublish a page, access it and toggle the switch in the upper-right corner from Unpublished to Published, or vice versa.

Note

 It is also possible to:

- 

Publish/unpublish a page from the[ page properties](#website-pages-page-properties), where you can define a publishing date and/or restrict the page’s visibility if needed;

- 

Publish/unpublish several pages at once: go to Website ‣ Site ‣ Pages, select the pages, then click Action and select Publish or Unpublish.

Alternatively, you can define any[ static page](#website-pages-page-type)as your homepage by going to Website ‣ Site ‣ Properties. Select the Publish tab and enable Use as Homepage.

### Page properties[](#page-properties)

To modify a[ static page’s](#website-pages-page-type)properties, access the page you wish to modify, then go to Site ‣ Properties, where you can change the following properties:

- 

Page URL: Modify the page URL in the field. In this case, you can redirect the old URL to the new one if needed. To do so, enable Redirect old URL, then select the Type of[ redirection](#website-pages-url-redirection):

  - 

301 Moved permanently: to redirect the page permanently.

  - 

302 Moved temporarily: to redirect the page temporarily.

- 

In Menu: Disable if you don’t want the page to appear in the menu.

- 

Is Homepage: Enable if you want the page to be the homepage of your website.

- 

Published: Enable to publish the page.

- 

Publishing Date: To publish the page at a specific date and time, click the field, set the date and time, then press** Enter** or click Apply to validate your selection.

- 

Indexed: Disable if you don’t want the page to appear in search engine results.

- 

Visibility: Select who can access the page:

  - 

Public: Everyone can access the page.

  - 

Signed In: Only signed-in users can access the page.

  - 

Restricted Group: Select the[ user access group(s)](../../../general/users/access_rights.html)in the Authorized group field.

  - 

With Password: Type the password required to access the page in the Password field.

- 

Is a template: Toggle the switch to save the page as a template and add it to the Custom category.

Tip

* Some* of these properties can also be modified in batch from Website ‣ Site ‣ Pages.

#### Duplicating pages[](#duplicating-pages)

To duplicate a page, access the page, then go to Site ‣ Properties, and click Duplicate Page. Enter a Page Name, then click OK. By default, the new page is added after the duplicated page in the menu, but you can remove it from the menu or change its position using the[ menu editor](header_footer.html).

#### Deleting pages[](#deleting-pages)

To delete a page, proceed as follows:

- 

Access the page, then go to Site ‣ Properties and click Delete Page.

- 

A pop-up window shows all links referring to the page you want to delete, organized by category. To ensure website visitors don’t land on an error page, you must update all the links on your website referring to the page. To do so, expand a category, then click on a link to open it in a new window. Alternatively, you can set up a[ redirection](#website-pages-url-redirection)for the deleted page.

- 

Once you have updated the links (or set up a[ redirection](#website-pages-url-redirection)), tick the I am sure about this check box, then click OK.

### URL redirect mapping[](#url-redirect-mapping)

URL redirect mapping consists in sending visitors and search engines to a URL different from the one they initially requested. This technique is used, for example, to prevent broken links when you[ delete a page](#website-pages-delete-page),[modify its URL](#website-pages-page-properties), or migrate your site from another platform to an Odoo[ domain](../configuration/domain_names.html). It can also be used to improve[ Search Engine Optimization (SEO)](seo.html).

To access existing URL redirections and create new ones,[activate the developer mode](../../../general/developer_mode.html)and go to Website ‣ Configuration ‣ Redirects.

Note

- 

 A redirect record is added automatically every time you[ modify a page’s URL](#website-pages-page-properties)and enable Redirect Old URL.

- 

You can set up redirections for[ static and dynamic pages](#website-pages-page-type).

To create a new redirection, click the New button, then fill in the fields:

- 

Name: Enter a name to identify the redirect.

- 

Action: Select the type of redirection:

  - 

404 Not found: visitors are redirected to a 404 error page when they try to access an unpublished or deleted page.

  - 

301 Moved Permanently: for permanent redirections of unpublished or deleted[ static pages](#website-pages-page-type). The new URL is shown in search engine results, and the redirect is cached by browsers.

  - 

302 Moved Temporarily: for short-term redirections, for example, if you are redesigning or updating a page. The new URL is neither cached by browsers nor shown in search engine results.

  - 

308 Redirect/Rewrite: for permanent redirections of existing[ dynamic pages](#website-pages-page-type). The URL is renamed; the new name is shown in search engine results and is cached by browsers. Use this redirect type to rename a dynamic page, for example, if you wish to rename`/shop` into`/market`.

- 

URL from: Enter the URL to be redirected (e.g.,`/about-the-company`) or search for the desired[ dynamic page](#website-pages-page-type)and select it from the list.

- 

URL to: For 301, 302, and 308 redirects, enter the URL to be redirected to. If you want to redirect to an external URL, include the protocol (e.g.,`https://`).

- 

Website: Select a specific website.

- 

Sequence: To define the order in which redirections are performed, e.g., in the case of redirect chains (i.e., a series of redirects where one URL is redirected to another one, which is itself further redirected to another URL).

Toggle the Activate switch to deactivate the redirection.

Important

 404, 301, and 302 redirections are meant to migrate traffic from[ unpublished](#website-pages-un-publish-page)or[ deleted](#website-pages-delete-page)pages to* new* pages, while the 308 redirect is used for* permanent* redirections of* existing* pages.

See also

- 

[ Google documentation on redirects and search](https://developers.google.com/search/docs/crawling-indexing/301-redirects)

- 

[Search Engine Optimization (SEO)](seo.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/websites/website/structure/pages.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](header_footer.html)|
- [previous](../structure.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Websites](../../../websites.html)»
- [Website](../../website.html)»
- [Structure](../structure.html)»
- [Pages]()