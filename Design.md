# Design

## Code Plan
### Functionality 
* When the Page loads the JavaScript:
  * Initialize the search bar and Search event handlers.
  * Get a list of all of the students from the HTML.
  * Set the total number of Page_Buttons and append to the DOM.
  * Initialize event handler on Page_Button container.
  * Set page 1 to Active.
  * Hide all students with an index of 10 or greater.
* When the user clicks a Page_Button:
  * Set clicked page to Active.
  * Unhide all students in Page range. min = (pageNumber - 1) * 10, max = min + 9.
  * Hide all students not within the Page range
* When the user enters a character in the Search_Input
  * Filter the student list based on entered value.
  * Update the total number of Page_Buttons based on the filter on the DOM.
  * Set page 1 to Active.
  * Hide all students not in the filter.
  * Show all students in the filter.
* When the Search returns no results:
  * Hide all students.
  * Hide all Page_Buttons.
  * Show the No_Records_Found message.

### Method Plan
```js
loadSearchBar()
  // appends search bar to the DOM and adds event listener.

getAllStudents()
  // gets a list of all students in the DOM

displayPageCount(students)
  // count = students.length / 10
  // creates a button for each digit in count
  // set page 1 to active
  // set all other pages to inactive
  // appends buttons to DOM

filterStudentsBySearch(regex)
  // filters the student results by regex
  // displayPageCount(result)
  // set page 1 to active
  // set all other pages to inactive
  // if result.length > 0
    // displayStudentResults(result)
  // else
    // displayNoResults()

filterStudentsByPage(page)
  // min = (page - 1) * 10
  // max = min + 10
  // filters the student results according to page number. for(let i = min; i > max; i++)
  // if result.length > 0
    // displayStudentResults(result)
  // else
    // displayNoResults()

displayStudentResults(students)
  // sets all elements in the students parameter to `display: block`
  // sets all others to `display: none`

setActivePage(page)
  // sets the page button to `active`
  // filterStudentsByPage(page)

displayNoResults()
  // displays the No_Records_Found message
```

## Fonts
Primary Font: Helvetica, sans-serif

## Colors
Main Color: #ffffff  
Background Color: #e1f1f6  
Accent Color: #4ba6c3  
Dark Color: #222222  
Medium Color: #555555  
Light Color: #888888  

## Mockups
### Desktop
![techdegree unit 02 desktop mockup](https://docs.google.com/drawings/d/e/2PACX-1vTTsDrpjcuUBea5Ix4GB-z3Yv7OYg3WlZPwCaZB8y1YR-r81Nx-dLhutzoly1AO8t1VL38qh0Dggz58/pub?w=684&h=541)
### Mobile
![techdegree unit 02 mobile mockup](https://docs.google.com/drawings/d/e/2PACX-1vS7tEmKGNcd5oZ8U6OHwJVVXlvLIevn4erJ0iGTeZ9s4YfjD-zg2JCwgw8v2RxWeujYuEjC2er5yHgP/pub?w=684&h=541)