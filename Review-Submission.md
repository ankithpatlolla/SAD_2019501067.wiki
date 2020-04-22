# **Review submission**
On the book page, users should be able to submit a review: consisting of a rating on a scale of 1 to 5, as well as a text component to the review where the user can write their opinion about a book. Users should not be able to submit multiple reviews for the same book.

## **UI design**
When a user is logged in, then he/she will get this page contains a 5-star rating and a comment box, he/she can give the rating and review.

## **Implementation**
create a table with the book name and username as composite primary key, such that only one user contains one review
if the user is given to review and rating, then he cannot rate it further. 
table columns are:
primary key(book name, username);rating;review