# The Problem:
Students are often forced to overpay for required textbooks because price comparison online is fragmented and difficult to find. The same book can have multiple listings across marketplaces, each with different conditions (new/used), formats (print/digital), and purchase types (buy/rent). Listings from sites are very commonly misleading or missing important context, so students end up spending an excessive amount of time hunting for books with the risk of buying the wrong item or overpaying.
# The Motivation:
Since textbooks are a major recurring expense, even saving a couple of dollars per class means a lot. Additionally, students may not have the time to open a dozen sites to compare conditions for multiple textbooks. Forgetting to verify the safety of the purchase could also potentially waste more time and money. Many classes and students are already on Discord, so adding this feature is seamless, making it easy to run searches and buy textbooks with confidence.
# The Basic Solution:
Our team proposed a Discord bot that takes a textbook title or ISBN and returns the top X cheapest legitimate options for purchase. First, the system would validate the ISBN or resolve the title, then query multiple sources for pricing and availability, and convert all finds into a single clean listing. Users would be able to filter through different book conditions and view the ranked list with direct links in Discord.
# Existing Alternatives:
	The main alternatives that exist in the market are manual comparison sites, such as BookScouter aggregators, and other retail comparison tools that are limited to a specific vendor. The shortcomings of these are that students are still forced to jump between multiple sites and tabs, and many tools don’t prioritize confirming the exact ISBN or edition. Most importantly, these applications require visiting external websites and are not as naturally integrated into the student workflow. TextbookFinder emphasizes verification of correct editions and ISBNs before ranking prices and produces a user-controlled output for the top X results through different filters. It also allows students to search results inside a platform that is already used, and is designed for fast and efficient decision-making above all.

# Rationale:
Initial assumption: Students only care about the lowest price.
Issue: The cheapest listings are often not usable, whether it be a free preview or an unavailable listing.
User Story: As a college student myself, I want to search my textbook to get a list of the cheapest valid options for the correct edition, so I don’t accidentally buy the wrong book.
New assumption: Students want cheap and correct with minimal effort.
Solution: We prioritized trust and correctness first by verifying the correct book edition and internal filtering for invalid or misleading results.

Initial assumption: Students want to be able to find the exact textbook as detailed by their syllabi.
Issue: Manually searching with a search engine (ie. Google) tends to give random editions of a textbook.
User Story: When I try looking for a cheaper version of a textbook, I get excited when I see a cheap price, but then realize it’s for a completely different edition.
New assumption:  Students want to not only find a cheap price on textbooks, but also to save time by not constantly coming across irrelevant listings.
Solution:  We make sure that when filtering through different listings, the correct edition is shown to the student and no irrelevant listings are given.

Initial assumption: Students search multiple websites themselves to try to find the best deal or the fastest way to get their book.
Issue: Switching between websites/tabs is time-consuming and possibly confusing, and students may miss better deals.
User Story: As a college student, I want to see a list of all available textbook options in one place so I can look and compare prices rather than checking multiple websites.
New assumption: Students want convenience and efficiency when comparing textbook prices.
Solution: Aggregation of listings from multiple sources into a single listing, allowing students to compare prices, formats, and availability easily.

Initial assumption: Students are told by University to buy the textbooks recommended on the university bookstore, however buying the textbook elsewhere may lead to a better deal.
Issue: Students can be missing out on saving money by trying to buy textbooks through the university bookstore rather than seeing better deals that exist elsewhere.
User Story: As a college student, I want the freedom to see the cheapest possible way to obtain my book. I don’t want to only have access to buying textbooks through university bookstores.
New assumption: Students can now see how and where all the possible deals are and compare to see if there exists a better deal than the one the university is offering.
Solution: Scraping all possible sources and creating a single list detailing how much and where each deal is being offered. Students can now see all prices, discounts, etc.

