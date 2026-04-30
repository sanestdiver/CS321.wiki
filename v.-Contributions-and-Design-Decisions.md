# Contributions
### Ashley
* Implemented the main bot startup logic and the Discord view components.
* Implemented connection fallbacks.

### Matthew
* Implemented the helper utility functions used for ISBN cleaning and ISBN format checking.
* Managed user inputs for invalid/ISBN checking such as 10 or 13 format ISBNs.

### Brendan
* Implemented the Google Books API handling and configuration setup.
* Implemented communication with APIs and fallbacks for failed communication.

### Minh
* Implemented the Discord command structure and embed message formatting.
* Helped connect the modularized files together since the earlier versions of the bot were originally written in a single-file structure.
* Wrote most of the first iteration of the bot.

# Design Decisions
## UI Layer
The UI layer was built upon Discord slash commands, embed, and interactive modules. The main file responsible for the UI layer is the commands file which directly defines the commands used by the user such as /help, /buy, /rent, and /all. These commands are how the user interacts with Discord. When a user enters a command, the UI Layer receives the input and sends it to the Application Layer for processing.

For the /buy command, the user enters a book title or ISBN. The UI layer then checks the user's query and calls the correct book search logic, and displays the results back to the user via embeds. The results are shown through embedded messages instead of plain text as it better organizes the information and makes it more visually appealing. The embeds display important details such as the title, author, price, ISBN, and possible purchase links.

The UI layer utilizes helper functions such as create_result_embed(), create_placeholder_embed(), and create_help_embed() to keep the Discord messages consistent. The help embed is a manual for the user on how to use the bot, while placeholder embeds are used for features such as renting and combined listings that are not fully implemented. This keeps the user experience polished as users still receive a proper response instead of an error or an unfinished message.

Another important component of the UI layer is the BookSelectView, which allows users to interact with search results through Discord components such as dropdown menus or buttons. This makes the bot more robust and easier to use, as users do not have to scroll through an excessive amount of text; instead, they can select the correct book result they want and view further details.

Overall, the UI layer is responsible for user interaction, input management and result display. It does not directly handle the main book-searching logic or raw API processing. Keeping the UI separate from the Application and Persistence Layers makes the bot easier to maintain because visual changes can be made without changing the core book search logic. This modular approach allows for further changes to be made on UI without having to change the other layers.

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
<br>
<br>
<p align="center">Detailed Class Diagram</p>
<div align="center">
  <img width="561" height="292" alt="image" src="https://github.com/user-attachments/assets/ee95c9ff-8217-4fa4-9d67-eddce63f9065" />
</div>
<br>
<br>
<p align="center">Sequence Diagram</p>
<div align="center">
  <img width="560" height="407" alt="image" src="https://github.com/user-attachments/assets/c7a20898-4d9b-4828-bef9-59d665a7900c" />
</div>
<br>
<br>
<p align="center">Layered Architecture Diagram</p>
<div align="center">
  <img width="388" height="450" alt="image" src="https://github.com/user-attachments/assets/7f680121-999c-4fad-9d8c-23fb2c49d306" />
</div>
<br>
<br>

### Application Layer
<p align="center">Conceptual Class Diagram</p>
<div align="center">
  <img width="488" height="300" alt="image" src="https://github.com/user-attachments/assets/5ee780c0-40c9-4977-8fc0-a99803226fad" />
</div>
<br>
<br>
<p align="center">Detailed Class Diagram</p>
<div align="center">
  <img width="343" height="361" alt="image" src="https://github.com/user-attachments/assets/9130fa4f-e8f0-40cc-ad31-220c062c3e32" />
</div>
<br>
<br>
<p align="center">Sequence Diagram</p>
<div align="center">
  <img width="566" height="372" alt="image" src="https://github.com/user-attachments/assets/644e809c-61e9-42c4-8696-d646155be361" />
</div>
<br>
<br>
<p align="center">Responsibility Diagram</p>
<div align="center">
  <img width="452" height="232" alt="image" src="https://github.com/user-attachments/assets/5f3424bb-b414-4793-8cab-0b630befdf24" />
</div>
<br>
<br>

### Persistence Layer
<p align="center">Persistence Class Diagram</p>
<div align="center">
  <img width="311" height="330" alt="image" src="https://github.com/user-attachments/assets/3dfdbb23-3c1b-4cbd-873c-030e7e5f0ec8" />
</div>
<br>
<br>
<p align="center">Database/Schema Diagram</p>
<div align="center">
  <img width="185" height="356" alt="image" src="https://github.com/user-attachments/assets/f0a30704-bf16-4971-8ee6-0d53ba9d43a1" />
</div>
<br>
<br>
<p align="center">Sequence Diagram for Saving/Retrieving Data</p>
<div align="center">
  <img width="370" height="211" alt="image" src="https://github.com/user-attachments/assets/a4b232cc-5b2f-4447-9833-df6ae4a46bcf" />>
</div>
<br>
<br>
<p align="center">Layered Dependency Diagram</p>
<div align="center">
  <img width="329" height="379" alt="image" src="https://github.com/user-attachments/assets/450526a4-fb7e-4fab-aa57-618b37fbd6c8" />
</div>
<br>
<br>

### Full System
<p align="center">Overall Layered Architecture Diagramm</p>
<div align="center">
  <img width="491" height="379" alt="image" src="https://github.com/user-attachments/assets/1d1b8fbd-566b-483f-9f0c-96fb9f5eed07" />
</div>
<br>
<br>
<p align="center">Full-System Sequence Diagram</p>
<div align="center">
  <img width="533" height="418" alt="image" src="https://github.com/user-attachments/assets/9f2ba24a-f3e4-4650-90e4-2020e28c2d44" />
</div>
<br>
<br>
<p align="center">Deployment or Technology Stack Diagram</p>
<div align="center">
  <img width="504" height="318" alt="image" src="https://github.com/user-attachments/assets/fae7caa6-2e65-4e54-85b8-f2b6a4ac78cd" />
</div>
<br>
<br>
<p align="center">Final Integrated Class/Package Diagram</p>
<div align="center">
  <img width="439" height="592" alt="image" src="https://github.com/user-attachments/assets/56274a0b-0555-4b89-add4-22163492404f" />
</div>
<br>
<br>