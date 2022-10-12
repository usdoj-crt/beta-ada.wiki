The beta.ada.gov website uses several types of markdown based widgets, allowing content editors to use more advanced styling without the need for complex HTML markup.

- [Accordion](#accordion)
- [Column based list](#column-based-list)
- [Details expandable box](#details-expandable-box)
- [External link disclaimer popup](#external-link-disclaimer-popup)
- [Icon based list](#icon-based-list)
- [Accordion/Details Toggle button](#openclose-all-accordion-elements-toggle-button)
- [Figure & Figcaption](#figure-and-figcaption)
- [Footnotes](#footnotes)

***

## Accordion
The accordion custom tag makes use of the [accordion component](https://designsystem.digital.gov/components/accordion/) provided by USWDS.
```
{% accordion a-unique-id %}
{% collapsible %}
## Title of a Collapsible
First collapsible content.
{% endcollapsible %}

{% collapsible %}
## A Second Collapsible
Collapsible content
{% endcollapsible %}

{% collapsible %}
##  Another One?
Third collapsible content.
1. Which
2. is
3. markdown
{% endcollapsible %}
{% endaccordion %}
```
- Replace `a-unique-id` with a unique ID. If there are multiple accordions on the same page, make sure each ID is different.
- You must include a markdown header (any level) within each collapsible content area. The header is used as the title of the accordion panel.
- Do not include any indentation on either the Jekyll tags or the markdown content within the tags (unless for example you are indenting a nested list).
- You can also make the accordions multiselectable by passing in the option of 'multiselect' in the opening part of the tag:
```{% accordion multiselect %}```. 

## Column based list
This widget splits a typical HTML list into two columns.
```
- Cancer
- Diabetes
- Post-traumatic stress disorder
- HIV
- Autism
- Cerebral palsy
{:.column-list}
```
- It is important to make sure that `{:.column-list}` is added immediately after the table. There cannot be any line breaks otherwise the CSS class will not be applied to the list properly.

## Details expandable box
The details custom tag creates an expandable box to provide additional detail about a specific term or topic.
```
{% details What does <i>substantially limits</i> mean? %}
The term “substantially limits” is interpreted broadly and is not meant to be a demanding standard. But not every condition will meet this standard. An example of a condition that is not substantially limiting is a mild allergy to pollen.
{% enddetails %}
```
- Replace the title shown in the opening `{% details %}` tag with the title to be shown as the link
- Do not include any indentation on either the Jekyll tags or the markdown content within the tags (unless for example you are indenting a nested list).

## Icon based list
This widget adds custom icons in place of traditional HTML bullets.
```
{% list %}
{% list_item check_circle %}
Dogs
{% endlist_item %}
{% list_item check_circle %}
Any breed and any size of dog
{% endlist_item %}
{% list_item cancel %}
Trained to perform a task directly related to a person’s disability
{% endlist_item %}
{% endlist %}
```
- At present, the following icon choices are available: `check_circle`, `cancel`, and `error`.

## External link disclaimer popup
When redirecting to an external, non-government website, DOJ requires a disclaimer to be shown. To activate the disclaimer for a link, add the  `external-link--popup` class.

```
<a
  class="external-link--popup"
  href="https://affecttheverb.com/disabledandhere/"
  >Disabled And Here photo collection</a
>
```
***


## Open/close all accordion elements toggle button

The expand accordions toggle button opens and closes all of the available accordions (both USWDS accordion elements and native HTML details elements) on a page. A few things need to be in place for it to work.
- The `expand-accordions-wrapper.html` must be placed on the page. The expectation is that it will contain a title. So it must be called as follows on the page: 
```
{% include expand-accordions-wrapper.html expand-heading="This is your heading title" %}
```
- This will place your heading on the page with the expand all toggle button on the right hand side of the title. All styling is in place. 
- Any accordions or details markdown widgets must have an 'expandable' tag added to them to work:

```
{% accordion expandable %}
{% details Title 2 expandable %}
```

The details elements must have a title as the second argument and the expandable tag as the final argument. 

- Note that the `expandable` argument must be added to the accordion markdown widget, not the collapsible markdown widget. 
- Note that if you have multiple details elements on the page and if you want all to be expandable, you need to add `expandable` to every widget. 

***

## Figure and Figcaption

The Figure and Figcaption markdown widgets work in tandem to generate [HTML Figures](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/figure). Note that neither of these widgets are dependent on the other, and both can be used separately. 

There is one required input to the Figure widget, and that is a title. The title text must be present, and it is also how the Figure generates an ID for itself. 

Typical syntax:

```
{% figure The Title of Your Figure %}
You can put an image in here, or anything really!

{% figcaption %}
Some text describing the figure!
{% endfigcaption %}

{% endfigure %}
```

***

## Footnotes

To add footnotes to your markdown page, use the footnotes markdown widget. To do so list the text you want as the inline number as such:
```{% fn text-you-want-as-superscript %}```
This will then link to a separate part of the page that includes the text that explains the footnote. You create that content in the following manner:
```
{% footnotes %}
{% fnbody text-you-wrote-as-superscript %}
Explanantion content.
{% endfnbody %}
{% endfootnotes %} 
```

Note the number provided to the ```{% fn %}``` must be the same as the number provided to the ```{% fnbody %}```.

**A real world example.**

In text footnote:

```
The ADA applies to all parts of employment, including how an employer selects, tests, or promotes employees. An employer who chooses to use a hiring technology must ensure that its use does not cause unlawful discrimination on the basis of disability. {% fn 1 %}
```

Explanatory text at the bottom of the page:
```
{% footnotes %}
{% fnbody 1 %}
<i>See</i> 42 U.S.C. &sect; 12112; 29 C.F.R. &sect; 1630.4.
{% endfnbody %}
{% fnbody 2 %}
<i>See</i> 42 U.S.C. &sect; 12112; 29 C.F.R. &sect;&sect; 1630.4, 1630.6.
{% endfnbody %}
{% fnbody 3 %}
<i>See</i> 42 U.S.C. &sect; 12112(a), (b)(2), (b)(5), (b)(6); 29 C.F.R. &sect;&sect; 1630.4, 1630.6, 1630.9, 1630.10.
{% endfnbody %}
{% fnbody 4 %}
<i>See</i> 42 U.S.C. &sect; 12112(b)(5), (b)(7); 29 C.F.R. &sect;&sect; 1630.9, 1630.11.
{% endfnbody %}
{% fnbody 5 %}
<i>See</i> 42 U.S.C. &sect; 12112(d); 29 C.F.R. &sect; 1630.14.
{% endfnbody %}
{% fnbody 6 %}
<i>See</i> 42 U.S.C. &sect; 12112(b)(5); 29 C.F.R. &sect; 1630.9.
{% endfnbody %}
{% fnbody 7 %}
Existing technical standards provide helpful guidance concerning how to ensure the accessibility of website features. These include the Web Content Accessibility Guidelines (WCAG) and the Section 508 Standards, which the federal government uses for its own websites.  [More information is in this guidance document.](https://beta.ada.gov/web-guidance/) The employer and the individual with a disability should engage in an informal process to clarify the applicant’s needs and to identify a reasonable accommodation.
{% endfnbody %}
{% endfootnotes %}
```

