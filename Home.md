                                     # Homework 2 - Domain Model and UseCase Model

#### List of Functional Requirements:
| FR# | Description | Priority# |
| -------|------------|-----------|
| FR1 | The car rental system shall allow authenticated users to login | 10 |
| FR2 | The car rental system shall allow the user to create an account if not registered , and then proceed to login | 9 |
| FR3 | The car rental system shall allow the user to view the availability of different makes of cars and respective models and features(automatic, manual etc.) | 7 |
| FR4 | The car rental system shall allow the user to select a particular car of user’s choice or suggest another car in case of unavailability. | 6 |
| FR5 | The car rental system shall allow the users to define their specific location, date of car return/rental, price class so as to let them view the rental fleet suitably. | 8 |
| FR6 | The car rental system shall display diverse price variations for the user depending on the plan they pick out.| 5 |
| FR7 | The car rental system shall allow the user to make reservations or modify/cancel a reservation if needed. | 4 |
| FR8 | The car rental system shall allow user to block several rental cars and get an invoice of those reservations. | 3 |
| FR9 | The car rental system shall provide access to the users for payments page to settle their invoices after car is returned. | 2 |
| FR10 | The car rental system shall allow the user to access their rental information and generates invoices to the company, if user reserves on behalf of the company. | 1 |


#### Brainstorming Results:

| Brainstorming list |
| -------------- |
| Customer |
| Customer account |
| Car |
| create |
| search |
| make |
| model |
| location |
| select |
| availability |
| rented from |
| returned on |
| price class|
| booking information |
| Company |
| reserve |
| edit |
| choose |
| Rental plans |
| daily unlimited miles plan |
| weekly 10% discount plan |
| salesperson |
| Reservations |
| settles |
| Check out |
| Maintenance |
| Invoice |
| cover |
| settles |
| Repair information |


#### classification results:

| Brainstorming List | Classification result |
| ------------------ | --------------------- |
| Customer | (C)Customer |
| Customer account | (C)Customer account |
| Car | (C)Car |
| create | (AS)create |
| search | (AS)search for(availability) |
| make | (A)make |
| model | (A)model |
| location | (C)location |
| select | (AS)select(car) |
| availability | (A)available |
| rented from | (AS)(Car,location) |
| returned on | (AS)(Car,location) |
| price class| (A)price class |
| booking information | (A)booking information |
| Company | (C)Company |
| reserve | (AS)reserve(Car,Customer) |
| edit | (AS)edit reservation(Car,Customer) |
| choose | (AS)choose(Customer,Car) |
| Rental plans | (C)Rental plans |
| daily unlimited miles plan | (I)daily unlimited miles plan |
| weekly 10% discount plan | (I)weekly discount plan |
| salesperson | (C)Salesperson |
| Reservations | (AC)Reservations |
| settles | (AS)(Customer,Invoice) |
|         | (AS)(Company,Invoice) |
| Check out | (AS)checkout(Customer,Car) |
| Maintenance | (V)Maintenance |
| Invoice | (C)Invoice |
| cover | (AS)charge(Invoice,Reservations) |
| Repair information | (V)Repair information |

#### Domain Model Diagram:
![DomainModel](https://user-images.githubusercontent.com/90477368/225516890-b40c6a46-fdd4-463f-adc1-3a8a38fda664.png)

#### Usecase Model:
*Abstract usecase with unique id:* UC1. Search for a car

*High level usecase:*
- *TUCBW:* This use case begins when the user enters the search criteria based on make, model,feature,location and date and clicks on check availability button
- *TUCEW:* This use case ends when the user views the list of available cars in the system.

*Abstract usecase with unique id:* UC2. View Car Details 

*High level usecase:*
- *TUCBW:* This use case begins when the user clicks on view car details button to see the price and available dates
- *TUCEW:* This use case ends when the user visualizes the details of the selected car

*Abstract usecase with unique id:* UC3. Make Reservation

*High level usecase:*
- *TUCBW:* This use case begins when the user selects particular car to proceed for check out
- *TUCEW:* This use case ends when the user observes reservation confirmation page.

*Abstract usecase with unique id:* UC4. Edit Rent a Car Reservation

*High level usecase:*
- *TUCBW:* This use case begins when the user clicks on edit/modify the reservation button on the homepage.
- *TUCEW:* This use case ends when the user receives successful reservation updation message.

*Abstract usecase with unique id:* UC5. Make Payment

*High level usecase:*
- *TUCBW:* This use case begins when the user selects reservation and clicks on make payment button
- *TUCEW:* This use case ends when the user observes payment confirmation message on the homepage

*Expanded Use Case(MAIN SUCCESS SCENARIO):* 
-----------------------------------------

**UC4: Edit Rent a Car Reservation**  <br/> 
**Precondition: The car rental system is available and displays the homepage**
| Actor: User | Car Rental System |
|-----------------|-------------------|
| 1. TUCBW: This use case begins when the user clicks on edit/modify the reservation button on the homepage  | 2. The system displays search tab with several other options to filter the reservations |
| 3. The user enters the modified search details and clicks on search button  | 4. The system displays the reservations according to the search details entered  |
| 5. The user edits the reservation by clicking on update button  | 6. The system displays the updated reservation details on the homepage  |
| 7. TUCEW: This use case ends when the user receives successful reservation updation message. | | <br/>
**Postcondition: None** 


#### Usecase Diagram
![Usecase diagram](https://user-images.githubusercontent.com/90477368/225516737-baf0cbdb-e978-429f-9846-748e53f1cf9f.png)
#### Functional_Requirement and Usecase Traceability Matrix:
*Traceability Matrix*

| Requirement ID | Requirement Priority | UC1 | UC2 | UC3 | UC4 | UC5 | 
|----------------|----------------------|-----|-----|-----|-----|-----|
| FR1 | 10 |  |  |  |  |  |  
| FR2 | 9 |  |  |  |  |  |  
| FR3 | 7 |  |  |  |  |  |  
| FR4 | 6 |  |  |  |  |  |  |
| FR5 | 8 | 
| FR6 | 5 | 
| FR7 | 4 | 
| FR8 | 3 | 
| FR9 | 2 | 
| FR10 | 1 | 
| | Use Case Score |  |  |  |  |  |  |

