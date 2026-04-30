# Contributions
* Describe how the work was distributed for development purposes and mention who implemented each piece. Include % contributions if multiple people have worked on any component.
# Design Decisions
* Each team member provides at least 4 design diagrams and implements them. Another team member must verify and approve them once in the repo. The points are awarded only if the code runs, and it is consistent with its design. Not adhering to software quality principles will cause deductions.
## UI Layer

## Application Layer
The classes created in order to build the Application layer were book_util and book_api (to an extent).
The main goals of the Application Layer for BookBot are to process the ISBNs of books, organize the information queried by the API into a processable format, and sort the book listings from low to high prices. To process the ISBNs, the functions clean_isbn() and is_isbn were created within book_util to clean up an ISBN provided by the user and to determine whether the provided query matches the format of an ISBN number, respectively. After the API has been queried and the books have been retrieved, the function search_google_books() within book_api helps to process the book information retrieved from the query into a dictionary data structure, making the data organized and easily accessible. Within the same function, the books are also sorted from low to high price at the end of the function by using Python's sort() function based on the "price_value" key of the items in the dictionary. The lower the "price_value" of the book, the closer it is to the front of the dictionary.
The business logic of the program belongs in the Application Layer because it is where the main analysis of the data is performed. The data is processed into whatever functionality is specified by the creators of the program. By separating the business logic into the middle layer and not putting it into any other layer, it makes the logic easier to test, maintain, and reuse in the future.

## Persistence Layer
Instead of a traditional database approach, we are using the Google Books API as our data source. This API structure is treated as our persistence layer. The upsides of using this for our persistence layer are that we have solid consistency, and our database is always filled to return accurate and up-to-date results. The search_google_books() command gives us a centralized approach to retrieving data, and other layers do not communicate with the API. This allows for a clean model access. Depending on the input style, i.e., ISBN/Title, we have different API queries to handle them. Keeping this query at this point prevents API logic from leaking into other sections. Next, we take the results collected from our fetch as raw JSON formats, and we carefully structure them. This helps the UI layer to receive a consistent structure to always read the same. We implemented a fallback mechanic for the pricing as sometimes Google Books provides inaccurate/missing pricing results. We then sort by price, so easy to display mechanics for the UI. We used aiohttp for the asynchronous HTTP requests, and this was for optimal responsiveness on Discord for users. Lastly, the configuration layer helps us to set up the environment variables securely so security is robust.

## Diagrams
### UI Layer
<p align="center">Conceptual Class Diagram</p>
<div align="center">
  <img width="350" height="534" alt="image" src="https://github.com/user-attachments/assets/69c9247e-fdb9-400d-8fe2-27306f7f9b9d" />
</div>

<p align="center">Detailed Class Diagram</p>
<div align="center">
  <img width="561" height="292" alt="image" src="https://github.com/user-attachments/assets/ee95c9ff-8217-4fa4-9d67-eddce63f9065" />
</div>

<p align="center">Sequence Diagram</p>
<div align="center">
  <img width="560" height="407" alt="image" src="https://github.com/user-attachments/assets/c7a20898-4d9b-4828-bef9-59d665a7900c" />
</div>

<p align="center">Layered Architecture Diagram</p>
<div align="center">
  <img width="388" height="450" alt="image" src="https://github.com/user-attachments/assets/7f680121-999c-4fad-9d8c-23fb2c49d306" />
</div>

### Application Layer
### Persistence Layer
### Full System