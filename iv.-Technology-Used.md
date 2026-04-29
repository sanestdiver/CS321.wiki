Tech Stack for BookBot:

- Python: The main programming language for all files to implement the functionality
- UI Framework: Discord.py was used for the user interaction layer and handles all inputs and responses inside Discord
- aiohttp: The HTTP client for API calls. This works asynchronously and sends requests to external APIs.
- Google Books API: Used to retrieve book data and this provides a persistence layer for our results by supplying the relevant metadata (author, title, price).
- dotenv: This was for environment variables handling.
- Layered Arc: Our app is structured into a UI layer, Business Logic layer, and Data Persistence layer, all separate for better maintainability.