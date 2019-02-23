This Module has a data access layer and domain layer. As per the requirement the following methods are implemented in the domain layer. Some of the methods implementation code snippets are shown below.
1. List Facilities
Lists all Company Facilities
2. Get Facility
List a specific Facility
3. Available Capacity
On a Facility it retrieves the capacity
```
//Get available capacity for a facility
	public int getAvailableCapacity(String fid) {
		Building building = getFacility(fid);
		return building.getCapacity();
	}
```
4. Add a new Facility
Inserts a new Facility
```
// Insert Building data
	public Building insertBuildingInfo(String facilityID, String facilityName, String address, String city, String state, String zipcode, String type, int capacity, Set<Phone> phones, Set<Room> rooms) {
		
		Building building = new Building();
		building.setFacilityID(facilityID);
		building.setFacilityName(facilityName);
		building.setAddress(address);
		building.setCity(city);
		building.setState(state);
		building.setZipcode(zipcode);
		building.setType(type);
		building.setCapacity(capacity);
		building.setPhones(phones);
		building.setRooms(rooms);
		
		Connection connection = DBConnect.getDatabaseConnection();
		try {
			Statement insertStatement = connection.createStatement();
				
				String insertQuery = "INSERT INTO building(FacilityID, FacilityName, Address,City,State,ZipCode,Type,Capacity) "
						+ "VALUES('"+facilityID+"','"+facilityName+"','"+address+"','"+city+"','"+state+"','"+zipcode+"','"+type+"','"+capacity+"')";
				insertStatement.executeUpdate(insertQuery);	
				
				
				phoneDAO.insertPhoneInfos(building.getPhones());
				roomDAO.insertRoomInfos(building.getRooms());
				
		}catch(SQLException se) {
			se.printStackTrace();
		}finally {
			if(connection != null) {
				try {
					connection.close();
				} catch (SQLException e) {}
			}
		}
		return building;		
	}
```
5. Remove Facility
Delete Facility with its Rooms inside it
```
//Remove a Facility
	public void deleteBuilding(String fid) {
		Connection connection = DBConnect.getDatabaseConnection();
		try {
			Statement deleteStatement = connection.createStatement();
			
			phoneDAO.deletePhone(fid);
			roomDAO.deleteRooms(fid);
			
			String deleteQuery = "DELETE FROM building WHERE FacilityID='"+fid+"'";
			deleteStatement.executeUpdate(deleteQuery);	
						
		}catch(SQLException se) {
			se.printStackTrace();
		}finally {
			if(connection != null) {
				try {
					connection.close();
				} catch (SQLException e) {}
			}
		}
		
	}
	
```
Links:
+ [Home](https://github.com/Samgbr/FacilityManagement/wiki)
+ [Inspection Module](https://github.com/Samgbr/FacilityManagement/wiki/Inspection-Module)
+ [Maintenance Module](https://github.com/Samgbr/FacilityManagement/wiki/Maintenance-Module)
+ [Reserve and Use Module](https://github.com/Samgbr/FacilityManagement/wiki/Reserve-and-Use-Module)