The beta.ada.gov website uses several types of markdown based widgets, allowing content editors to use more advanced styling without the need for complex HTML markup.

- [Column based list](#column-based-list)
- [Icon based list](#icon-based-list)

***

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
- It is important to make sure that {:.column-list} is added immediately after the table. There cannot be any line breaks otherwise the CSS class will not be applied to the list properly.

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