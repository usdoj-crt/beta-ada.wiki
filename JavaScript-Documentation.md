# JS Build Pipeline

As of March 2022 we have implemented Webpack and Babel for our JS build pipeline for JavaScript related to the Search Pagination. The motivation for this decision is highlight in this [Architectural Decision Record](https://github.com/usdoj-crt/beta-ada/blob/main/docs/webpack-babel-decision-record.md) and won't be repeated here. Instead, I'm going to describe and explain the Webpack and Babel configuration.

1. webpack.config.js - Describes the webpack configuration that builds our JS code package. You specify the input files, the output file name and location and which 'loader' to use (Babel in this case).
2. babel.config.json - Tells the Babel compiler what polyfills other packages to use. This can be helpful if you want to write super experimental JS, but we don't so we're using pretty bog-standard settings.
3. .browserslistrc - Tells Babel what browsers to aim for when transpiling. Refers to the caniuse browser feature availability database.
4. package.json - There are some new scripts that allow us to run our new JS build process. 

In plain language:

Webpack takes our JavaScript and bundles it. It takes a bunch of files and smooshes them into one file, and uses Babel to convert the JS syntax we use from modern ES6+ syntax to older versions that are compatible with browsers we define in the .browserslistrc file.

## webpack.config.js
Fields:
* mode - Either production or development. Setting this value to production enables some additional optimizations that don't happen in development. The value is set to development unless an environment variable is passed in when the script is called. This indeed happens in the package.json [Read more here:](https://webpack.js.org/configuration/mode)
* entry - This is the input, the files we want to bundle and transpile. Right now, we are only using one file. As such, this input value is just the single item, if we wanted to specify multiple inputs, you would do so using an array of items, like so: `['./_assets/js/pagination.js', './assets/js/main.js']`
* output - This is what we're building. As such, you need to specify where you want the file to go, and what you want it to be called. The `path` key defines where we put the file, and the `filename` key specifies what we want to call the output file.
* module - This is where we define our "loaders", which allow webpack to understand file types other than JSON or JavaScript files. I hear you, if all our files are JS files, and Webpack already understands them, then why do we need this? Great question! If you look closely you'll notice that there are `test`, `use` and `exclude` fields in a `rules` object. To use Babel to transpile our JavaScript, we need to tell Webpack to do this. So, we `test` a file to see if it's a JS file (ends in .js) and if it does we `use` Babel to transpile it. We `exclude` any files ending in .js that are found in the `node_modules` directory, because they are 3rd party scripts.

## babel.config.json
[What is Babel?](https://babeljs.io/docs/en/) It's a compiler that we are using to make our JS code backwards compatible. We have it configured to use the `preset-env` which means that Babel will respect the browser version constraints that are defined in the `.browserslistrc` file. You can read more about this [here](https://babeljs.io/docs/en/babel-preset-env#docsNav). I've also specified the version of `core-js` in the configuration file because Babel makes assumptions about what version to use otherwise. `core-js` handles all of the polyfills for newer JS capabilities.

## .browserslistrc
This file defines just how backwards compatible Babel will be. The fields are taken from the (CRT Portal's .browserslistrc file)[https://github.com/usdoj-crt/crt-portal/blob/develop/.browserslistrc] with the exception of IE11. IE11 is now considered a security risk, so no need supporting that.

## package.json
A new script has been added called `build:js`. `build:js` does a few things:
* It sets an environmental variable to production so Webpack uses more optimizations during build. 
* It also calls Webpack and watches the progress of the build. 

Another script has been added called `start:js`. `start:js` is very similar to `build:js` except that it does not set the build mode to production. It does build the JS using Webpack and Babel, and prints the build progress to the command line. It also creates a small dev server that allows webpack to monitor for any changes to the JS files associated with the entry module. If there are changes a rebuild will be triggered.   

***

As new features are being built, we intend to document their composition and functionality here. 

# Search Pagination

<p>Scripts are organized into few different folders:</p>
<ol start="1">
  <li>_assets/js</li>
  <li>_assets/js/templates</li>
  <li>_assets/js/utils</li>
</ol>
<p>
  The top level folder, _assets/js, contains the pagination.js script. This is
  the script that is loaded into the search.html file.
</p>
<p>It calls the other functions listed in the other directories.</p>
<p>
  _assets/js/templates contains functions that return HTML to be displayed on
  the search page.
</p>
<p>
  _assets/js/utils contains utility functions that support the pagination
  function and could potentially be used for other features.
</p>
<h2>pagination.js</h2>
<p>
  First calls in the search parameters for search.gov. These parameters exist in
  the /_assets/js/utils/constants.js file. These parameters are added to a
  search endpoint.
</p>
<h3>Functions:</h3>
<p>
  <strong>reqLoaded</strong>&nbsp;&ndash; Takes no arguments. Is fired when the
  response from the server is loaded. Checks if the response from the server is
  200, and if it is then parses the response as JSON. The JSON is then fed as
  input to the renderSearchPage function. If the response is not 200, then the
  template noResults is fed to the renderSearchResults function.
</p>
<p>
  <strong>reqTimeout</strong>&nbsp;&ndash; Takes no arguments. Is fired if there
  is no response from the server after 5 seconds (5000 ms). The template
  noResults is fed to the renderSearchResults function.
</p>
<p>
  Both of these functions are added to event listeners on the XMLHTTPRequest
  which performs the GET request on the server.
</p>
<h2>Templates:</h2>
<h3>Functions:</h3>
<p>/_assets/js/templates/pagination</p>
<p>
  <strong>ellipsisTemplate.js</strong>&nbsp;&ndash; Returns the HTML used to
  render the ellipses between the pagination first and last page.
</p>
<p>
  <strong>nextButton.js</strong> &ndash; Returns the HTML used to render the
  next button.
</p>
<p>
  <strong>pageNumber.js</strong> &ndash; Takes an array of responses as input.
  Calculates the current page by finding the index of the current offset value
  in the response array. Uses the length of the response array to determine the
  final page. Creates content string using those two values, and sets that
  content as the text content of a paragraph tag. Finally it appends that
  paragraph element to the end of the pagination nav item.
</p>
<p>
  <strong>paginationButtonTemplate.js</strong> &ndash; Inputs: offsetVal, index,
  and results array. Reads the current offset from the URL, and initializes a
  few variables. Depending on whether the current offset value matches that of
  the input offset value, the aria label for the anchor tag is changed. The
  function returns the button HTML with the content set dynamically based on the
  inputs.
</p>
<p>
  <strong>paginationTemplate.js</strong> &ndash; This function combines the
  templates &amp; pagination logic together to create the pagination feature. It
  takes in 2 arguments as input: the results array and the url parameters. It
  first determines what the current offset value is. It then renders the page
  number using pageNumber.js. If the length of the results array is less than or
  equal to seven items, it returns the HTML for the previous button, then
  generates a string of HTML for each pagination button from content in the
  results array using paginationButtonTemplate.js. Finally it renders the next
  button using nextButton.js.
</p>
<p>
  If the number of results is greater than 7, it renders the previous button,
  the first pagination button, the ellipsis depending on the offset value, then
  it generates the pagination button HTML and utilizes the functions in
  paginationLogic.js to determine which buttons to generate HTML for. After
  that, it determines whether it should generate the ellipsis HTML, and then it
  generates the HTML for the last pagination button, and then finally the next
  button.
</p>
<p>
  <strong>previousButtonTemplate.js</strong> &ndash; Returns a string containing
  the HTML necessary to render the HTML for the previous page button.
</p>
<p>/_assets/js/templates/search/</p>
<p>
  <strong>noResultsTemplate.js</strong> &ndash; Returns a string containing HTML
  to display text saying there are no results.
</p>
<p>
  <strong>searchResultsTemplate.js</strong> &ndash; Takes in a single argument
  of search results content. Returns HTML that dynamically places the url of the
  search result while also finding the search term and highlighting it.
</p>
<p>
  <strong>sortedByTemplate.js</strong> &ndash; Returns a string containing HTML
  to display text saying the results are sorted by relevance. Currently not
  used.
</p>
<p>
  <strong>textBestBetsTemplate.js</strong> &ndash; Identical in function and
  design to the searchResultsTemplate.js&nbsp;but is called only if there are
  results from text best bets.
</p>
<p>
  <strong>totalResultsTemplate.js</strong> &ndash; Takes in the total number of
  search results and returns a string of HTML.
</p>
<p>/_assets/js/utils/paginationLogic</p>
<p>
  <strong>index.js</strong> &ndash; the logic which determines what pagination
  buttons to display is handled by this file. This file contains 5 functions:
  firstPage, secondPageEtc, intermediatePages, secondToLastPage and lastPage.
  Each function takes in three arguments: the offset array value, the offset
  param value (from the URL) and the entire results array. Each of these
  functions returns true in only certain circumstances.
</p>
<p>
  <strong>firstPage</strong> - If you are viewing the first page of results,
  display the first, second, third and fourth pagination buttons.
</p>
<p>
  <strong>secondPageEtc</strong> - If you are viewing the second page of
  results, display the second, third, and fourth pagination buttons.
</p>
<p>
  <strong>intermediatePages</strong> - If you are viewing any page after page 1
  or 2, or before the second to last and last pages, display the pagination
  buttons for the previous page, current page and next page of results.
</p>
<p>
  <strong>secondToLastPage</strong> - If you are viewing the second-to-last page
  of results, display the second-to-last, third-to-last and fourth-to-last
  pagination buttons.
</p>
<p>/_assets/js/utils/</p>
<p>
  <strong>applyFocusStyling.js</strong> - Applies focus styling to the active
  pagination buttons. It gets all of the pagination buttons from the DOM, then
  turns that Node list into an array. Then for each item in that array, it
  determines whether the page of results you are on corresponds to a pagination
  button. It then finds that button and adds a class of
  &ldquo;usa-current&rdquo; to it, and also sets the &ldquo;aria-current&rdquo;
  attribute to true.
</p>
<p>
  <strong>constants.js</strong> - SUPER IMPORTANT! This function returns an
  object that contains several variables that are vital to the functioning of
  the search page. It defines the number of results, the search endpoint, the
  affiliate, and the access key. These values are pulled into the main
  pagination.js script and used to create the search endpoint, i.e. the server
  to query for results. &nbsp;
</p>
<p>
  <strong>createRange.js</strong> - A simple utility function that takes in
  three arguments: a starting integer, an ending integer and a step size
  integer. It is used to create an array of integers that starts at one value,
  ends at another and increases based on a step size. We use it for creating the
  array of offset values that the pagination buttons reference. In our case, it
  starts at 0, ends at the total number of search results (or 1000) and
  increments by the number of results per page, in our case 20, as specified by
  the constants.js file.
</p>
<p>
  <strong>offsetUtils.js</strong> - Contains two functions: getOffsetParam and
  &nbsp;setOffsetParam. getOffsetParam grabs the current offset value from the
  url. If there isn&rsquo;t one, it returns an empty string. setOffsetParam sets
  the offset value in the URL to value specified as an argument to the function.
  It then returns the new search params in the url as a string.
</p>
<p>
  <strong>renderSearchPage.js</strong> - Takes a bunch of functions, and
  generates the actual search page, including results. The first thing it does
  is determine if there are any text best bets results. If there are, then it
  renders those results. If not, it moves on and then determines if there are
  any web results to display. If there are, it then sets the offset value in the
  url to 0 if it doesn&rsquo;t exist, and then it caps the displayable results
  to 1000 because search.gov only returns 1000 responses.
</p>
<p>
  It then grabs the location in the DOM where the pagination list is going to be
  placed.
</p>
<p>
  It then takes the web results and runs them through the renderSearchResults
  function.
</p>
<p>Then it generates out offset value array using createRange.js</p>
<p>
  It then creates the pagination buttons using paginationTemplate and then puts
  the rendered HTML from that function into the DOM.
</p>
<p>It then applies the focus styling using applyFocusStyling.js.</p>
<p>
  It then sets up the functionality for the next and previous links by
  dynamically adding an href, aria-disabled and tab index attributes depending
  on whether the user is on the first or last page.
</p>
<p>Next it determines when to display the noResults template.</p>
<p>
  Then it generates and attaches the HTML displaying the total results using the
  totalResults template.
</p>
<p>
  And finally it grabs all of the urls on the page in the search results and
  then calls wrapUrls on them to dynamically add word break points so that the
  urls display properly on any screen size.
</p>
<p>
  <strong>renderSearchResults.js</strong> - This function takes in HTML content,
  and has an argument of &nbsp;append with a default value of true supplied. It
  gets the search results inner HTML and appends the search results content to
  the existing inner HTML or just sets the inner HTML to the supplied search
  content.
</p>
<p>
  <strong>wrapUrls.js</strong> - Takes in a single argument of a string. The
  string is expected to be a url, so the string is then split into an array of
  two string at the // in the url. Then we take that array and format the
  strings within it by placing &lt;wbr&gt; (word break) elements at locations
  suggested by the Chicago Manual of Style. We then join those two strings
  together, with a &ldquo;//&lt;wbr&gt;&rdquo;.
</p>

***