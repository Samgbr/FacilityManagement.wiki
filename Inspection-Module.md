This module has implemented data access layer and domain layer. It has list inspections method responsible for listing all inspection performed as well as adding inspection data.

```
//retrieve all inspections for a facility
	public Set<Inspection> getBuildingInspections() {
		
		Connection connection = DBConnect.getDatabaseConnection();
		
		Set<Inspection> inspections = new HashSet<>();
		
		try {
			Statement selectStatement = connection.createStatement();
			
			String selectQuery = "SELECT * from inspection";
			ResultSet resultSet=selectStatement.executeQuery(selectQuery);
			
			while(resultSet.next()) {
				String inspectionID=resultSet.getString("InspectionID");
				String dateFrom=resultSet.getString("DateFrom");
				String dateTo=resultSet.getString("DateTo");
				String userID=resultSet.getString("UserID");
				String facilityID=resultSet.getString("FacilityID");
				String inspectionType=resultSet.getString("InspectionType");
				
				Inspection inspection=new Inspection();
				inspection.setInspectionID(inspectionID);
				inspection.setDateFrom(dateFrom);
				inspection.setDateTo(dateTo);
				inspection.setUserID(userID);
				inspection.setFacilityID(facilityID);
				inspection.setInspectionType(inspectionType);
				inspections.add(inspection);
				
				
			}
		}catch(SQLException se) {
			se.printStackTrace();
		}finally {
			if(connection != null) {
				try {
					connection.close();
				} catch (SQLException e) {}
			}
		}
		return inspections;
	}
```
Links:
+ [Home](https://github.com/Samgbr/FacilityManagement/wiki)
+ [Facility Module](https://github.com/Samgbr/FacilityManagement/wiki/Facility-Module)
+ [Maintenance Module](https://github.com/Samgbr/FacilityManagement/wiki/Maintenance-Module)
+ [Reserve and Use Module](https://github.com/Samgbr/FacilityManagement/wiki/Reserve-and-Use-Module)