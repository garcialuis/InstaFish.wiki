## Use Case Diagram
![](http://i.imgur.com/VPYWrXX.jpg)
##Activity Diagram
![](http://i.imgur.com/TSQSay5.jpg?1)
## Class Diagrams
![Instafish Class Diagram](http://i.imgur.com/4LCuuhC.png)

Instafish utilizes four main classes for its object architecture. User contains the attributes of all users: first name, last name and number of posts. It also contains methods to instantiate a fish record, post, and delete posts. 

FishRecords encapsulates all information about a sighting. Fishtype, latitude, longitude, informationBox, and id. It also contains a method to edit the information. The relationship between User and FishRecord is one-to-many.

FishDB contains all FishRecord objects. It also contains the methods to add a record or remove a record from the Fish DB. The relationship between the Fish Record and FishDB is many-to-one.

CurrentLocation instantiates the current geographical constraint within the map. It is a subset of FishDB. It contains the dimensional constrains along with all aggregated records. The relationship between CurrentLocation and FishDB is many-to-many.


