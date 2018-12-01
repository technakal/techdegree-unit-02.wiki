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

### Mobile