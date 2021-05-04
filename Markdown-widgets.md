The beta.ada.gov website uses several types of markdown based widgets, allowing content editors to use more advanced styling without the need for complex HTML markup.

- [Accordion](#accordion)
- [Column based list](#column-based-list)
- [Icon based list](#icon-based-list)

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

## Icon based list
This widget adds custom icons in place of traditional HTML bullets.
```
{% capture list %}
- Dogs
- Any breed and any size of dog
- Trained to perform a task directly related to a person’s disability
{% endcapture %}
{% include icon-list.html list=list type="green-check" %}
```
- At present, the following icon choices are available: `green-check`, `red-x`, and `error`.
- The icon chosen in the `type` attribute will be used as the default list icon, however any individual list item can be overridden with a different icon type by using the following syntax:
``` 
{% capture list %}
- Dogs
- Any breed and any size of dog | red-x
- Trained to perform a task directly related to a person’s disability
{% endcapture %}
{% include icon-list.html list=list type="green-check" %}
```
In the above example, all of the icons will use `green-check` by default, however `Any breed and any size of dog` will use `red-x`.