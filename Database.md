For this project we have used a local Mysql database to store our captured data. The way we have implemented the database is first we come up with a database schema from the requirement specification and improve it as we are doing the project. The database schema can be found in the README file. To connect to the database we used JDBC driver. To implement some of the methods we have written queries. Here are some of the queries and their use.
1. To retrieve Maintenance Issues
```
String selectQuery = "SELECT Description from maintenancereq GROUP BY Description";
```
2. To retrieve Maintenance Issues Rate
```
String selectQuery = "SELECT Description,COUNT(*) AS Rate from maintenancereq where RoomID='" + roomID +"' GROUP BY Description HAVING count(Description)";
```
3. To Get a Facility Usage Rate
```
String selectQuery = "SELECT RoomID,COUNT(*) AS UsageRate from inuse where RoomID='" + roomID +"' GROUP BY RoomID HAVING count(RoomID)";
```
Links:
+ [Home](https://github.com/Samgbr/FacilityManagement/wiki)
+ [Facility Module](https://github.com/Samgbr/FacilityManagement/wiki/Facility-Module)
+ [Inspection Module](https://github.com/Samgbr/FacilityManagement/wiki/Inspection-Module)
+ [Maintenance Module](https://github.com/Samgbr/FacilityManagement/wiki/Maintenance-Module)
+ [Reserve and Use Module](https://github.com/Samgbr/FacilityManagement/wiki/Reserve-and-Use-Module)