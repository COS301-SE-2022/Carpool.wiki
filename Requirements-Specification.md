# Introduction
## Introduction
_Explain the vision and objectives. State the business need for the application and summarise the scope of the project._  

Carpool is a mobile application that helps students find affordable transport to and from campus or longer trips such as returning home for semester break. Carpool provides students with a central location whereby they can post, find, and join safe car trips. This application allows students with vehicles to save on petrol costs as well as provide affordable transportation to students who do not have vehicles. Students can travel to their desired location while sharing the car and expenditures.
## Class Diagram
_Illustrate the software solution using a valid and correctly formatted UML class diagram. Ensure correct use of association, aggregation, composition and related concepts such as multiplicity._  

<img src="https://drive.google.com/uc?export=view&id=1bpe2KQaYXlI_vHWms2XjRC2AhfdTG9ka">  

## User Characteristics
_List all intended users and explain for what purpose each of them would use the system._  

Students will be the only users of the application and will be verified through their university email. Students can be broken up into two categories:

**Drivers:**
Drivers are students who own vehicles and want to share their car and expenditure with other students.  
* Drivers can create trips by posting the date, seats available, price per seat, starting location and destination of the trip. This information will be posted on the application, and other students (passengers) can book a seat in the driver’s car. The driver can accept or decline the students that book seats.
* Drivers can cancel the trips that they have created.
* Once the trip has been confirmed, and all passengers are in the car, the driver is responsible for starting and ending the trip.
* Drivers can rate their passengers once the trip is completed.

**Passengers:**
 Passengers are students who do not drive but wish to share a ride with other students.  
* Passengers will input their source and destination, as well as the time. A selection of possible journeys will be presented to them, from which they may choose a carpool to participate.
* Before selecting a driver, the passenger is able to view the driver’s profile as well as their licence information for security purposes.
* Once the trip has been completed, passengers can rate the driver.
# Functional Requirements
## Use Cases
_Draw high level use case diagrams for the use cases of your system. Number them for traceability purposes. Ensure use cases are done using a service contract approach as this will greatly assist in design tests for your system_
## Requirements
_Specify functional requirements to satisfy the use cases. Formulate them in terms of requirements and subrequirements._
## Subsystems
_Assign the requirements to subsystems. in Figure 1. For each concrete use case a use case diagram with the required functionality in the form of includes and extends relationships to lower level use cases. Use <> to specify sub-functionality for a given functionality and <> if the sub-functionality is optional. Show the required functionality within a system boundary as actions (ovals). The actors (stick figures) are people or other systems requesting or delivering services (labels on the connection line between an actor and an action). Group the requirements in logical modules that can be implemented as inter-dependent subsystems with low coupling and high cohesion_
# Quality Requirements
_Specify and quantify each of the quality requirements relevant to the system. Examples of quality requirements include performance, reliability, scalability, security maintainability, usability._
# Trace-Ability matrix - Requirements vs Subsystems
_A matrix with requirements numbers as rows and the sub-systems as columns. Include both functional and quality requirements. Indicate with x in the cells which subsystem will implement the solution to satisfy the requirement._