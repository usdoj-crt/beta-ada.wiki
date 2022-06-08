Jekyll has first class support for *tags* and *categories* in blog posts.

## Tags

Tags: What they are and how to use and manage them.

**Definition:**

* Tags are meta-information that help relate pages within the site to other pages in a flexible manner.
* Adding a tag to a page doesn’t do anything on its own, that information must be used in some way.
* Tags are currently used to populate the related content component and to filter articles on the Resources landing page. 
* Tags can be used in many other ways though. It’s up to the needs of the site to determine how exactly they should be used. 

**What does that mean in practice?**

There are three places that a tag can be added:
1. The ‘allowed_tags’ field in the ‘tags.yml’ file in the ‘/_data’ folder
1. In the front matter of a page
1. In the ‘constants.js’ file in ‘/_assets/js/utils’

**Tags.yml – To add a new tag to the Site**
1. Proper review of a tag should occur before it is added or used on the site.
* Check with Project Owner
* Check with Technical Content Manager
* Will the tag be used? Will it be used to filter content or relate pages to one another? If not, then you should not add it.
1. Tags are not used unless they are added to a page’s frontmatter, but they also don’t do anything unless the tag is in the ‘tags.yml’ file.
1. Please adhere to the following conventions. Tags must: 
> * Be lower case
> * Multiple words must be separated by spaces
> * Not contain colons, semicolons or any special characters. Numbers are ok. 
> * Must be a string, meaning either just standard text with spaces, or wrapped in double quotes if including numbers.
1. By adding a tag to the ‘tags.yml’ file this means that it is now an ‘allowed tag’. 
1. Tags.yml is the white list of tags for the site. Any tag that is not in this list will not be usable in a page’s frontmatter.

**Front Matter – To add an existing tag to a specific page**
1. A tag can be applied to a page in its front matter via the ‘tags’ list.
> * Each tag must be listed with a preceding hyphen. 
> * The tag in the page’s front matter must also be listed in the ‘allowed-tags’ list in the ‘tags.yml’ file in the ‘/_data’ directory. Capitalization and spelling matter! 	 
2. By listing the tag in the page’s front matter, we can now use it to determine its relation to other content. If another page shares the same tag in its front matter, we can now say that it’s ‘related’ to this page.
3. This means that the pages will be listed in their respective ‘related content’ components. 
4. Each page will also be listed when the corresponding filter is applied on the ‘Resources’ landing page.
5. Jekyll components are now able to work with the tags on the page.

**Constants.js – to use tags in Javascript code**
1. If you want to use the tag in some frontend JavaScript, the tag must also be listed in the ‘constants.js’ file in the ‘/_assets/js/utils’ folder in the ‘TAGS’ field. Really, anytime a tag is added to the ‘tags.yml’ file, the TAGS field in the ‘constants.js’ file should be updated. Spelling and capitalization matter! Spaces must be replaced by hyphens in the ‘constants.js’ file.
* Please adhere to the following conventions. Tags must:
> * Be lower case.
> * A string, meaning in single quotes.
> * Multiple words must be separated by hyphens.
> * Not contain colons, semicolons or any special characters. Numbers are ok.

2. If there is an existing tag that you do not want to use on the Resources page JavaScript, simply remove it from the list of tags in the ‘constants.js’ file.

**To remove a tag from a page:**
1.	Simply delete it from the tags list in the page’s front matter.
2.	If there is an existing tag that you do not want to use on the Resources page JavaScript, simply remove it from the list of tags in the ‘constants.js’ file.
What do we do if a tag is not to be used anymore?
1.	Delete it from ‘tags.yml’ and ‘constants.js’ and it will magically not work anymore! 
a.	By this I mean you can leave a tag in a page’s frontmatter, but it the tag does not have a corresponding element in the ‘tags.yml’ or ‘constants.js’ file then it will not do anything on the frontend of the site. 
b.	It makes sense to delete it from the front matter of pages it’s on, but it’s not critical.

**Current list of tags:**
-	Artificial intelligence
-	child care
-	curb ramps
-	education
-	effective communications
-	eligibility criteria
-	employment
-	healthcare
-	hiring 
-	intro
-	mobility devices
-	parking
-	service animals
-	title ii
-	title iii
-	web guidance



```liquid
{% for tag in site.tags %}
  <h3>{{ tag[0] }}</h3>
  <ul>
    {% for post in tag[1] %}
      <li><a href="{{ post.url }}">{{ post.title }}</a></li>
    {% endfor %}
  </ul>
{% endfor %}
```

## Categories

Categories of a post work similar to the tags above:
  * They can be defined via the front matter using keys `category` or
    `categories` (that follow the same logic as for tags)
  * All categories registered in the site are exposed to Liquid templates via
    `site.categories` which can be iterated over (similar to the loop for tags
    above.)

*The similarity between categories and tags however, ends there.*

Unlike tags, categories for posts can also be defined by a post's file path.
Any directory above `_post` will be read-in as a category. For example,
if a post is at path `movies/horror/_posts/2019-05-21-bride-of-chucky.markdown`,
then `movies` and `horror` are automatically registered as categories for that
post.

When the post also has front matter defining categories, they just get added to
the existing list if not present already.

The hallmark difference between categories and tags is that categories of a post
may be incorporated into [the generated URL](/docs/permalinks/#global) for the
post, while tags cannot be.

Therefore, depending on whether front matter has `category: classic hollywood`,
or `categories: classic hollywood`, the example post above would have the URL as
either
`movies/horror/classic%20hollywood/2019/05/21/bride-of-chucky.html` or
`movies/horror/classic/hollywood/2019/05/21/bride-of-chucky.html` respectively.

For additional details about tagging, categories, and posts, visit: https://jekyllrb.com/docs/posts/