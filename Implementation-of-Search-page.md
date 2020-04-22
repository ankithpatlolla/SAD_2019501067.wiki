# Search page
This page will help the user to search books of his/her interest. They can search with isbn, title or author of the book. This page is shown only for logged in user

# UI design
When a user is logged in then he/she will get this search page contains a drop down box, he/she can choose only one from the options.
* ISBN
* TITLE
* AUTHOR
A search button and also a input field is provided to search their interest.

# Implementation
* We can get the book from the books table and search can done by using LIKE.
* If there are any related books to the search then will display the books to user with hyper links
* If there is no related books in the books table, then will display a message "NO RESULTS FOUND"
* If user click on the hyper link then unique id of the book will render to the book page.
* Book page will display the details of the book.

Click here for implementation of book page 


