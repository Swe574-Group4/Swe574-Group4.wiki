## Scenario
Robert Michael Angelo is a researcher for Cancer Research Institute which is a US non-profit organization funding cancer research and based in New York City. He wants to read recent articles related to the relationship between smoking and lung cancer. When he does the search on PubMed database, he filters the results as they would not be older than 3 years. He also wants to tag those articles after clicking them and seeing abstract part. He wants to highlight a certain part of the abstract text and complete tagging with this selected part. 

**User**: Robert Michael Angelo

**Goal:** Search and find desired articles with keywords of lung cancer and smoking together.

**Preconditions:** The user should be logged in

**Actions:**

1. Robert adds lung cancer and smoking as a multi-word term to the search bar and hits the search button.
2. The search results are listed by the system.
3. Robert uses date selector from the left menu in order to get the recent articles.
4. The system filters results according to added filter.
5. He selects the articles he wants to tag to see the detail of it with the Abstract part.
6. He highlight the part he wants to include with tagging process.
7. He searches the tag keywords  to be added from Wikidata API.

**Acceptance Criteria:**

1. The results displayed are articles about smoking and lung cancer
2. The results displayed are articles that would not be older than 3 year
3. The tagging process should include inclusion of highlighted part form the abstract text.

## Discussion
Searching users using the tags they are created may not be effective. So we can discuss below and other options.
* Users can follow tags. So we can show the users who follow that tag.
* If a user creates a tag, the system automatically makes the user follow that tag.
* Another option is to follow articles. If one follows an article, the system can make the user follow all its related tags.
