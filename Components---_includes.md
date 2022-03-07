## Listing and descriptions of all of our components in the _includes folder. 

### News Widget

The News Widget is used on the main homepage. It is composed of two subcomponents: news.html and news-item.html. news.html contains the logic necessary for grabbing and sorting the pages meant to be displayed on the homepage along with the div wrapper for the actual news items. It includes the new-items.html component. The news-item.html component handles displaying content from each page marked as a news item. It also limits the number of items to 4 and alters the display styling if there is only a single item.

To display pages in the News Widget, two fields need to be set in the frontmatter of the markdown file.
1. news-item - Needs to be set to true. Example: `news-item:true`
2. publish-date - Needs to be set to the date the item was published in the following format: YYYY-MM-DD HH:MM:SS. Example: `2022-03-7 00:00:00`. The time can be left at 00:00:00 unless multiple items are published on the same day. 

***
