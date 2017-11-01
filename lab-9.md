ADVANCED SOFTWARE ENGINEERING
LAB ASSIGNMENT 9
1.Create REST services for CRUD operation in MongoDB for any oneof the below mentioned usecases:i)Use YELP node js API to fetch the review/restaurant/business data from YELP.Yelp API forNode.js(https://github.com/olalonde/node-yelp)ii)Use Four Square Api for getting the venues of particular location.


**MONGODB:**
MongoDB is a free and open-source cross-platform document-oriented database program. Classified as a NoSQL database program, MongoDB uses JSON-like documents with schemas.
**YELP API:**
Created yelp account to access the phone data.
![](https://github.com/harikaadivanne/CS5551_Harika03_labassignments/blob/master/lab%209/Documentation/Account.PNG)

After creating the account in Yelp generated access tokens as given in the above screen shot from the link in it i got the json data.
Phone data is in the form of json.
![](https://github.com/harikaadivanne/CS5551_Harika03_labassignments/blob/master/lab%209/Documentation/json.PNG)
Here on entering the particular name and click on the search button the details of the particular data is retrieved.
![](https://github.com/harikaadivanne/CS5551_Harika03_labassignments/blob/master/lab%209/Documentation/1.jpeg)
![](https://github.com/harikaadivanne/CS5551_Harika03_labassignments/blob/master/lab%209/Documentation/2.jpeg)
Database will be created and data will stored accordingly.
On deleting a particular person record it automatically deletes in the database and same to updates.
![](https://github.com/harikaadivanne/CS5551_Harika03_labassignments/blob/master/lab%209/Documentation/3.jpeg)
![](https://github.com/harikaadivanne/CS5551_Harika03_labassignments/blob/master/lab%209/Documentation/4.jpeg)

CRUD OPERATIONS:
CREATE,READ,UPDATE and DELETE are the operations.Here in this assignment i performed the delete and read operation from the crud operations.Crud operations can also facilitate viewing and searching information.it is to cover listing of large data sets which bring additional complexity such as pagination when the data sets are too large to hold easily in memory.

Read Operation:
Data will be inserted in the database and it can be readable.
![](https://github.com/harikaadivanne/CS5551_Harika03_labassignments/blob/master/lab%209/Documentation/before%20deletion.PNG)
Data can be deleted and the same operation can be reflected in MOngodb as follows the screen shot
![](https://github.com/harikaadivanne/CS5551_Harika03_labassignments/blob/master/lab%209/Documentation/after%20deletion.PNG)

Source code link:
https://github.com/harikaadivanne/CS5551_Harika03_labassignments/tree/master/lab%209/source/nodetest1
Documentation link:
https://github.com/harikaadivanne/CS5551_Harika03_labassignments/tree/master/lab%209/Documentation