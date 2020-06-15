
# Architecture
### Information presented by the following diagram is about how the análysi works:
* [Activity Diagram](#Activity-Diagram)
* [Sequence Diagram](#Sequence-Diagram)
* [State Diagram](#State-Diagram)
* [Use case Diagram](#Use-case-Diagram)
* [Deployment Diagram](#Deployment-Diagram)
* [Component Diagram](#Component-Diagram)


### Activity Diagram:
This the activity diagram showing how the primary activity of the web application is achieved.
![ActivityDiagram](https://user-images.githubusercontent.com/61417816/84647552-e16cfb80-af03-11ea-9dec-2782302fece3.png)
### Sequence Diagram:
The sequence diagram below is for a login system for the web application. It shows how the components of the software interacts with each other via different interfaces to form a functional login system. The user inputs his or her username and password in a login web page that is rendered by a web server, then the user clicks login. The user-data is then used to query the student table inside the MySQL server stored in a MySQL database. <br />
<br />
 If the a row with the data corresponding to the one supplied by the user exists in the student table a response indicating that it was found is sent to the web server, then the user is redirected to the Graph.html. If the user is not found in the database then a not found response is returned to the web server, and the user is requested to supply correct credentials.

![Sqnc Login](https://user-images.githubusercontent.com/61417816/84644289-44a85f00-aeff-11ea-91e5-cffe9638502e.png)

The sequence diagram below is for a registration system for the web application. It shows how the components of the software interacts with each other via different interfaces to form a functional registration system. The user inputs his or her registration required information in a registration web page that is rendered by a web server, then the user clicks sign up. The user-data is then used to verified by django authentication system and is compared to existing users' registration data in the student table inside the MySQL server, stored in a MySQL database.

If the no row with the data corresponding to the one supplied by the user exists in the student table a response indicating that it was successfully verified and acceptable is sent to the web server, then the user information is saved in the database, then the user is then redirected to the login page.<br /><br />
If the user is found or the user information is not acceptable  then a invalid response is returned to the web server, and an error message is displayed.
![Sqnc Registration](https://user-images.githubusercontent.com/61417816/84644296-470ab900-aeff-11ea-9d34-afaba28891c1.png)

 The sequence diagram below shows how the graphs are generated. It goes into detail on which part of the system interacts to achieve this objective.
![sequence diagram results](https://user-images.githubusercontent.com/61417816/84645030-4aeb0b00-af00-11ea-9564-fbc30c4ccdf4.png)



### State Diagram:
This is the state diagram illustrating  how the primary objective of the web application is achieved.
![State_Diagram](https://user-images.githubusercontent.com/61417816/84645785-6d315880-af01-11ea-8780-1d64d9b547ee.png)
### Use Case Diagram: <br />
The use case diagram below shows the available features available on the Análysi web application for a user.
![IMG_20200525_132916](https://user-images.githubusercontent.com/61417816/82810337-78f3a700-9e8e-11ea-8c28-f8f31bcb2071.png)
### Deployment Diagram:
This the deployment diagram of the web application. It consists of the following artifacts: web browser, Analysi web application, AJAX Engine and MySQL database. 

![Deployment Diagram](https://user-images.githubusercontent.com/61417816/84645312-a5846700-af00-11ea-80f8-eb14d1a1ffbd.png)

### Component Diagram:
The component diagram below shows how which components make up the Analysi software and how the interact with each other via the different interfaces. 

![ComponentDiagram](https://user-images.githubusercontent.com/61417816/84647358-9fdc5080-af03-11ea-85f2-885722d04519.png)


