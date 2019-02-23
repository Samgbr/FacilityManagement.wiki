This module has four data access layer classes and domain layer classes. These are:
1. Maintenance Request
2. Maintenance Order
3. Maintenance Schedule
4. Maintenance
### Service Class Methods
It has a Maintenance a Model and Service class responsible for implementing the following methods and some of the code snippets is included below.
+ Add a Maintenance Request
+ Add Maintenance Order
+ Add Maintenance Schedule
+ Add Maintenance
+ Gets Maintenance Cost for a Facility
```
//Calculate Maintenance cost for facility
	public double MaintenanceCostForFacility(String roomID) {
		double totalCost = 0.0;
		try {
			
			Set<MaintenanceRequest> requests = maintenanceRequestDAO.getMRequestsByRoomID(roomID);
			for (MaintenanceRequest r: requests) {
				totalCost += maintenanceDAO.getMaintenanceCost(r.getMorderID());
			}
			
		} catch (Exception se) {
		      System.err.println("FacilityMaintenanceCostService: Threw a Exception retrieving Facility Maintenance Cost.");
		      System.err.println(se.getMessage());
		}
		return totalCost;
	}
```
+ Gets a Facility Issues Occurrence Rate
```
//Calculate problem rate for facility
	public Map<String,Integer> listMaintenanceRequestIssuesRate(String roomID) {
		
		try {
			Map<String,Integer> problemRate = maintenanceRequestDAO.listMaintenanceRequestIssuesRate(roomID);
	    	return problemRate;
	    } catch (Exception se) {
	      System.err.println("FacilityMaintenanceProblemRateService: Threw a Exception retrieving Facility Problem Rate.");
	      System.err.println(se.getMessage());
	    }
		return null;
	}
```
+ Calculates Down Time for a Facility in days by calculating the actual maintenance start and end dates
```
//Calculate down time for a facility in days
	public long MaintenanceDownTimeFacility(String roomID) {
		long days = 0;
		try {
			
			Set<MaintenanceRequest> requests = maintenanceRequestDAO.getMRequestsByRoomID(roomID);
			for (MaintenanceRequest r: requests) {
				days += maintenanceDAO.getMaintenanceDownTime(r.getMorderID());
			}
			
		} catch (Exception se) {
		      System.err.println("FacilityMaintenanceCostService: Threw a Exception retrieving Facility Maintenance Cost.");
		      System.err.println(se.getMessage());
		}
		return days/ (1000 * 60 * 60 * 24);
	}
```
Links:
+ [Home](https://github.com/Samgbr/FacilityManagement/wiki)
+ [Facility Module](https://github.com/Samgbr/FacilityManagement/wiki/Facility-Module)
+ [Inspection Module](https://github.com/Samgbr/FacilityManagement/wiki/Inspection-Module)
+ [Reserve and Use](https://github.com/Samgbr/FacilityManagement/wiki/Reserve-and-Use-Module)
