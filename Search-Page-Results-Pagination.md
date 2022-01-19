   <h1><span>Search Pagination Documentation:</span></h1>
    <p><span ></span></p>
    <p ><span >Scripts are organized into few different folders:</span></p>
    <ol start="1">
        <li><span >_assets/js</span></li>
        <li><span >_assets/js/templates</span></li>
        <li><span >_assets/js/utils</span></li>
    </ol>
    <p><span ></span></p>
    <p ><span >The top level folder, _assets/js, contains the pagination.js script. This is the
            script that is loaded into the search.html file.</span></p>
    <p><span ></span></p>
    <p ><span >It calls the other functions listed in the other directories.</span></p>
    <p><span ></span></p>
    <p ><span >_assets/js/templates contains functions that return HTML to be displayed on the
            search page.</span></p>
    <p><span ></span></p>
    <p ><span >_assets/js/utils contains utility functions that support the pagination function and
            could potentially be used for other features.</span></p>
    <h2><span>pagination.js</span></h2>
    <p ><span >First calls in the search parameters for search.gov. These parameters exist in the
            /_assets/js/utils/constants.js file. These parameters are added to a search endpoint.</span></p>
    <h3><span >Functions:</span></h3>
    <p ><span >reqLoaded</span><span>&nbsp;&ndash; Takes no arguments. Is fired when the response
            from the server is loaded. Checks if the response from the server is 200, and if it is then parses the
            response as JSON. The JSON is then fed as input to the </span><span >renderSearchPage
        </span><span>function. If the response is not 200, then the template </span><span >noResults
        </span><span>is fed to the </span><span >renderSearchResults </span><span >function.</span>
    </p>
    <p><span ></span></p>
    <p ><span >reqTimeout</span><span>&nbsp;&ndash; Takes no arguments. Is fired if there is no
            response from the server after 5 seconds (5000 ms). The template </span><span >noResults
        </span><span>is fed to the </span><span >renderSearchResults </span><span >function.</span>
    </p>
    <p><span ></span></p>
    <p ><span >Both of these functions are added to event listeners on the XMLHTTPRequest which
            performs the GET request on the server.</span></p>
    <p><span ></span></p>
    <h2  ><span>Templates:</span></h2>
    <h3 ><span >Functions:</span></h3>
    <p ><span >/_assets/js/templates/pagination</span></p>
    <p><span ></span></p>
    <p ><span >ellipsisTemplate.js</span><span >&nbsp;&ndash; Returns the HTML used to
            render the ellipses between the pagination first and last page.</span></p>
    <p><span ></span></p>
    <p ><span >nextButton.js </span><span >&ndash; Returns the HTML used to render the
            next button.</span></p>
    <p><span ></span></p>
    <p ><span >pageNumber.js </span><span >&ndash; Takes an array of responses as input.
            Calculates the current page by finding the index of the current offset value in the response array. Uses the
            length of the response array to determine the final page. Creates content string using those two values, and
            sets that content as the text content of a paragraph tag. Finally it appends that paragraph element to the
            end of the pagination nav item.</span></p>
    <p><span ></span></p>
    <p ><span >paginationButtonTemplate.js</span><span>&nbsp;</span><span >&ndash;
        </span><span >Inputs: offsetVal, index, and results array. Reads the current offset from the URL, and
            initializes a few variables. Depending on whether the current offset value matches that of the input offset
            value, the aria label for the anchor tag is changed. The function returns the button HTML with the content
            set dynamically based on the inputs.</span></p>
    <p><span ></span></p>
    <p ><span >paginationTemplate.js </span><span>&ndash; This function combines the templates &amp;
            pagination logic together to create the pagination feature. It takes in 2 arguments as input: the results
            array and the url parameters. It first determines what the current offset value is. It then renders the page
            number using </span><span >pageNumber.js. </span><span>If the length of the results array is less
            than or equal to seven items, it returns the HTML for the previous button, then generates a string of HTML
            for each pagination button from content in the results array using </span><span
            >paginationButtonTemplate.js</span><span>. Finally it renders the next button using </span><span
            >nextButton.js. </span></p>
    <p ><span>If the number of results is greater than 7, it renders the previous button, the first pagination
            button, the ellipsis depending on the offset value, then it generates the pagination button HTML and
            utilizes the functions in </span><span >paginationLogic.js </span><span >to determine
            which buttons to generate HTML for. After that, it determines whether it should generate the ellipsis HTML,
            and then it generates the HTML for the last pagination button, and then finally the next button.</span></p>
    <p><span ></span></p>
    <p ><span >previousButtonTemplate.js </span><span >&ndash; Returns a string containing
            the HTML necessary to render the HTML for the previous page button.</span></p>
    <p><span ></span></p>
    <p ><span >/_assets/js/templates/search/</span></p>
    <p><span ></span></p>
    <p ><span >noResultsTemplate.js </span><span >&ndash; Returns a string containing HTML
            to display text saying there are no results.</span></p>
    <p><span ></span></p>
    <p ><span >searchResultsTemplate.js </span><span>&ndash; Takes in a single argument
            of search results content. Returns HTML that dynamically places the url of the search result while also
            finding the search term and highlighting it.</span></p>
    <p><span></span></p>
    <p><span >sortedByTemplate.js </span><span>&ndash; Returns a string containing HTML
            to display text saying the results are sorted by relevance. Currently not used.</span></p>
    <p><span >textBestBetsTemplate.js </span><span>&ndash; Identical in function and design to the
        </span><span >searchResultsTemplate.js</span><span>&nbsp;but is called only if there are
            results from text best bets.</span></p>
    <p><span></span></p>
    <p><span >totalResultsTemplate.js &ndash; </span><span>Takes in the total number of
            search results and returns a string of HTML.</span></p>
    <p><span></span></p>
    <p><span>/_assets/js/utils/paginationLogic</span></p>
    <p><span></span></p>
    <p><span >Index.js </span><span>&ndash; the logic which determines what pagination buttons
            to display is handled by this file. This file contains 5 functions: </span><span >firstPage,
            secondPageEtc, intermediatePages, secondToLastPage </span><span>and </span><span >lastPage.
        </span><span>Each function takes in three arguments: the offset array value, the offset param value
            (from the URL) and the entire results array. Each of these functions returns true in only certain
            circumstances.</span></p>
    <p><span >firstPage - </span><span>&nbsp;If you are viewing the first page of
            results, display the first, second, third and fourth pagination buttons.</span></p>
    <p><span >secondPageEtc - </span><span>If you are viewing the second page of
            results, display the second, third, and fourth pagination buttons. </span></p>
    <p><span >intermediatePages - </span><span>If you are viewing any page after page 1 or 2, or
            before the second to last and last pages, display the pagination buttons for the previous page, current page
            and next page of results.</span></p>
    <p><span >secondToLastPage - </span><span>If you are viewing the second-to-last page of
            results, display the second-to-last, third-to-last and fourth-to-last pagination buttons.</span></p>
    <p><span></span></p>
    <p><span>/_assets/js/utils/</span></p>
    <p><span></span></p>
    <p><span >applyFocusStyling.js - </span><span>Applies focus styling to the active
            pagination buttons. It gets all of the pagination buttons from the DOM, then turns that Node list into an
            array. Then for each item in that array, it determines whether the page of results you are on corresponds to
            a pagination button. It then finds that button and adds a class of &ldquo;usa-current&rdquo; to it, and also
            sets the &ldquo;aria-current&rdquo; attribute to true.</span></p>
    <p><span ></span></p>
    <p><span >Constants.js - </span><span>SUPER IMPORTANT! This function returns an object that
            contains several variables that are vital to the functioning of the search page. It defines the number of
            results, the search endpoint, the affiliate, and the access key. These values are pulled into the main
            pagination.js script and used to create the search endpoint, i.e. the server to query for results.
        </span><span >&nbsp;</span></p>
    <p><span ></span></p>
    <p><span >createRange.js - </span><span>A simple utility function that takes in
            three arguments: a starting integer, an ending integer and a step size integer. It is used to create an
            array of integers that starts at one value, ends at another and increases based on a step size. We use it
            for creating the array of offset values that the pagination buttons reference. In our case, it starts at 0,
            ends at the total number of search results (or 1000) and increments by the number of results per page, in
            our case 20, as specified by the constants.js file.</span></p>
    <p><span ></span></p>
    <p><span >offsetUtils.js - </span><span>Contains two functions: </span><span
            >getOffsetParam </span><span>and </span><span >&nbsp;setOffsetParam</span><span>.
        </span><span >getOffsetParam </span><span>grabs the current offset value from the url. If there
            isn&rsquo;t one, it returns an empty string. </span><span >setOffsetParam </span><span
           >sets the offset value in the URL to value specified as an argument to the function. It then
            returns the new search params in the url as a string.</span></p>
    <p><span ></span></p>
    <p><span >renderSearchPage.js - </span><span>Takes a bunch of functions, and
            generates the actual search page, including results. The first thing it does is determine if there are any
            text best bets results. If there are, then it renders those results. If not, it moves on and then determines
            if there are any web results to display. If there are, it then sets the offset value in the url to 0 if it
            doesn&rsquo;t exist, and then it caps the displayable results to 1000 because search.gov only returns 1000
            responses.</span></p>
    <p><span>It then grabs the location in the DOM where the pagination list is going to be
            placed.</span></p>
    <p><span>It then takes the web results and runs them through the </span><span
            >renderSearchResults </span><span>function.</span></p>
    <p><span>Then it generates out offset value array using </span><span >createRange.js</span></p>
    <p><span>It then creates the pagination buttons using </span><span >paginationTemplate
        </span><span>and then puts the rendered HTML from that function into the DOM.</span></p>
    <p><span>It then applies the focus styling using </span><span >applyFocusStyling.js.</span></p>
    <p><span>It then sets up the functionality for the next and previous links by dynamically
            adding an href, aria-disabled and tab index attributes depending on whether the user is on the first or last
            page.</span></p>
    <p><span>Next it determines when to display the </span><span >noResults </span><span
           >template. </span></p>
    <p><span>Then it generates and attaches the HTML displaying the total results using the </span><span
            >totalResults </span><span>template.</span></p>
    <p><span>And finally it grabs all of the urls on the page in the search results and then calls
        </span><span >wrapUrls </span><span>on them to dynamically add word break points so that
            the urls display properly on any screen size. </span></p>
    <p><span ></span></p>
    <p><span >renderSearchResults.js - </span><span>This function takes in HTML content,
            and has an argument of &nbsp;append with a default value of true supplied. It gets the search results inner
            HTML and appends the search results content to the existing inner HTML or just sets the inner HTML to the
            supplied search content.</span></p>
    <p><span ></span></p>
    <p><span >wrapUrls.js - </span><span>Takes in a single argument of a string. The
            string is expected to be a url, so the string is then split into an array of two string at the // in the
            url. Then we take that array and format the strings within it by placing &lt;wbr&gt; (word break) elements
            at locations suggested by the Chicago Manual of Style. We then join those two strings together, with a
            &ldquo;//&lt;wbr&gt;&rdquo;.</span></p>
