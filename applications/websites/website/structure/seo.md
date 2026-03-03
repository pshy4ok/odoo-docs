> Source: https://www.odoo.com/documentation/19.0/applications/websites/website/structure/seo.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/websites/website/structure/seo.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/websites/website/structure/seo.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/websites/website/structure/seo.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/websites/website/structure/seo.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/websites/website/structure/seo.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/websites/website/structure/seo.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/websites/website/structure/seo.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/websites/website/structure/seo.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/websites/website/structure/seo.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/websites/website/structure/seo.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/websites/website/structure/seo.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/websites/website/structure/seo.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/websites/website/structure/seo.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/websites/website/structure/seo.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/websites/website/structure/seo.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/websites/website/structure/seo.html)

- [Master](https://www.odoo.com/documentation/master/applications/websites/website/structure/seo.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/websites/website/structure/seo.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/websites/website/structure/seo.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/websites/website/structure/seo.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../configuration.html)|
- [previous](header_footer.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Websites](../../../websites.html)»
- [Website](../../website.html)»
- [Structure](../structure.html)»
- [Search Engine Optimization (SEO)]()

# Search Engine Optimization (SEO)[](#search-engine-optimization-seo)

Search Engine Optimization, often abbreviated as SEO, is a digital marketing strategy to improve a website’s visibility and ranking in search engine results (e.g., in Google). It involves optimizing various elements on your website, including its content, social sharing, URLs, images, and page speed.

Note

- 

 Several modules are provided to help build the website’s content, such as[ eCommerce](../../ecommerce.html),[Blog](../../blog.html),[eLearning](../../elearning.html), and[ Forum](../../forum.html).

- 

All provided[ themes](../web_design/themes.html)are built with the[ Bootstrap](https://getbootstrap.com/)CSS framework to ensure responsive layouts across desktop, tablet, or mobile, which can support SEO.

See also

[ Magic Sheet - Optimize your website [PDF]](https://drive.google.com/drive/folders/1Ywip4tWF2DPkcBaEbeXJxIZg2CjkwKgb)

## Content optimization[](#content-optimization)

To optimize a webpage’s SEO, access the page, then go to Website ‣ Site ‣ Optimize SEO.

Note

 Changing the title of a blog post or the name of a product automatically updates the link to the related webpage. The old link still functions as a[ 301 redirect](pages.html#website-pages-url-redirection)is created, maintaining the SEO.

Tip

- 

 Click Fill with AI to automatically generate a meta title, a description, and get keyword suggestions.

- 

Remove incorrect URLs from the Broken Link field and select valid ones to prevent errors.

### Keywords and meta tags[](#keywords-and-meta-tags)

There are two types of keywords in SEO, which serve different purposes.

#### In-text keywords[](#in-text-keywords)

In-text keywords appear naturally throughout a page’s visible content (titles, headings, and body text) and help search engines determine the topic and relevance of the page. These keywords have a real impact on ranking. They cannot be edited in the optimize SEO pop-up.

Important

 It is strongly recommended to only use one H1 title per page for SEO.

#### Meta tags and meta keywords[](#meta-tags-and-meta-keywords)

**Meta tags** are HTML elements that provide information about a webpage to search engines and website visitors. They play a crucial role in SEO by helping search engines understand the content and context of a webpage and attract visitors with appealing content. They can be edited in the optimize SEO pop-up. There are two types of meta tags:

- 

Title tags specify a webpage’s title and are displayed as a clickable link in search engine results. They should be concise, descriptive, and relevant to the page’s content. You can update the title tag of your webpage or keep it empty to use the default value based on the page’s content.

- 

Description tags summarize the webpage’s content, often displayed in search engine results below the title. They are used to encourage the user to visit the page. Update the description tag of the webpage, or keep it empty to use the default description based on the page’s content.

Note

 The Preview card displays how the title and description tags should appear in search results. It also includes the URL of your page.

**Meta keywords** are placed in a hidden HTML tag`<meta name="keywords">`. Once used to describe a page’s topic, this tag is now ignored by major search engines and has little or no impact on SEO. To edit Keywords, enter the keywords you consider essential in this field and click Add to see how they are used at different levels in your content (H1, H2, page title, page description, page content) and the related searches in Google. The tool also suggests relevant keywords.

### Images[](#images)

The size of images has a significant impact on page speed, which is an essential criterion for search engines to optimize SEO ranking.

Tip

 Compare how your website ranks using[ Google Page Speed](https://pagespeed.web.dev/?utm_source=psi&utm_medium=redirect)or[ Pingdom Website Speed Test](https://tools.pingdom.com/).

Odoo automatically compresses uploaded images and converts them to` Webp`. With this file format, photos are smaller, which increases the page loading speed and, therefore, gives a better ranking in SEO. All images used in Odoo official[ themes](../web_design/themes.html)are also compressed by default.

Note

 Third-party themes may not compress images efficiently.

**To modify an image** from a webpage, select the image, click Edit, then go to the Customize tab, and adapt the Format in the Image section.

Important

 Alt tags are used to provide context to what an image is displaying, informing search engine crawlers and allowing them to index an image correctly. Adding alt tags keywords in the Description field is essential from an SEO perspective. This description is added to the HTML code of your image, and it is shown when the image cannot be displayed.

#### Image for social share[](#image-for-social-share)

When you share a page on social media, the website logo is selected by default. Search the[ Unsplash image library](../../../general/integrations/unsplash.html)or upload any other image by clicking the**(upload)button.

Tip

 To set a default social share image, go to Website ‣ Configuration ‣ Settings. Under the Tracking & SEO section, enable Default Social Share Image.

Note

 The Social Preview card displays how the page’s information would appear when shared.

## Indexation[](#indexation)

Website indexation is the process by which search engines, such as Google, discover, analyze, and store information about a website’s content in their database. Search engine bots, known as crawlers or spiders, visit web pages and follow links to collect data, including text, images, and other media. The purpose of indexation is to make a website’s content searchable and discoverable to users. Without being indexed, a website or a specific page on that site will not appear in search engine results, regardless of how relevant or well-designed it is. Indexation is a fundamental step in SEO, serving as the foundation for a website’s visibility and organic traffic.

Note

** When you first create your website on Odoo, it will not appear directly in search engine results.**Search engines need time to crawl and index it, which can take anywhere from a few days to several weeks. For Google, you can use the[ Search Console](../configuration/google_search_console.html)and request indexing for specific URLs, though this does not guarantee faster results. If you have an existing website and are migrating, your previous website may still appear instead of the new one during that timeframe.

### SEO impact when migrating your existing website to Odoo[](#seo-impact-when-migrating-your-existing-website-to-odoo)

In most cases, migrating to Odoo will not negatively impact the website’s SEO. While no platform can guarantee that rankings will remain unchanged, follow these best practices to significantly reduce the risk.

- 

Keep the existing content.

- 

Implement[ redirects](pages.html#website-pages-url-redirection)from old URLs to their new counterparts.

- 

Monitor traffic and indexation to make sure that everything is going well, using[ Google Search Console](../configuration/google_search_console.html).

By doing this, search engines reindex the site and maintain its visibility in search results.

Note

 It is normal to experience a traffic decrease in the first days.

### Prevent a page from being indexed[](#prevent-a-page-from-being-indexed)

To effectively prevent a page from appearing in search engine results, use one of the following methods:

- 

**noindex tag:**Access the page’s[ properties](pages.html#website-pages-page-properties)and toggle the Indexed switch off.

Note

 This option is not yet available for[ dynamic pages](pages.html#website-pages-page-type).

- 

**404 or 403:**Configure the page to return a 404 (Not Found) or 403 (Forbidden) HTTP status code. These codes signal to search engines that the page does not exist or is inaccessible, leading to its eventual removal from the index.

  - 

**404:**[Configure a 404 redirection.](pages.html#website-pages-url-redirection)

  - 

**403:**Access the page’s[ properties](pages.html#website-pages-page-properties)and toggle the Visibility switch off or[ unpublish the page](pages.html#website-pages-un-publish-page).

- 

**Google Search Console:**Use Google Search Console to request the removal of specific URLs from Google’s index.

See also

- 

[ Google Search Console](../configuration/google_search_console.html)

- 

[Pages](pages.html)

### Prevent a website from being indexed[](#prevent-a-website-from-being-indexed)

To prevent a website from appearing in search engine results, go to Configuration ‣ Settings, then in the Website Info section, add a random value in the Domain field. Doing so automatically inserts the following tag into the page source:

```
<meta name="robots" content="noindex"/>

```

This tag instructs search engines not to index the site. After applying the change, it may take several days or weeks for search engines to update their results and remove the website.

Example

 This can be used to prevent websites from test databases from appearing in search results.

## Sitemap[](#sitemap)

The sitemap points out website pages and their relation to each other to search engine crawlers. Odoo generates a`/sitemap.xml` file, including all URLs. For performance reasons, this file is cached and updated every 12 hours.

Note

 If your website has a lot of pages, Odoo automatically creates a Sitemap Index file, respecting the[ sitemaps.org protocol](http://www.sitemaps.org/protocol.html), grouping sitemap URLs in 45000 chunks per file.

Every sitemap entry has three attributes that are computed automatically:

- 

`<loc>`: the URL of a page.

- 

`<lastmod>`: last modification date of the resource, computed automatically based on the related object. For a page related to a product, this could be the last modification date of the product or the page.

- 

`<priority>`: modules may implement their priority algorithm based on their content (for example, a forum might assign a priority based on the number of votes on a specific post). The priority of a static page is defined by its priority field, which is normalized (16 is the default).

Tip

 To prevent pages from appearing in a sitemap, go to Site ‣ Properties, and toggle off the Indexed feature.

## robots.txt[](#robots-txt)

A` robots.txt` file instructs search engine crawlers which parts of a website they are permitted to access. Its primary purpose is to:

- 

**Prevent overloading the website:**By guiding crawlers away from certain sections, robots.txt helps manage server load.

- 

**Control access to resources and detailed descriptions:**It can prevent crawlers from accessing media files (images, videos), CSS stylesheets, and JavaScript files, and from reading the content (text) of specific pages.

When indexing your website, search engines first look at the robots.txt file. Odoo automatically creates one robot.txt file available on` mydatabase.odoo.com/robots.txt`.

Note

 Reputable bots adhere to robots.txt; others may require blocking via[ Cloudflare](../configuration/domain_names.html#domain-name-naked-cloudflare)on your custom domain.

### Edit robots.txt[](#edit-robots-txt)

By editing a robots.txt file, you can control which site pages are accessible to search engine crawlers. To add custom instructions to the file, go to Website ‣ Configuration ‣ Settings, scroll down to the SEO section, and click Edit robots.txt.

Example

 If you do not want robots to crawl the`/about-us` page of your site, you can edit the robots.txt file to add` Disallow:/about-us`.

Important

 While` robots.txt` prevents content from being crawled,**it does not guarantee that a page will not be indexed**. A page can still appear in search results if it is linked to from other crawled pages (indexed by “reference”). Google generally does not recommend using robots.txt to block webpages that you wish to keep out of search results entirely.

## Advanced features[](#advanced-features)

### Structured data markup[](#structured-data-markup)

Structured data markup is used to generate rich snippets in search engine results. It is a way for websites to send structured data to search engine crawlers, helping them understand your content and create well-presented search results.

By default, Google supports many[ rich snippets](https://developers.google.com/search/blog/2009/05/introducing-rich-snippets)for content types, including Reviews, People, Products, Businesses, Events, and Organizations.

Microdata is a set of tags, introduced with HTML5, that help search engines better understand your content and display it in a relevant way. Odoo implements microdata as defined in the schema.org[ specification](https://schema.org/docs/gs.html)for events, eCommerce products, forum posts, and contact addresses. This allows your product pages to be displayed in Google using extra information like the price and rating of a product:

### Hreflang HTML tags[](#hreflang-html-tags)

Odoo automatically includes` hreflang` and` x-default` tags in the code of your website’s multilingual pages. These HTML attributes are crucial in informing search engines about a specific page’s language and geographical targeting.

See also

[ Translations](../configuration/translate.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/websites/website/structure/seo.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../configuration.html)|
- [previous](header_footer.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Websites](../../../websites.html)»
- [Website](../../website.html)»
- [Structure](../structure.html)»
- [Search Engine Optimization (SEO)]()