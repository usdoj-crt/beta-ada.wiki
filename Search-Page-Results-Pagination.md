</p>
<p>
  <strong>intermediatePages</strong> - If you are viewing any page after page 1 or 2, or before the second to
    last and last pages, display the pagination buttons for the previous
    page, current page and next page of results.
</p>
<p>
  <strong>secondToLastPage</strong> - If you are viewing the second-to-last page of results, display the
    second-to-last, third-to-last and fourth-to-last pagination
    buttons.
</p>
<p>/_assets/js/utils/</p>
<p>
  <strong>applyFocusStyling.js</strong> - Applies focus styling to the active pagination buttons. It gets all of
    the pagination buttons from the DOM, then turns that Node list into an
    array. Then for each item in that array, it determines whether the page
    of results you are on corresponds to a pagination button. It then finds
    that button and adds a class of &ldquo;usa-current&rdquo; to it, and
    also sets the &ldquo;aria-current&rdquo; attribute to true.
</p>
<p>
  <strong>constants.js</strong> - SUPER IMPORTANT! This function returns an object that contains several
    variables that are vital to the functioning of the search page. It
    defines the number of results, the search endpoint, the affiliate, and
    the access key. These values are pulled into the main pagination.js
    script and used to create the search endpoint, i.e. the server to query
    for results. &nbsp;
</p>
<p>
  <strong>createRange.js</strong> - A simple utility function that takes in three arguments: a starting
    integer, an ending integer and a step size integer. It is used to create
    an array of integers that starts at one value, ends at another and
    increases based on a step size. We use it for creating the array of
    offset values that the pagination buttons reference. In our case, it
    starts at 0, ends at the total number of search results (or 1000) and
    increments by the number of results per page, in our case 20, as
    specified by the constants.js file.
</p>
<p>
  <strong>offsetUtils.js</strong> - Contains two functions: getOffsetParam and &nbsp;setOffsetParam. getOffsetParam grabs the current offset value from the url. If there isn&rsquo;t one,
    it returns an empty string. setOffsetParam sets the offset value in the URL to value specified as an argument to
    the function. It then returns the new search params in the url as a
    string.
</p>
<p>
  <strong>renderSearchPage.js</strong> - Takes a bunch of functions, and generates the actual search page,
    including results. The first thing it does is determine if there are any
    text best bets results. If there are, then it renders those results. If
    not, it moves on and then determines if there are any web results to
    display. If there are, it then sets the offset value in the url to 0 if
    it doesn&rsquo;t exist, and then it caps the displayable results to 1000
    because search.gov only returns 1000 responses.
</p>
<p>
  It then grabs the location in the DOM where the pagination list is
    going to be placed.
</p>
<p>
  It then takes the web results and runs them through the renderSearchResults function.
</p>
<p>
  Then it generates out offset value array using createRange.js
</p>
<p>
  It then creates the pagination buttons using paginationTemplate and then puts the rendered HTML from that function into the DOM.
</p>
<p>
  It then applies the focus styling using applyFocusStyling.js.
</p>
<p>
  It then sets up the functionality for the next and previous links by
    dynamically adding an href, aria-disabled and tab index attributes
    depending on whether the user is on the first or last page.
</p>
<p>
  Next it determines when to display the noResults template. 
</p>
<p>
  Then it generates and attaches the HTML displaying the total results
    using the totalResults template.
</p>
<p>
  And finally it grabs all of the urls on the page in the search results
    and then calls wrapUrls on them to dynamically add word break points so that the urls display
    properly on any screen size.
  
</p>
<p>
  <strong>renderSearchResults.js</strong> - This function takes in HTML content, and has an argument of
    &nbsp;append with a default value of true supplied. It gets the search
    results inner HTML and appends the search results content to the
    existing inner HTML or just sets the inner HTML to the supplied search
    content.
</p>
<p>
  <strong>wrapUrls.js</strong> - Takes in a single argument of a string. The string is expected to be a
    url, so the string is then split into an array of two string at the //
    in the url. Then we take that array and format the strings within it by
    placing &lt;wbr&gt; (word break) elements at locations suggested by the
    Chicago Manual of Style. We then join those two strings together, with a
    &ldquo;//&lt;wbr&gt;&rdquo;.
</p>