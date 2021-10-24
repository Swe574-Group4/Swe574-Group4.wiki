## Scenario

Cahit Tomruk is a gastroenterologist in Cerrahpaşa University. Cahit wants to access recent research on reflux while using Promed service. Recently, he has been investigating articles related to the correlation of reflux and postnasal drip. Cahit would like to access related articles which he might have skipped. Likewise, Cahit does not want to search his interest areas overtime to keep with the novel articles. He would like the service to suggest him articles related to his interest areas. 

User: Cahit Tomruk

Goal: Suggest relevant articles to the user. 

Preconditions: 
1. User is logged-in to the system.
2. User is a premium user. 
3. The user has read articles related to reflux which are tagged with the tag "postnasal drip" 

Actions:

1. Cahit goes to the _search page_.
2. On the search page Cahit observes the _suggestions section_.
3. Cahit views the lists of suggestions provided by the service.
4. He sees that 2 new articles have been published and tagged with "postnasal drip".
5. He clicks on the suggested item to view the related articles. 
6. Cahit accesses one of the newly published articles. 

Acceptance Criteria:

1. System displays _suggestions section_ under the _search page_.
2. System lists suggestions in the _suggestions section_ by relevance and category.
3. The suggestions are relevant to users' activities (past queries, articles read, followed users/tags etc.)
4. System shall redirect user to the related page after user to click on the item.

## Discussion
