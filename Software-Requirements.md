### Requirements 
### Functional Requirements
| No | <div align="left" > User Requirements |  |
| --- | --- |--- |
| `1` |User shall be able to create an account by filling in username, email address, and password fields. |Login & Sign-up |
| `2` |User shall be able to make an advanced search if the login is successful.| Searching|
| `3` |User shall be able to search by filtering title, abstract, authors, and keywords if the login is successful.|Searching|
| |  `3.1.` User shall be able to filter date with the beginning and the end date.|Searching|
| |  `3.2.` User shall be able to view article results in a chronological order.|Searching|
| `4` |User shall be able to search multi-word keywords without separating the keywords if the login is successful.| Searching|
| `5` |User shall be able to search with tags by adding tags in the advanced search.| Searching|
| `6` |User shall be able to search with multiple tags.| Searching|
| `7` |User shall be able to tag documents from [Wikidata](https://www.wikidata.org/wiki/Wikidata:Main_Page) if the login is successful.|Tagging|
| `8` |User shall be able to create semantic tags if the login is successful.|Tagging|
| `9` |User shall have a view panel for activities in accordance with preferences if the login is successful.|Activity|
| `10` |User shall follow users if the user logged in. | Activity |
| `11` |User shall unfollow users if the user logged in. | Activity |
| `12` |User shall able to see user profile page. | User Profile|
| |  `12.1.` User shall be able to see tagged article by the user in their user profile page .|User Profile|
| |  `12.2.` User shall be able to follow the user from the user profile page.|User Profile|
| |  `12.3.` User shall be able go to the article page from the user profile  .|User Profile|
| |  `12.4.` User shall be able to see number of followers that profile has  .|User Profile|
| |  `12.5.` User shall be able to see number of users that profile follow .|User Profile|
| |  `12.6.` User shall be able to see top used tags of a user .|User Profile|
| |  `12.7.` User shall be able to see articles that profile tagged recenty .|User Profile|




| No | <div align="left" > System Requirements |  |
| --- | --- |--- |
|`1.` |    System shall check if registration fields are filled. |Login & Sign-up |
| |  `1.1.`  System shall throw an exception message if the username is already taken. |Login & Sign-up |
| |  `1.2.`  System shall throw an exception message if the same email address exists. |Login & Sign-up |
| |  `1.3.`  System shall throw an exception message if the email address is not valid. |Login & Sign-up |
| |  `1.4.`  System shall throw an exception message if the password does not match with the password criteria. |Login & Sign-up |
| `2` | System shall grant access to users with the approval of the admin.|Login & Sign-up |
| |  `2.1.`  System shall notify admin via mail for sign-up requests. |Login & Sign-up |
| |  `2.2.`  System shall show sign-up requests in the activity panel of admin's view. |Login & Sign-up |
| `3` |System shall record the registration information of the user to the database.|Login & Sign-up |
| `4` |System shall enable users to search by filtering title, abstract, authors, and keywords.|Searching|
| `5` |System shall notify if the search topic is not available.|Searching|
| `6` |System shall enable users to search multi-word keywords without separating the keywords (E.g.Separation Anxiety Disorder)|Searching|	
| |  `6.1.` System shall differentiate multi-word terms with merged solo terms.|Searching|
| `7` |System shall enable users to tag documents from [Wikidata](https://www.wikidata.org/wiki/Wikidata:Main_Page).|Tagging|
| `8` |System shall allow users to create semantic tags.|Tagging|
| |  `8.1.` System shall allow semantic tags associated with the URL from [Wikidata](https://www.wikidata.org/wiki/Wikidata:Main_Page).|Tagging|
| `9` |System shall allow tags only with the proof of concept such as title, and keywords retrieved from PubMed.|Tagging|
| `10` | System shall update articles on a daily basis if there are new articles.|Searching|


### Non-functional Requirements
|  | <div align="left" > Availability and Reliability Requirements | 
| --- | --- |
| ``1`` | System shall be up and running 24/7.|
| ``2`` | Software updates shall be applied not more than once a month.|
| |  `2.1.`System shall show a message and length of time for the updates.|
| ``3`` | System shall be in English.|
| ``4`` | System shall have a defect rate less than 2%.|

|  | <div align="left" > Portability Requirements | 
| --- | --- |
| ``1`` | System shall be available in Web Browser.|

|  | <div align="left" > Performance Requirements | 
| --- | --- |
| ``1`` | System shall retrieve documents up to and equal to 5 seconds.|
| ``2`` | System shall allow users to tag up to and equal to 5 seconds.|

|  | <div align="left" > Confidentiality Requirements | 
| --- | --- |
| ``1`` | System shall not share user data with 3rd parties.|

|  | <div align="left" > Usability Requirements | 
| --- | --- |
| `1` | System shall provide the option to tag documents.|
| `2` | System shall provide the latest activities of users.|
| `3` | System shall send tag notifications to users upon their searches.|