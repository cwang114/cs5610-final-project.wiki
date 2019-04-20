_Thanks to my friend, Shipeng Chen and Peng Gan, for providing the creative idea of this project._
### The final project is a website called Chrysanthemum Air, a fake flight ticket booking website.
# General Introduction
Founded in 2003, Chrysanthemum Airlines is the leading carrier in China with extensive global network and award-winning service. It has hubs in Beijing, Chongqing, Lhasa, Shanghai, Shenyang, and Xiamen with more than 3,000 daily departures to over 400 destinations worldwide. Its fleet consists of 700+ mainline and regional aircrafts from Airbus, Boeing, Bombardier, and Embraer, including those operated by its affiliate Chrysanthemum Regional. Chrysanthemum has been a member of One World Alliance since 2013.
# Problem Statement
# Description of solution
# Domain Objects
* User
* Airport
* Flight
* Route
* Ticket
# Potential User
* The customer (buyer) who wants to search and book a flight.
* The Chrysanthemum Airlines faculty (seller, or admin) who is able to add flights, manage users and manage flight information.
# Goal of users
* The user can:
1. Log in, using email or a third party log in method.
2. Register.
3. Recover the username or the password if user forgets the log in information. (still working)
4. Search flights (still working)
5. Purchase a flight ticket (still working)
6. Obtain the information about the flight. (still working)
   * The Chrysanthemum Air
   * Membership information
   * Credit card information
   * Baggage information
   * etc.
* The admin can:
1. Manage user information
2. Manage flight information (still working)
3. Manage airport information
4. Manage ticket information (still working)
5. Manage static page information (still working)
# Relations between different users
* User should not be aware of the Admin or admin operations. Also, each user is an individual user, so one user should not be aware of other users.
* Admin should be able to access each user's information, except the password.
# Relations between users and objects
* User can search for different flights by entering the start, destination, departure time arrival time, etc.
* Admin can perform CRUD operations for user, flights, airports, etc.
# Relations between objects and objects
* A single flight contains the information of airports, i.e. the starting airport and destination airport.
* A route may contain one or more flights. 