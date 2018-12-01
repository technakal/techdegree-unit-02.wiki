# Design

## Code Plan
### Functions
```js
getStudentRecords() 
  // retrieves student records from the DOM.
  // calls displayPageButtons

displayPage(subset, pageNumber)
  // calls setActivePage
  // hides all records that aren't part of the subset
  // displays all records that are part of the subset

displayPageButtons(pages)
  // displays buttons corresponding to each page of students

setActivePage(nextActive, priorActive)
  // sets the current page button to active
  // removes active from the priorActive page button

toggleShow(record) 
  // if the record is hidden, display it.
  // if the record is not hidden, hide it.

appendSearch()
  // adds the search bar to the DOM
  // sets up event handler on search bar

filterResults(value)
  // checks the value against the first name, last name, and email of all student records
  // sets the results into pagination
  // displaysPageButtons() on the new pagination
  // displays search results belong to the page

```

## Fonts

## Colors

## Mockups
### Desktop

### Mobile