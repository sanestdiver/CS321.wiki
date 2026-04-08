Use Case Diagram
Actors

Student (Discord user)
Book APIs (ISBN resolver / Google Books)
Pricing APIs
Admin

Use Case Descriptions
1) Mode Selection (Rent/Buy)

Primary Actor: Student
Goal: Select rent, buy, or both for listings

Preconditions:
The Discord bot is running and waiting for input.
The user provides a valid mode.

Postconditions:
The system stores the selected mode.

Basic Flow:
The user selects rent, buy, or both.
The system confirms the selection.
The system applies the mode to the results.

Alternate / Exception:
If no mode is provided, the system defaults to both.
If the input is invalid, the system asks for a valid option.

2) Search Textbook by Title/ISBN

Primary Actor: Student
Supporting Actors: Book APIs, Pricing APIs
Goal: Identify the correct textbook

Preconditions:
The user provides a title or ISBN.

Postconditions:
The system confirms the correct book.

Basic Flow:
The user enters a query.
The system validates the ISBN or resolves the title.
The system confirms the correct edition.
The system retrieves pricing data.

Alternate / Exception:
If multiple matches are found, the system asks the user to choose.
If the ISBN is invalid, the system asks for correction.
If no match is found, the system suggests refining the query.
If APIs are unavailable, the system proceeds with limited results.

3) Filter Results

Primary Actor: Student
Goal: Narrow down results

Preconditions:
Results are available to filter.

Postconditions:
Displayed results match the selected filters.

Basic Flow:
The user selects filters (price, condition, format, vendor).
The system applies the filters.
The system ranks the filtered results.

Alternate / Exception:
If no results match, the system suggests adjusting filters.
If filters conflict, the system asks for clarification.

4) Get Direct Links

Primary Actor: Student
Supporting Actors: Pricing APIs
Goal: Access listings directly

Preconditions:
At least one valid listing exists.

Postconditions:
The system provides direct links.

Basic Flow:
The user requests links.
The system checks that listings are valid.
The system returns links with details (price, condition, vendor).

Alternate / Exception:
If a link is unavailable, the system omits it.
If a listing is outdated, the system warns the user.

5) Configure Sources and Preferences

Primary Actor: Admin
Goal: Manage system configuration

Preconditions:
The admin is authorized.

Postconditions:
Configuration changes are saved.

Basic Flow:
The admin reviews current settings.
The admin updates sources or rules.
The system applies and confirms changes.

Alternate / Exception:
If the configuration is invalid, the system rejects it.
If the user is unauthorized, access is denied.

6) View Ranked Results

Primary Actor: Student
Supporting Actors: Pricing APIs
Goal: View cheapest valid options

Preconditions:
The book has been identified.
Pricing data is available.

Postconditions:
A ranked list of results is displayed.

Basic Flow:
The system gathers pricing data.
Invalid listings are removed.
Results are ranked from lowest to highest price.
The system displays a clean list.

Alternate:
If only a few results exist, the system shows what is available.

Relationships

Search Textbook includes validating the ISBN
Filter Results extends viewing ranked results
User is generalized into Student and Admin