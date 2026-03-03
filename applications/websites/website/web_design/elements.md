> Source: https://www.odoo.com/documentation/19.0/applications/websites/website/web_design/elements.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/websites/website/web_design/elements.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/websites/website/web_design/elements.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/websites/website/web_design/elements.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/websites/website/web_design/elements.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/websites/website/web_design/elements.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/websites/website/web_design/elements.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/websites/website/web_design/elements.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/websites/website/web_design/elements.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/websites/website/web_design/elements.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/websites/website/web_design/elements.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/websites/website/web_design/elements.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/websites/website/web_design/elements.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/websites/website/web_design/elements.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/websites/website/web_design/elements.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/websites/website/web_design/elements.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/websites/website/web_design/elements.html)

- [Master](https://www.odoo.com/documentation/master/applications/websites/website/web_design/elements.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/websites/website/web_design/elements.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/websites/website/web_design/elements.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/websites/website/web_design/elements.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](visibility.html)|
- [previous](themes.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Websites](../../../websites.html)»
- [Website](../../website.html)»
- [Web design](../web_design.html)»
- [Elements]()

# Elements[](#elements)

Elements help structure and present content effectively. They range from text-based components like[ titles](#website-elements-titles),[lists](#website-elements-lists)and[ text highlights](#website-elements-text-highlights)to interactive ones such as[ buttons](#website-elements-buttons)and[ links](#website-elements-links). Visual elements like[ images](#website-elements-images),[icons](#website-elements-icons),[videos](#website-elements-videos), and[ animations](#website-elements-animations)can also be added to improve content presentation and organization.

To add or modify a website element:

- 

Navigate to the relevant website page and click on Edit.

- 

Click the section on the page where you want to add or modify an element.

- 

Make the necessary changes.

- 

Click on Save.

Note

 The default styles for headings, buttons, links, and paragraph text, for example, are defined in the[ Theme tab](themes.html)of the website editor.

## Titles[](#titles)

Titles define headings and organize website content into different levels for clarity and structure. To insert a title, type`/title`, choose the heading style (Heading 1,Heading 2, or Heading 3), and type the text.

Tip

 Alternatively, type the text, select it, and choose the appropriate style from the Inline Text section in the Customize tab of the website editor. Additional formatting options, such as fonts and colors, are also available in this section.

## Buttons[](#buttons)

Buttons are interactive elements that allow to link to another page or to a page anchor. To insert a button:

- 

Type`/button`.

- 

Enter the button’s label in the Link Label field.

- 

Add the URL or Email. Type`/`to search for a page and`#`to link to an anchor.

- 

Set the Style,Size, and Layout to define the button’s appearance.

- 

If needed, toggle the switch to open the linked page or anchor in a new tab.

- 

Click Apply to save changes.

Tip

 To modify an existing button, click the button and edit the options in the Inline text section of the website editor.

## Images[](#images)

To insert an image:

- 

Type`/image`.

- 

[Search the Unsplash database](../../../general/integrations/unsplash.html)or click Upload an image to choose a file from your local images.

- 

Click Add.

- 

To customize the image, click on the image and edit the options in the Image section of the website editor. For example:

  - 

Replace the image.

  - 

Define an[ alt tag](https://help.siteimprove.com/support/solutions/articles/80000448480-where-are-alt-tags-used-and-why-are-they-important)in the Description field.

  - 

Enter a title tag in the Tooltip field. This text will appear when visitors hover their mouse over the image.

  - 

Add a Shape; some shapes also allow for color customization.

  - 

Adjust the image’s Width, e.g., to improve performance. A smaller size may be suggested if it is sufficient for display.

  - 

Resize the image using the Transform tool.

  - 

Adjust the Padding to add space (in pixels) around the image.

  - 

Etc.

## Videos[](#videos)

To add a video, type`/video`, insert the URL, and turn on the desired options:

- 

Autoplay: to automatically play the video when the page is accessed. The video is automatically muted by default.

- 

Loop: to play the video on a loop.

- 

Hide player controls

- 

 Hide fullscreen button

- 

 Start at: to define the timestamp where the video should start, in` MM:SS` format.

## Icons[](#icons)

To insert an icon, type`/image`, go to the Icons tab, select an icon, and click Add. To modify an icon, click on it and use the Icon section of the website editor to customize options, such as Color,Size,[Animations](#website-elements-animations),Shape, etc.

## Links[](#links)

Links are used to connect different pages and resources, guiding visitors and improving navigation. To add a link, type`/link`, then, in the pop-up that opens, enter the link’s Label and add the URL or Email. Type`/`to search for a page and`#`to link to an[ anchor](building_blocks.html#website-building-blocks-anchor).

Tip

 By default, the Style field is set to Link. Select a different style to transform the link into a[ button](#website-elements-buttons).

## Lists[](#lists)

Lists help organize content clearly, making information easier to read and improving web pages’ structures. Type`/list` and choose from three different types of lists:Bulleted lists,Numbered lists, or Checklists.

## Text highlights[](#text-highlights)

Highlights can be added to titles and text using in the Inline Text section of the website editor. To add a highlight:

- 

Select the text or title you want to highlight.

- 

In the website editor, click on Highlight.

- 

Select the highlight style.

- 

Modify its Color.

- 

Choose its Thickness.

## Animations[](#animations)

Animations are used to add movement to[ building blocks](building_blocks.html)and website elements such as images and text. Three types of animation are available:On Scroll,On Appearance, and On Hover(for images only).

To add an animation to a website element:

- 

Click on the element.

- 

In the website editor, go to the relevant section for the element (e.g.,Button,Column,Inline Text, etc.).

- 

In the Animation field, select the desired animation type.

- 

Customize the animation settings as needed. Available options vary based on the selected animation type.

### Animations on scroll[](#animations-on-scroll)

For animations on scroll, it is possible to:

- 

Choose In to add the animation when the element enters the screen and Out to add it when it leaves the screen.

- 

Select an Effect.

- 

Choose the Direction of the effect.

- 

Adapt the Intensity of the effect.

- 

Define the Scroll Zone, where the first value represents the percentage of the screen shown when the effect starts, and the second value represents its percentage at the end.

### Animations on appearance[](#animations-on-appearance)

For animations on appearance, it is possible to:

- 

Choose among different effects.

- 

Choose the Direction of the effect.

- 

Pick a Trigger option to define when the animation occurs: either the First Time only or Every Time.

- 

Adapt the Intensity of the effect.

- 

If you want the animation to be triggered after a number of seconds, define this number in the Start After field.

- 

Choose a Duration for the animation.

### Animations on hover (for images only)[](#animations-on-hover-for-images-only)

Animations On hover can be added to[ images](#website-elements-images). You can choose the Effect of the animation, as well as the Color and the Stroke Width.

See also

[ Odoo HTML editor](../../../essentials/html_editor.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/websites/website/web_design/elements.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](visibility.html)|
- [previous](themes.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Websites](../../../websites.html)»
- [Website](../../website.html)»
- [Web design](../web_design.html)»
- [Elements]()