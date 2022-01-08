### Requirements 
### Functional Requirements
| No | <div align="left" > User Requirements |  |
| --- | --- |--- |
| `1` |User shall be able to create an account by filling in the username, name, surname, email address, and password fields. |Login & Sign-up |
| `2` |User shall be able to make an advanced search if the login is successful.| Advanced Search|
| `3` |User shall be able to search by filtering title, authors, date and keywords if the login is successful.|Advanced Search|
| |  `3.1.` User shall be able to filter date with the beginning and the end date.|Advanced Search|
| |  `3.2.` User shall be able to view article results both in descending and ascending order.|Advanced Search|
| |  `3.3.` User shall be able to reverse article results date sorting by clicking reverse.|Advanced Search|
| `4` |User shall be able to search multi-word keywords in the term field if the login is successful.| Advanced Search|
| `5` |User shall be able to make annotation search by filling term field, by making "search in annotations" activated in the advanced search.|Advanced Search|
| `6` |User shall be able to tag documents from [Wikidata](https://www.wikidata.org/wiki/Wikidata:Main_Page) if the login is successful.|Tagging|
| `7` |User shall be able to create semantic tags if the login is successful.|Tagging|
| `8` |User shall have a view activities of who they follow if the login is successful.|Activity|
| `10` |User shall follow users if the user logged in. | Activity |
| `11` |User shall unfollow users if the user logged in. | Activity |
| `12` |User shall favorite articles if the user logged in. | Activity |
| `13` |User shall unfavorite articles if the user logged in. | Activity |
| `14` |User shall see search activity if the user logged in. | Activity |
| `15` |User shall see annotation activity if the user logged in. | Activity |
| `16` |User shall able to see the user profile page containing their biography. | User Profile|
| |  `16.1.` Users shall be able to see tagged articles by the user in their user profile page .|User Profile|
| |  `16.2.` User shall be able to follow the user from the user profile page.|User Profile|
| |  `16.3.` User shall be able go to the article page from the user profile  .|User Profile|
| |  `16.4.` User shall be able to see the number of followers that profile has  .|User Profile|
| |  `16.5.` User shall be able to see the number of users that profile follow.|User Profile|
| |  `16.6.` User shall be able to see top used tags of a user .|User Profile|
| |  `16.7.` User shall be able to see articles that profile tagged recently .|User Profile|
| `17` |Users shall be able to annotate by selecting one or more keywords by moving the cursor on the article abstract.	| Annotation|
| |  `17.1.` Users shall be able to see the text of the highlighted part in the annotation section. |Annotation|
| |  `17.2.` Users shall be able to fill the free text field under the headline of the selected text section.|Annotation|
| |  `17.3.` Users shall be able to submit annotations by clicking on "Add Annotation".|Annotation|
| |  `17.4.` Users shall be able to see all annotated text sections on the article abstract as highlighted.|Annotation|
| |  `17.5.` Users shall be able to click individual annotations below the article abstract.|Annotation|
| |  `17.6.` Users shall be able to see the details of each individual annotation after they click it.|Annotation|
| |  `17.7.` Details of each annotation shall contain annotation input, annotation date, and creator of that annotation.|Annotation|




| No | <div align="left" > System Requirements |  |
| --- | --- |--- |
|`1.` |    System shall check if registration fields are filled. |Login & Sign-up |
| |  `1.1.`  System shall throw an exception message if the username is already taken. |Login & Sign-up |
| |  `1.2.`  System shall throw an exception message if the same email address exists. |Login & Sign-up |
| |  `1.3.`  System shall throw an exception message if the email address is not valid. |Login & Sign-up |
| |  `1.4.`  System shall throw an exception message if the password does not match with the password criteria. |Login & Sign-up |
| `2` |System shall record the registration information of the user to the database.|Login & Sign-up |
| `3` |System shall enable users to search without login in the main page|Search|
| `4` |System shall enable users to search by filtering title, abstract, authors, and keywords.|Advanced Search|
| `5` |System shall notify if the search topic is not available.|Search|
| `5` |System shall not allow users to search without filling the term field.|Advanced Search|
| `6` |System shall enable users to search multi-word keywords. (E.g.Reflux Disease)|Advanced Search|	
| |  `6.1.` System shall differentiate multi-word terms with merged solo terms.|Searching|
| `7` |System shall enable users to tag from [Wikidata](https://www.wikidata.org/wiki/Wikidata:Main_Page).|Tagging|
| |  `7.1.` System shall enable users to redirect Wikidata link by tag.|Tagging|
| `8` |System shall allow users to create semantic tags.|Tagging|
| |  `8.1.` System shall allow semantic tags associated with the URL from [Wikidata](https://www.wikidata.org/wiki/Wikidata:Main_Page).|Tagging|
| `9` |System shall be able to get a selected text on an article abstract.|Annotation|
| |  `9.1.` System shall be able to fill the headline of the selected keyword/s automatically.|Annotation|
| |  `9.2.` System shall be able to save the headline of the selected keyword/s.|Annotation|
| |  `9.3.` System shall be able to save the free text field filled by users.|Annotation|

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