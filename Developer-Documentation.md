## Software Requirements

1. Users will be able to signup/login into the portal using their credentials. If the users provide invalid credentials, the signup/login will be unsuccessful.

2. Once the signup/login is successful, a list of packages (flight, hotel accommodation, and rental car) along with the cost offered by the travel agency, will be displayed to the user.

3. According to the user’s requirement (booking type - flight, hotel accommodation, and rental car), they can select features like book trip, view/print trip, or cancel the trip.

4. Users can book a trip based on the Route ID, Hotel ID, and Car ID indicated in the brochure.

5. Users can also add passengers by entering the passenger details.

6. The software program will display the total rates of the trip.

7. Users will be automatically offered a discount if they choose more than one type of booking. 

8. Users will be notified if a particular trip (route) is not available.

9. Users can view and print their booked trip at any time of their convenience.

10. Users can cancel their booked trip without any additional charges.

11. Users can log out of the system once their needs are fulfilled.

## Software Design

The client needs to go through the login framework using their username and password for accessing the application. If the client provides invalid credentials, the login will be unsuccessful. The client can proceed once the login details have been verified. Similarly, if a new user is accessing the application, they will be required to go through the signup framework and enter their details including username and password. The client can proceed once the signup details have been verified.  

Upon getting access to the main menu, the client can view our travel agency brochure which consists of a list of routes, hotels, rental cars along with their cost offered by the Travel agency. According to the client’s requirement, they can select features from the main menu which are to book a trip, view/print a trip, cancel the trip, or log out. 

In order to book a trip, the client will be first prompted to select a route to which they want to travel followed by applying to add passengers feature. Once all the passenger details are added, the client will be asked if they wish to add a hotel accommodation or a rental service, or both to their booking. If the client does not wishes to add hotel or car service, all the steps of the booking are completed, booking ID is generated and the client can view the total fare of the trip as well as a summary of their booking for a flight. 

If the client wishes to add hotel accommodation to their trip, then the client will be prompted to select a hotel in which they wish to stay and for how many days. Since the client chooses more than one type of booking, a 5% discount will be offered. The client can view the total fare of the trip as well as a summary of their booking for flight and hotel. 

If the client wishes to add a rental car to their trip, then the client will be prompted to select a rental car service in which they wish to travel and for how many days. Since the client chooses more than one type of booking, a 5% discount will be offered. The client can view the total fare of the trip as well as a summary of their booking for flight and car. 

If the client wishes to add both hotel accommodation and a rental car to their trip, then the client will be prompted to select the desired hotel and rental car service and for how many days. Since the client chooses all sorts of types of bookings, a 15% discount will be offered. The client can view the total fare of the trip as well as a summary of their booking for flight, hotel, and car. 

The view/print trip feature displays the summary of the trip, and the client can print the booking details at any time of their convenience using their booking ID. The cancel trip allows a client to cancel their trip by providing their booking ID without any additional charges. Once the client's need is fulfilled, they can log out of the system. 

The data flow diagram describing the flow of the Travel Agency Management System is illustrated below:

![Data_Flow_Diagram](https://github.com/imsarahkhan/Group_3_Travel-Agency-Management-System/blob/Develop-1/Flow_Diagram.png)

## Testing Strategy

In unit testing, programmers test individual program units, such as functions in isolation. After ensuring that individual units work to a satisfactory extent, modules are assembled to construct larger subsystems. Consequently, in functional testing (black-box testing), one does not have access to the internal details of a program and is concerned only with the part that is accessible outside the program, that is, just the input and the externally visible outcome. Likewise, our project also follows unit testing and black-box testing to develop the test cases. 

## Program Output

The figure below shows a sample booking on the terminal. It makes use of all booking types.

![sample_1](https://github.com/imsarahkhan/Group_3_Travel-Agency-Management-System/blob/Develop-1/images/flight_hotel_car.jpg)

## Future Work
As future work, we would like to extend our project by adding certain functionalities like modifying trips which allows the users to modify their booked trips. This feature will implement the removal of passengers which consecutively needs modification in the total fare. This feature will also allow the users to edit their booking type(flight, hotel, and car). Furthermore, we plan to work on the cancellation fees and refunds. As an enhancement, we would like to incorporate the database to maintain the information of our travel management system.