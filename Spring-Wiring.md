We have used Spring framework for wiring using setter injection and application-context XML file to create beans and inside beans add properties based on the module and class dependencies. For Spring wiring the first thing we did is to implement a dependency inversion principle by creating an interface to loosely-couple the dependencies between classes that are dependent to each other and implement the interface in the model classes. Here is the application-context XML file.
```
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xmlns:context="http://www.springframework.org/schema/context"
	xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-3.0.xsd
		http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context-3.0.xsd">

	<description>Wiring the dependencies for the Facility Management Application.</description>

	<context:component-scan base-package="com.fms" />
	
	<bean id="phone" class="com.fms.model.facility.Phone" scope="prototype"/>
	<bean id="room" class="com.fms.model.facility.Room" scope="prototype" />
	<bean id="user" class="com.fms.model.user.User" scope="prototype">
		<property name="maintenanceRequest" ref="maintenanceRequest" />
		<property name="reserve" ref="reserve"/>
	</bean>
	
	<bean id="maintenanceRequest" class="com.fms.model.maintenance.MaintenanceRequest" scope="prototype">
		<property name="room" ref="room"/>
		<property name="maintenanceOrder" ref="maintenanceOrder"/>
	</bean>
	<bean id="maintenanceOrder" class="com.fms.model.maintenance.MaintenanceOrder" scope="prototype">
		<property name="maintenanceSchedule" ref="maintenanceSchedule"/>
	</bean>
	<bean id="maintenanceSchedule" class="com.fms.model.maintenance.MaintenanceSchedule" scope="prototype" >
		<property name="maintenance" ref="maintenance"/>
	</bean>
	<bean id="maintenance" class="com.fms.model.maintenance.Maintenance" scope="prototype"/>

	<bean id="inspection" class="com.fms.model.inspection.Inspection" scope="prototype">	
		<property name="building" ref="building"/>
	</bean>	
	
	<bean id="building" class="com.fms.model.facility.Building" scope="prototype">
		<property name="phones">
			<set>
	           <ref bean="phone" />
	        </set>
		</property>
		<property name="rooms">
			<set>
	            <ref bean="room" />
	        </set>
		</property>
	</bean>
	<bean id="reserve" class="com.fms.model.reserveuse.Reserve" scope="prototype">
		<property name="room" ref="room"/>
		<property name="inUse" ref="inUse" />
	</bean>
	
	<bean id="inUse" class="com.fms.model.reserveuse.InUse" scope="prototype">
		<property name="room" ref="room"/>
	</bean>
	
	<bean id="facilityService" class="com.fms.model.facility.service.FacilityService" scope="prototype">
		<property name="building" ref="building" />
	</bean>
	<bean id="inspectionService" class="com.fms.model.inspection.service.InspectionService" scope="prototype">
		<property name="inspection" ref="inspection" />
	</bean>
	<bean id="userService" class="com.fms.model.user.service.UserService" scope="prototype">
		<property name="user" ref="user" />
	</bean>
	
</beans>
```
The project have three service beans and these are facilityService, inspectionService and userService. FacilityService bean is used to inject facility data with it's phone and rooms under the facility. On the other hand, Inspection Service handles inspection setter injection and the User Service injects user initiated services such as Maintenance Request and Facility Reservation.
To test the functionalities of the implementation, we write a client class under the view module. To show case some of the implementation here are code snippets.
UserService class Setter Injection 
```
private User user;

	public User getUser() {
		return user;
	}

	public void setUser(User user) {
		this.user = user;
	}
```
User Model Class Instances
```
private String userID;
	private String Name;
	private String phoneNumber;
	private String address;
	private String typeOfUser;
	private Reserve reserve;
	private MaintenanceRequest maintenanceRequest;
```
User Interface
```
public interface UserI {
	
	public String getUserID();
	public void setUserID(String userID);
	public String getName();
	public void setName(String name);
	public String getPhoneNumber();
	public void setPhoneNumber(String phoneNumber);
	public String getAddress();
	public void setAddress(String address);
	public String getTypeOfUser();
	public void setTypeOfUser(String typeOfUser);
	public Reserve getReserve();
	public void setReserve(Reserve reserve);
	public MaintenanceRequest getMaintenanceRequest();
	public void setMaintenanceRequest(MaintenanceRequest maintenanceRequest);

}
```
User Client Class
```
UserService userService = (UserService) context.getBean("userService");
			//Add User
		 	User user = userService.getUser();
			user.setUserID(userID);
			user.setName("Peter");
			user.setAddress("3510 North Street, Chicago,IL");
			user.setPhoneNumber("7735581010");
			user.setTypeOfUser("Employee");
```
User Initiated Maintenance Request
```
//Add Maintenance request
		MaintenanceRequest request = user.getMaintenanceRequest();
	    
		request.setRequestID(requestID);
		request.setDescription("Chair Broken");
		request.setRequestDate("2019/02/18");
		request.setUserID(user.getUserID());
		request.setRoomID(roomID2);
```
User Initiated Facility Reservation
```
Reserve reserve = user.getReserve();
		reserve.setReserveID(reserveID);
		reserve.setDateFrom("2019/03/01");
		reserve.setDateTo("2019/03/15");
		reserve.setUserID(user.getUserID());
		reserve.setRoomID(roomID2);
		reserve.setrStatus("Reserved");
```
Links:
+ [Home](https://github.com/Samgbr/FacilityManagement/wiki)
+ [Facility Module](https://github.com/Samgbr/FacilityManagement/wiki/Facility-Module)
+ [Inspection Module](https://github.com/Samgbr/FacilityManagement/wiki/Inspection-Module)
+ [Maintenance Module](https://github.com/Samgbr/FacilityManagement/wiki/Maintenance-Module)
+ [Reserve and Use Module](https://github.com/Samgbr/FacilityManagement/wiki/Reserve-and-Use-Module)