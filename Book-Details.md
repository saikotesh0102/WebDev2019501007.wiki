## User story

When users click on a book from the results of the search page, they should be taken to a book page, with details about the book: its title, author, publication year, ISBN number, and any reviews that users have left for the book on your website.
On your book page, you should also display (if available) the average rating and number of ratings the work has received from Goodreads.

## Acceptance criteria

A layout which has a book image on the left side with the Average rating for the Book and Number of the reviews for the Book. Book Details with the Name, Author and Publication year on the beside of the book. Review button at the bottom if the user hasn't reviewed the book before. If reviewed, Edit the Review option instead of just review.

This is the Layout.

![IMG_20200421_195849770](https://user-images.githubusercontent.com/55688250/79878457-103a8a00-840b-11ea-87ca-f613bbabd77e.jpg)


## Technical Requirements
### Languages : 
* Python
* HTML  
* JSON 
* CSS
* SQL
### FrameWorks
* Python flask
* Goodreads API
* PostGreSQL

## Functional Requirements

**Front End : **The user who has already reviewed should only be able to edit the same review and not be able to write a new one(Multiple reviews are not allowed). And as the reviews change the overall rating of a book should be updated accordingly.

**Server End : ** Once the user Sends the request to get to the book Details Page, it will be redirected to the URI /Nameofthebook. If the book has a review already given by the user then it will be retrieved from the database and Displayed to the user with an option to Edit or Delete the Review.

## Testing

Unit Testing