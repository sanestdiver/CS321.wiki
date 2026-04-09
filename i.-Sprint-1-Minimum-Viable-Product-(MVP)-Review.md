# Comparison with Storyboard Use Cases
## Feature: Textbook Search System
<p align="center">
<img width="400" height="308" alt="image" src="https://github.com/user-attachments/assets/94149bd2-5c4a-4b1e-b9a2-5a6d2f64e435" />
</p>

### Similarities 
- MVP follows how the storyboard shows how the system gathers the list of books
- MVP reflects the use of Discord in the storyboard

### Differences
- MVP displays each book listing by showing the rank it comes in when it comes to price, title, book cover, description, the actual price, and a link to the retailer.  Meanwhile, the storyboard only displays each book listing with the rank, title, and link to the retailer.
- In the MVP, to search for a book, you need to type /book first. In the storyboard, it only shows the user typing the book's title.

***

## Feature: View Ranked Results
<p align="center">
<img width="429" height="336" alt="image" src="https://github.com/user-attachments/assets/ee805fcb-8539-4445-8f49-31053190a00c" />
</p>

### Similarities
- The MVP and storyboard's use of Discord
- The way the MVP and storyboard process user input
- The MVP and storyboard showing the top 5 cheapest book options

### Differences
- The way the MVP displays the top 5 cheapest options is slightly different compared to the storyboard. The way that the MVP displays the books is that it shows the whole description of the book, while the storyboard only shows the rank, title, and the link
- The MVP does not show the "Showing Top 5 Cheapest Options" text; rather, it highlights the cheapest option with the tag "🏷️ Cheapest Option" and shows that it is rank 1

***

## Feature: Direct Links to Listings
<p align="center">
<img width="429" height="336" alt="image" src="https://github.com/user-attachments/assets/324f27da-f072-4d26-b4ee-c4af953a625e" />
</p>

### Similarities
- By clicking on the link provided by the output list, it leads directly to the source of where to buy the book

### Differences
- The way that the links are displayed diverges between the MVP and the storyboard.  In the storyboard, it shows how the link given to the user is the full URL, while the links provided by the output in the MVP are hyperlinks instead

***

## Feature: Resolve/Confirm ISBN and Edition
<p align="center">
<img width="429" height="336" alt="image" src="https://github.com/user-attachments/assets/f6a3d31f-33fd-4646-bb7f-96454f37f5d8" />
</p>

### Similarities
- The processing of the book title/ISBN in the system

### Differences
- The way the listings are displayed to the student differs between the MVP and this storyboard.  In the storyboard, the book listings only include the ranking of the book based on the price, title, a short description, a link, and an image on the left side of the output. However, in the MVP, a larger description for the book is provided, hyperlinks are provided rather than URLs, and an image of the book cover is included on the right side of the listing rather than the left.
- In the MVP, the correct book is confirmed through the system only for now, and it does not ask the user if it is the correct book, like in the storyboard.

# Comparison with User Stories
## Feature: Textbook Search System
### User Story 1: As a student, I want to search by title or ISBN so I can find the right textbook for my class.
- In the MVP, the user is able to search for their textbook via title and ISBN.

## Feature: View Ranked Results
### User Story 1: As a student, I want to search my textbook to get a list of the most cheapest valid options, and change the number of top X finds.
- In the MVP, the user is currently limited to seeing only the list of the top 5 cheapest options for the book they input.
### User Story 2: As a student, I want results sorted by price so I can quickly find the cheapest option.
- The MVP automatically sorts the listings by price (low to high)

## Feature: Direct Links to Listings
### User Story 1: As a student, I want direct links so I don’t have to search for the listing again.
- In the list of books given to the user, hyperlinks are provided to the user, which go directly to the source where they can buy the book.

## Feature: Resolve/Confirm ISBN and Edition
### User Story 1: When I try looking for a cheaper version of a textbook, I get excited when I see a cheap price, but then realize it’s for a completely different edition.
- The MVP provides the user with the correct book that they are looking for and not a random listing.

# Testing
## Test Case Format
When inputting test cases to the MVP, this command is typed into the message bar on Discord: 
- /book query:\<Book Title\>

Once you type in "/book" with a server that has this Book Price Bot, you can hit the tab button and then start typing in the book you want. By pressing Tab, it automatically adds the "query:" part of the command.

## Note
- Most of the test cases only show a list of four options, but five options have in fact been output (Fifth option is lower down the screen).

## Test Cases
### Test Case 1 - /book query: The Great Gatsby
<img width="540" height="960" alt="image" src="https://github.com/user-attachments/assets/1b9d612d-d558-40e1-8d05-5f3a25b57841" />

### Test Case 2 - /book query: Chainsaw Man, Vol. 1
<img width="540" height="960" alt="image" src="https://github.com/user-attachments/assets/58d296ee-cf45-493d-a5ba-50e5670551ce" />

### Test Case 3 - /book query: Tim Roughgarden, Algorithms Illuminated, Omnibus Edition
<img width="540" height="960" alt="image" src="https://github.com/user-attachments/assets/69a513d1-05b2-4592-bba2-d48405e57da4" />


### Test Case 4 - /book query: Fundamentals of Database System (7th Edition) by Ramez Elmasri and Shamkant B. Navathe
<img width="540" height="960" alt="image" src="https://github.com/user-attachments/assets/8654145e-0208-4570-8f8b-eef4fa4f84bf" />


