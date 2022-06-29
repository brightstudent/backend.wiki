# Application structure
My structure consists of assets and views. Assets contains all my css and javascript files including my images. Inside the view directory you can find two directories: views and partials. Pages contains all the html pages the user gets to see. Partials contains parts that are written in html and can be reused throughout the website using the templating engine (EJS).

![Old structure](https://user-images.githubusercontent.com/70577787/176423114-434232d9-9fde-458d-bd52-1042a22f3bd2.png)

## New structure
To make things even more structured I refined the application structure using the MVC model. I also cleaned up the assets file by creating a separate directory for my JavaScript files.

![New structure](https://user-images.githubusercontent.com/70577787/176425049-ff8cad30-18f4-4b45-9820-c92df0308559.png)


### MVC Model
![MVC Model](https://user-images.githubusercontent.com/70577787/176437266-ea8a581c-1860-4c69-ac3e-15eb47e50686.png)


Model-view-controller (MVC) is a design pattern that divides complex application architecture into three pieces with distinct responsibilities: data model (model), data presentation (view), and application logic (controller). Separating these elements improves code readability and reusability. It also implies that modifications to the user interface, for example, have no direct impact on the data model and vice versa.


> * **Model:** Defines the representation of the information with which the application works. Raw data is given meaning by adding relationships between data and logic.
> * **View:** Information is displayed through the View. User interface elements will be defined in this section. The view does not do any processing on the displayed data (such as computations, checks, etc.).
> * **Controller:** The controller processes and responds to events, which are usually the result of user actions.

![server.js](https://user-images.githubusercontent.com/70577787/176423428-b73de8e9-6266-4291-a499-b732e9d48a07.png)

![Routes](https://user-images.githubusercontent.com/70577787/176423367-8b2916a9-0f27-4cb7-af21-eb712749a897.png)

![Controllers](https://user-images.githubusercontent.com/70577787/176423346-43175ac3-7b1e-44e8-83e6-7ddb6bc690f9.png)



