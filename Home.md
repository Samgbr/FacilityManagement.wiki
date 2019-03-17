# Welcome!
This is a detail documentation regarding the application features and functionalities.
## Purpose
The main aim of the Application captures and tracks Facility data, its inspection, maintenance activities and its facility reservation and usage for a company. We assume this application is used for Company internal business use. 
## How Implemented
First we as a developer analyzed the data that need to be captured based on the requirement specification document provided. The following are our findings:
1. A Facility is a Building, Manufacturing Space, Warehouse, etc. for a company that has Rooms inside it.
2. A Facility has more than one phone numbers but each Facility has a specific Address.
3. A Facility is inspected by Engineers, Government Body or Any External Body.
4. A Facility is Maintained based on Maintenance Request from Employees or Managers. The Request when accepted an Order created and then Scheduled for actual Maintenance Task.
5. A Facility before use an Employee or Managers Reserve and the Use it.
## Modules
The application is designed into four modules. These are:
### Facility Module
This module is responsible for capturing Facility data including address and it phone catalog.
### Inspection Module
Each Facility Inspections will be handled in this module
### Maintenance Module
Maintenance Request, Order, Schedule and Actual Maintenance Activity is stored and tracked by its status.
### Reserve and Use Module
Room Reservation and Usage captured and stored with each reservation status.

This are the links to each modules wiki page.
+ [Facility Module](https://github.com/Samgbr/FacilityManagement/wiki/Facility-Module)
+ [Inspection Module](https://github.com/Samgbr/FacilityManagement/wiki/Inspection-Module)
+ [Maintenance Module](https://github.com/Samgbr/FacilityManagement/wiki/Maintenance-Module)
+ [Reserve and Use Module](https://github.com/Samgbr/FacilityManagement/wiki/Reserve-and-Use-Module)
+ [Spring Wiring](https://github.com/Samgbr/FacilityManagement/wiki/Spring-Wiring)