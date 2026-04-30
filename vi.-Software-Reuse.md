External Libraries:
- aiohttp was used for the HTTP requests to the APIs. This did the heavy lifting for the networking, especially since we need it asynchronously. 
- dotenv was used to handle the environment variables, like the API keys. This helped with handling sensitive data that we need to use but don't want to have leaked around the codebase.

External API:
- Google Books API was used for providing our app with reliable data. It acted as our source for the persistence layer. The metadata is reliable and up-to-date.

Framework:
- Discord.py was the main framework reused, and it handled user commands and interactions.

Overall, the reuse of these technologies helped with development and allowed for quick implementation, with more time being focused on storyboard/use cases. It helped us to streamline the focus to the functionality of our app rather than getting stuck on the infrastructure. The only thing we would note for future use cases is that the data availability is limited to one source (Google Books), so we would expand to other API endpoints with different technologies.