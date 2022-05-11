## Listing and descriptions of all of our components in the _includes folder. 

### News Widget

The News Widget is used on the main homepage. It is composed of two subcomponents: news.html and news-item.html. news.html contains the logic necessary for grabbing and sorting the pages meant to be displayed on the homepage along with the div wrapper for the actual news items. It includes the new-items.html component. The news-item.html component handles displaying content from each page marked as a news item. It also limits the number of items to 4 and alters the display styling if there is only a single item.

To display pages in the News Widget, two fields need to be set in the frontmatter of the markdown file.
1. news-item - Needs to be set to true. Example: `news-item:true`
2. publish-date - Needs to be set to the date the item was published in the following format: YYYY-MM-DD HH:MM:SS. Example: `2022-03-7 00:00:00`. The time can be left at 00:00:00 unless multiple items are published on the same day. 

***

### Related Content Component

The Related Content Component can be used on any page to list additional pages that are related to the current page in some way. Currently the way that relationship is decided is by whether the pages share the same "tags". 

All available tags are listed in a source-of-truth list in the /_data/tags.yml file. To list tags on a page, you must add the tags to the front matter of the page.

```
tags:
  - tag1
  - tag2
  - tag3
```
or

```
tags: ['tag1', 'tag2', 'tag3']

```
The component should automatically pick up pages with shared tags and list them in the component at the bottom of the page. 

***

### Download PDF Button

The Download PDF button is a small component that allows users to download pdfs from a page. Currently, the button is set to appear in the sidenav if enabled. To enable the download PDF button in the sidenav, include the following information in the page's front matter:

```
sidenav-pdf: 
  title: The title
  filename: title.pdf
```
Both the title property and filename property must be present. 

The PDF file must be stored in the /_pdfs folder.

To include the component anywhere in the page, place the following code in your .md file:
```
{% include download-pdf.html filename="filename.pdf" title="Title of the pdf"  %}
```
Note: the 'button' only displays as a button if the title is less than 15 characters. If it is greater than 15 characters, then it displays as a hyperlink.
