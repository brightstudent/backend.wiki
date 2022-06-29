# Application structure
My structure consists of assets and views. Assets contains all my css and javascript files including my images. Inside the view directory you can find two directories: views and partials. Pages contains all the html pages the user gets to see. Partials contains parts that are written in html and can be reused throughout the website using the templating engine (EJS).
![image](https://user-images.githubusercontent.com/70577787/176423114-434232d9-9fde-458d-bd52-1042a22f3bd2.png)


## Version 2
To make things even more structured I refined the application structure using the MVC model. 

### MVC Model
Model-view-controller (MVC) is a design pattern that divides complex application architecture into three pieces with distinct responsibilities: data model (model), data presentation (view), and application logic (controller). Separating these elements improves code readability and reusability. It also implies that modifications to the user interface, for example, have no direct impact on the data model and vice versa.

![server.js](https://user-images.githubusercontent.com/70577787/176423428-b73de8e9-6266-4291-a499-b732e9d48a07.png)

![Routes](https://user-images.githubusercontent.com/70577787/176423367-8b2916a9-0f27-4cb7-af21-eb712749a897.png)

![Controllers](https://user-images.githubusercontent.com/70577787/176423346-43175ac3-7b1e-44e8-83e6-7ddb6bc690f9.png)



