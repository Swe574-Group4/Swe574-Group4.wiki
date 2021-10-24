## Scenario
Marie Curie is a researcher for Nobel Winners Science Association (NWSA). Her main interest field is the long-time effects of radioactivity on the human body. She wants to follow researchers who has the same interest. She wants to search for users based on one or more tags that the users created. Then she wants the system to allow her to follow the most relevant users. Also, she wants to unfollow a user if she thinks that the one is not relevant to her anymore.

**User**: Marie Curie

**Goal:** Find people from related fields and follow them.

**Preconditions:** The user should be logged in

**Actions:**

1. Marie goes to the *User Activity* page.
1. She writes *radioactivity* into the tag field.
1. She clicks the search button.
1. The system displays related users to her.
1. She finds out that the first user created these tags: *radioactive, radioactivity, polonium, radium.*
1. She clicks the follow button.
1. The system displays the user as *Followed*.

**Acceptance Criteria:**

1. The system should allow one or more tags for searching.
2. The system should list users by their relevance.
3. If two users have the same relevance, the one who registered earlier should be prioritized.
4. The user should be able to follow the users.

## Discussion
Searching users using the tags they are created may not be effective. So we can discuss below and other options.
* Users can follow tags. So we can show the users who follow that tag.
* If a user creates a tag, the system automatically makes the user follow that tag.
* Another option is to follow articles. If one follows an article, the system can make the user follow all its related tags.
* **We can skip all of them and can have user search field. If nothing specified, we can list all users. If specific user entered, we can list it or relevant ones. So this can be achieved with less complexity.**
