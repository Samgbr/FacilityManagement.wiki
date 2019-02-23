This module main task is to reserve facility and track it usage as per the reservation. Ii also store if a facility is used during the reservation intervals. Both domain and data access layers are implemented here. The module classes are Reserve and InUse. A Service class is implemented on the domain layer. Here are some of the methods:
1. Assign Facility to use
```
public void assignFacilityToUse(InUse inUse) {
			
		try {
				inUseDAO.insertInUse(inUse.getUsageID(),inUse.getrStatus(),inUse.getReserveID(), inUse.getRoomID(),inUse.getUserID(),inUse.getUsedInInterval());
			}catch (Exception se) {
			      System.err.println("FacilityFacilityUsageService: Threw a Exception adding Facility Usage.");
			      System.err.println(se.getMessage());
			}
	}
```
2. Reserve a Facility
```
//Insert facility reservation
	public void addReservation(Reserve reserve) {
		
		try {
				reserveDAO.insertReservation(reserve.getReserveID(), reserve.getDateFrom(), reserve.getDateTo(),reserve.getUserID(), reserve.getrStatus(), reserve.getRoomID());
			}catch (Exception se) {
			      System.err.println("FacilityReservationService: Threw a Exception Reserving Facility.");
			      System.err.println(se.getMessage());
			}
	}
```
3. Check if Facility is used in interval
```
//Is Facility used during interval
			public int getFacilityIntervalUsage(String rid) {
					
					try {
						return inUseDAO.getFacilityIntervalUsage(rid);
				    } catch (Exception se) {
				      System.err.println("FacilityintervalUsageService: Threw a Exception retrieving Facility Interval Usage.");
				      System.err.println(se.getMessage());
				    }
					return 0;
			}
```
4. List actual Facility usage
```
//List Actual Facility Usage
			public InUse getActualFacilityUsage(String rid) {
				
				try {
					InUse inUse = inUseDAO.getActualFacilityUsage(rid);
			    	return inUse;
			    } catch (Exception se) {
			      System.err.println("FacilityActualUsageService: Threw a Exception retrieving Actual Facility Usage.");
			      System.err.println(se.getMessage());
			    }
				return null;
			}
```
5. Vacate Facility
```
//Vacate Facility
			public void vacateFacility(String rid) {
				
				try {
					inUseDAO.vacateFacility(rid);
					reserveDAO.cancelReservation(rid);
			    } catch (Exception se) {
			      System.err.println("VacateFacilityService: Threw a Exception retrieving Vacate Facility.");
			      System.err.println(se.getMessage());
			    }
			}
```
6. Calculates Usage Rate
```
//Calculate Usage Rate
			public Map<String, Integer> facilityUsageRate(String rid) {
				
				try {
					return inUseDAO.facilityUsageRate(rid);
			    } catch (Exception se) {
			      System.err.println("FacilityUsageRateService: Threw a Exception retrieving Facility Usage Rate.");
			      System.err.println(se.getMessage());
			    }
				
				return null;
			}
```
Links:
+ [Home](https://github.com/Samgbr/FacilityManagement/wiki)
+ [Facility Module](https://github.com/Samgbr/FacilityManagement/wiki/Facility-Module)
+ [Inspection Module](https://github.com/Samgbr/FacilityManagement/wiki/Inspection-Module)
+ [Maintenance Module](https://github.com/Samgbr/FacilityManagement/wiki/Maintenance-Module)
 