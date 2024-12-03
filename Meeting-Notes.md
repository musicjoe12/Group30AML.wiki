# Sprint 1 

## Day 1: 14/11/2024

### Front-End

* Start HomePage 
* NavBar 
* Catalog page
* Colour Pallete 

### Back-End 

* Set up Database 
* set up server connections 

## Day 2: 15/11/2024

### Front-End 

* Complete hompage
* Continue working on catalog page 
* start manage media page

### Back-End 

* Add data to database 
* create routes to catalog page

## Day 3: 16/11/2024

### Front-End 

* focused media page (so when you click on a book it shows you details and a description)
* Adding a removal feature on manage media page (thinking to have a manage button on the manage media page and when u click that it comes up with remove buttons or an X on all the books like how it does on an iPhone when u wanna uninstall an app)
* Add media button as well where it opens up a form that you fill out with name description author and picture to add new media
* working on homepage
* start working on manage inventory 

### Back-End 
 
* models for db 
* displaying raw json data

## Day 4: 17/11/2024

### Front-End

* Starting media search use case implimentation 
* Continue working on manage inventory use case  

### Back-End

* CRUD 
* Connect manage inventory page to backend

## Day 5: 18/11/2024

### Front-End

* Continue with manage inventory
* Continue with Manage Media Page 

### Back-End 

* 
## Day 6: 19/11/2024

### Front-End

* Start work on new Search/Filter component
* Continue with Manage Media Page 
* Added menu drawer to enable and disable manage inventory page

### Back-End 

* Connectted search to work with backend

## Day 7: 20/11/2024

### Front-End

* Continue work on new Search/Filter component (css styling)
* Continue with Manage Media Page

### Back-End 

* Working on changing the DB branch
* restructuring DB

## Day 8: 21/11/2024

### Front-End

* Continue with Manage Media Page (implementing the reserve and borrowing functionaliy)

### Back-End 

* Finsih Changing the DB branch  

### None-Code

*Update ADRS to match the feedback we recieved (referencing and comparions)


# Sprint 2

## Day 1: 25/11/2024

### Front-End

* Worked on separating branch selector into a different component
* Refactoring navbar
* Added interactivity for media that’s been reserved or added to the wish list on the manage media page, implemented modals

### Back-End

* Transfering books between the two DBs

## Day 2: 26/11/2024

### Front-End 

* UI changes 
* polishing UI
* ADRs 
* changing users UI
* Removed Drawer Components
* Flip card animation to display media info on the back of the card
* UI Fixes and alignment fix on the back of the card
* Replaced open filters btn with filter icon
* Added drop down menu for different media types
* Added delete confirmation modal
* Implemented global search context to allow the navbar search to take you to browse media with the query

### Back-End

* Users Backend - routes, controller and model
* Changing users 
* Exporting userId between pages
* borrowing books

## Day 3: 27/11/2024

### Front-End
 
* Searchbar fix reimplented
* Added login cookies to display the user and their media across all pages
* New cookies context code

### Back-End

* reserving media 
* returning media 

## Day 4: 28/11/2024

### Front-End
 
* Making cookies more smooth and reduce load delay
* Css styling to make website functional on different display sizes
* Added loader onto branch

### Back-End

* reserving media 
* returning media 

## Day 5: 29/11/2024

### Front-End

* Display cards same as browse media page with flip animation and have remove and extend buttons on the back of cards
* Add drop down menu (MediaTypeSelector) with Borrowed and Reserved Options

### Back-End

* Start renewing media use case
* add due date to DB

## Day 6: 30/11/2024

### Front-End

* Attempted implement email system

### Back-End

* Attempted to connect emailing service to backend
* continue with renewing media 

## Day 7: 1/12/2024

### Front-End
* renew media display correct date

### Back-End

* Renewing Media

## Day 8: 2/12/2024

### Front-End

* Added pagnination on browse media
* Remade manage media to fit with current website style (Added dropdown, flipable cards)

### Back-End

* Added quantity to DB
* Put a cap on renewall
* Automatically returns borrowed media if due date is the current date
* Error handling - Messages for succsess/errors

## Day 9: 3/12/2024
### Front-End
* display error/success messages
### Back-End
* return media on duedate
* cant borrow and reserve on the same account 
* increase/decrease Quantiy on add/return 


