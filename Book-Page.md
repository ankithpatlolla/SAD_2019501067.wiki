# Book Page
Book page role is to display all the details of the book and reviews if any given by the users after obtaining the ISBN number from the search page results.
# UI design
When user click on the ISBN number in the search result page it will redirect to a book page and shows all the details and reviews of the book.
# Implementation
* When user clicks on the book from the search result page it goes to /bookpage route in application. py.
* Then using ISBN (unique) number of the book we retrieve the data from the book table and also from the reviews table.
* Then in bookpage. html we have to display the details of the book.
