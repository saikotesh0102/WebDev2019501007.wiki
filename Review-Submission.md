# Review Page

## User Story

On the book page, users should be able to submit a review: consisting of a rating on a scale of 1 to 5, as well as a text component to the review where the user can write their opinion about a book. Users should not be able to submit multiple reviews for the same book.

## Proposal for Acceptance Criteria

When a user wants to write a review for a book, first we will check in the database whether they have given any review or not then, if the user havnen't given any review until then, they will get a chance to post their opinion(Here data is added to the DB). If user has already given a review then they can only edit it, they can't write a new review all together(Here data will be updated).

For rating purpose I will be using stars or smilies as shown in the picture below along with a text box for the review. And the overall rating of a book will also be given. 

Below added pictures will give you a brief understanding of my idea

![WhatsApp Image 2020-04-22 at 10 36 43](https://user-images.githubusercontent.com/53541170/79943836-972d4800-8487-11ea-96d7-a83d449e3ea4.jpeg)

![2020-04-22 (3)](https://user-images.githubusercontent.com/53541170/79943854-a4e2cd80-8487-11ea-99a3-aa465476a1ce.png)

## Technical Requirements

### Languages: 
python, HTML, CSS, SQL, JSON
### Environments: 
Python Flask, PostgreSQL, Goodreads API

## Functional Requirements

The one who has already reviewed should only be able to edit the same review and not be able to write a new one. And as the reviews change the overall rating of a book should also be changed accordingly.  

To do the same which I mentioned above I need a database named Review in which I will have ISBN(int,primary key of books) of the book, emailID(email,primary key) of the user, rating(real number) given to the book and the review(none/text) if it is given.

## Testing

Unit Testing