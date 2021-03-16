The **NearbyCustomers** app is a simple console app that takes a file 'customers.txt' and outputs an 'output.txt' file with the names and user ids of customers which are located at a maximum of 100 km from a precise office location.

App structure:

* **Main entry point** to app - .exe file that triggers the entire functionality
* **Text Parser** - component responsible for parsing the input file and outputting all entries (assumes each entry is on a new line)
* **Translator **- component responsible for building a collection of Customer objects from a collection of strings (assumes entries are JSON formatted)
* **Calculator ** - component responsible for calculating the distance of a 
* **Office Manager** - component responsible for filtering out the customers which are located no more than a specific distance away from the provided office location
* **Text Writer** - component responsible for writing the output of the calculation to an 'output.txt' file with each entry being the name and user id of the customer
