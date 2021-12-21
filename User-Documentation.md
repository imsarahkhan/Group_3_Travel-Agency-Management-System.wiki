This page provides detailed instructions on how to use the Travel Agency Management System.

## Introduction

Travel Agency Management System allows is a software that allows users to book their trips and have a safe journey. It makes your travel simpler, faster, and easier. It offers flight booking, hotel accommodations, car rentals at cheaper rates. 

## Installation

Travel Agency Management System can be run on Cygwin compiler or any other IDE with GNU GCC compiler. Further instructions about how to install Cygwin can be found on this [link](https://cygwin.com/install.html).

To download the project, follow the steps below:
* Install Git (The 'User' can use Git bash or any other software of choice to clone the project).
* Create a new folder for the project. Right-click inside the folder and open gitbash.
* Type the following command in the git terminal:

`git clone https://github.com/imsarahkhan/Group_3_Travel-Agency-Management-System/`

OR

Go to https://github.com/imsarahkhan/Group_3_Travel-Agency-Management-System/ and click on the Download ZIP to download the project.

## Compilation

* Open the folder containing the project downloaded in the previous step and copy its path.
* Open Cygwin64 Terminal, type cd `(path)`, and enter.
* Ensure to initialize the project using make clean to remove all build artifacts.
* Run the `Project_Program.exe` from the cmake-build-debug folder. The screenshot below shows the expected output after executing this command.

![Terminal](https://github.com/imsarahkhan/Group_3_Travel-Agency-Management-System/blob/u_develop/images/Terminal.jpg)

## Usage

`Project_Program.exe` needs to be executed and then clients see the home page of the Travel Agency Management System. 
The user will have the option to choose signup or login.

![Home](https://github.com/imsarahkhan/Group_3_Travel-Agency-Management-System/blob/Develop-1/images/home.jpg)
 
### Signup 

* In the case of new users, the option 1-Signup is chosen and the user needs to input his/her information like the full name, email id, username, and password.
* The username should be 5-8 characters long and the password should be 8-10 characters long. The username or the password should be NULL.
* The user needs to enter the password twice to make sure that the password entered by the user is appropriate. 
* If the password entered by the user for the second time doesn't match with the password of the first time then the user registration is unsuccessful and he needs to choose the signup function again to register into the Travel Agency Management System.

![Signup](https://github.com/imsarahkhan/Group_3_Travel-Agency-Management-System/blob/Develop-1/images/sign_up.jpg)

### Login

* Already existing users choose this option to login into the system using their credentials. 
* In case of invalid credentials given by the user, the users fail to login into the system.
* Successful login will prompt the users to the main menu and allow them to view the brochure which comprises a list of routes, hotels, and rental cars along with the cost associated with each booking type. 
* The main menu of the travel management system comprises the various services offered by the system like book trip, view/print trip, cancel trip, or logout.

![Login](https://github.com/imsarahkhan/Group_3_Travel-Agency-Management-System/blob/Develop-1/images/login.jpg)

### Book trip

* Under the book trip function, the users are prompted to input the route id in which they wish to travel via flight. Post choosing the route id the users will be prompted to add the number of passengers and the passenger details to their trip.
* After that the users will be asked whether they would like to add hotel accommodation or rental car service to their trip. 
* If they don’t want to add hotel or car service, they need to choose the option NONE and their booking is completed and their booking ID is generated.
* The user can view the total fare of the trip as well as a summary of their booking for the flight.

![flight](https://github.com/imsarahkhan/Group_3_Travel-Agency-Management-System/blob/Develop-1/images/book_hotel.jpg)

* If the user wishes to add hotel accommodation to their trip, they will be prompted to select a hotel in which they wish to stay and for the number of days, they want to stay. 
* Since the user chooses more than one type of booking, a 5% discount will be offered and that gets applied to the total fare of their booking. The user can view the total fare of the trip as well as a summary of their booking for flight and hotel. 

![flight_hotel](https://github.com/imsarahkhan/Group_3_Travel-Agency-Management-System/blob/Develop-1/images/book_flight_hotel.jpg)

* If the user wishes to add a rental car to their trip, then the user will be prompted to select a rental car service in which they wish to travel and for the number of days.
* Since the user chooses more than one type of booking, a 5% discount will be offered and that gets applied to the total fare of their booking. The client can view the total fare of the trip as well as a summary of their booking for flight and car.

![flight_car](https://github.com/imsarahkhan/Group_3_Travel-Agency-Management-System/blob/Develop-1/images/book_flight_car.jpg)
 
* If the user wishes to add both hotel accommodation and a rental car to their trip, then the user will be prompted to select the desired hotel and rental car service and also the number of days.  
* Since the user chooses all booking types, a 15% discount will be offered. The user can view the total fare of the trip as well as a summary of their booking for flight, hotel, and car.

![flight_hotel_car](https://github.com/imsarahkhan/Group_3_Travel-Agency-Management-System/blob/Develop-1/images/flight_hotel_car.jpg)

### View_Print trip

* This function allows the users to view/print the summary of the booking details using their booking ID. 

![view_trip](https://github.com/imsarahkhan/Group_3_Travel-Agency-Management-System/blob/Develop-1/images/view_print_tricket.jpg)

### Cancel trip

* This function allows the users to cancel their booked trip using their booking ID with any additional cancellation fee.

![cancel_trip](https://github.com/imsarahkhan/Group_3_Travel-Agency-Management-System/blob/Develop-1/images/cancel_trip.jpg)

### Logout

* The users can log out of the system at any point in time as they wish. 

![Logout](https://github.com/imsarahkhan/Group_3_Travel-Agency-Management-System/blob/Develop-1/images/logout.jpg)



