# Highest Priority Feature: Filtering Results by Condition/Format/Vendor/Price
## Description:
Target User: Users who want to filter down listings based on particular interests.
User-System Interactions: User selects whether they want to filter the listings by textbook condition, format, vendor, and price.  Filtering options are not mutually exclusive.
System Interface Behaviors: When the user selects a filtering option, the system will output the listings depending on the filtering option chosen (ie. If the user selects “Price: Low to High”, the output will show the lowest price at the top).  Priority of the filtering options when multiple are selected will be decided upon later down the line.
## Value to Customer:
This feature provides users with a way to specifically filter down the textbook options based on what they are looking for in a textbook. If they are looking for the lowest-priced textbook, the system will give them the lowest-priced textbook at the top of the options.
## Reason for Inclusion:
Let users filter options based on preference.
## Rationale:
User Before the Feature: I was trying to find the lowest-priced textbooks on Google, but I couldn’t find any sorted listings for the textbook I wanted.
User After the Feature: After using TextbookFinder, I was able to get a clean list of the specific textbook I was looking for, sorted by the lowest price.
User Before the Feature: I wanted a way to sort through real and fake or preview listings for my required textbooks.
User After the Feature: After using TextbookFinder, I was able to find an efficient way to filter through real listings only.

# Feature: Rent/Buy Selector
## Description:
Target User: For users who have firmly decided on renting or owning the textbook
User-System Interactions:  User inputs into the system their preference of buying or renting textbooks.
System Interface Behaviors:  Depending on the input given by the user, the system will process the input and output the correct textbook listings based on the input.
## Value to Customer:
This saves the hassle of the user looking through a whole list of both rental and full buy textbook options.
## Reason for Inclusion:
Gives the user a good option for filtering through outputs.

# Feature: Direct Link to Seller
## Description:
Target User: Users who want to be able to directly purchase/rent the textbook on the spot,
User-System Interactions:  Users will be able to click on a hyperlink from each listing provided by the output, which leads to the website where they can purchase/rent the textbook.
System Interface Behaviors:  Once the system finds the textbooks that it wants to output, it takes the link for each of them and provides them in the output.
## Value to Customer:
This feature saves the user time by giving the user a direct link to the textbook instead of the user manually searching for the website itself and then looking up their textbook.
## Reason for Inclusion:
Provides users with a convenient way of accessing the textbook provided by the output.

# Feature: Textbook Selector via Title or ISBN
## Description:
Target User: Users looking to search for specific textbooks.
User-System Interactions:  The user will input the textbook title or the ISBN number of their specific textbook.
System Interface Behaviors:  The system will take this input and create an output made up of only listings with the specified title/ISBN.
## Value to Customer:
Users can search for specific textbooks and are not given filler listings that are made up of textbooks resembling the input that bulk up the output.
## Reason for Inclusion:
Provides the user with the option to look for specific textbooks.

# Feature: Discord Bot
## Description:
Target User: Users who utilize the messaging service Discord.
User-System Interactions:  Users will invite the Discord bot into their Discord server and have access to the capabilities of TextbookFinder.
System Interface Behaviors:  Once the bot joins the server, it will establish itself and will send an initial message detailing its capabilities and how to utilize all the functionalities properly.
## Value to Customer:
Provides users who are acclimated to the Discord service with a tool for their textbook-searching needs.
## Reason for Inclusion:
This is the option we have decided on to implement our service.
