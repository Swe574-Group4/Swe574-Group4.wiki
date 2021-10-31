## Scenario
Jason is a medical student and his research topic is Dementias. He needs to examine medical articles from a system dated between 1960-1980. Since the date range is quite big, the date filtering option would be nice for him. Moreover, he would like to have the search results in chronological order so that he can see the progress of Reflux Disease in time.


**User**: Jason

**Goal:** Search and collect articles with date filtering option, in chronological order.

**Preconditions:** The user should be logged in

**Actions:**

1. Jason visits the *Search* page.
1. He fills the *term* field as *Reflux*.
1. He clicks on the *date* field.
1. He first selects the beginning date, then the end date.
1. He receives a warning stating there is no article existing between these dates.
1. He rearranges the date range.
1. He clicks the *search* button.
1. The system displays the articles in chronological order. 

**Acceptance Criteria:**

1. The system should allow users to filter the date field.
2. The system should let users specify the beginning and the end dates. 
3. The system should return a user-friendly response when there is no article between these dates.
4. The system should display article search results in chronological order.

## Discussion
Users may try to choose a non-existing date or confuse the beginning and the end dates.
* Users can be warned if a non-existing date is chosen.
* The non-existing date would be invisible. 
* The system might not allow the user to choose a former date as the beginning date.