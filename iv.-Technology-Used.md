Tech Stack for BookBot:

- Python: This is the main programming language we used for all files to implement the functionality of our app.
- UI Framework: Discord.py was used for the user interaction layer, and it handles all the inputs and responses inside Discord, such as commands.
- aiohttp: The HTTP client for API calls. This works asynchronously and allows for requests to be structured to be sent to external APIs.
- Google Books API: Used to retrieve book data, and this provides a persistence layer for our results by supplying the relevant metadata (author, title, price).
- dotenv: This was for environment variable handling.
- Layered Arc: Our app is structured into a UI layer, Business Logic layer, and Data Persistence layer, all separate for better maintainability.