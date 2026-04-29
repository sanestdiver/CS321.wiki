Briefly discuss all the tools, platform, design patterns (at least 5) used when implementing your solution

Tech Stack for BookBot:
- Python: main programming language for all files
- Discord.py: UI interaction layer (what users see)
- aiohttp: HTTP client for API calls (asynchronous)
- Google Books API: used to retrieve book data - this provides a persistence layer for our results
- dotenv: environment variables handling
- Layered Arc: UI layer, Business Logic layer, Data Persistence layer, all in separate