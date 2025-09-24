# Model View Controller

### Model
 The central component of the pattern. Manages data, logic, and rules for an application.
A model type typically represents a table in the application's database.
The model is essential for keeping data organized, and ensures that tthe application's data behaves according to the defined rules.

> For an example I will use a student with the following data structure:
``` 
Student = 
{
    "name":"John",
    "RoleNumber":"1"
}
```
> Corresponding [Model Class](./model.java)

### View
> Displays the data from the <mark>Model</mark> to the user and sends user inputs to the <mark>Controller</mark>. Passive, does not directly interact with the <mark>Model</mark>.

### Controller
> The controller acts as a go between for the <mark>Model</mark> and the <mark>View</mark>. Handles user input, updates the <mark>Model</mark>, and updates the <mark>View</mark> appropriately. Containss application logic e.g. input validation, and data transformation. In some languages such as Rails, requests arriving at the on-server application from the client are sent to a "router", which maps the request to a specific method of a specific controller.

### Interaction
> In addition to dividing the application between the Model, View, and Controller, the MVC design Pattern defines the interactions between the three components:
>- The model is responsible for managing the data of the application, and receives user input from the controller
>- The view renders a presentation of the model in a particular format.
>- The controller responds to the user input and performs interactions on the data model objects. The controller receives input, optionally validates input, and then passes input to the model.
> 
>As is the case with other software patterns, MVC expresses the "core of the solution" to a problem while allowing it to be adapted for each system.