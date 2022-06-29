# Application structure
My structure consists of assets and views. Assets contains all my css and javascript files including my images. Inside the view directory you can find two directories: views and partials. Pages contains all the html pages the user gets to see. Partials contains parts that are written in html and can be reused throughout the website using the templating engine (EJS).

<img width="1119" alt="Schermafbeelding 2022-06-23 om 16 38 10" src="https://user-images.githubusercontent.com/70577787/175325878-301aeadd-f37f-4200-bee2-0ee3d029311a.png">

## Version 2
To make things even more structured I refined the application structure using the MVC model. 

### MVC Model
Model-view-controller (MVC) is a design pattern that divides complex application architecture into three pieces with distinct responsibilities: data model (model), data presentation (view), and application logic (controller). Separating these elements improves code readability and reusability. It also implies that modifications to the user interface, for example, have no direct impact on the data model and vice versa.

![server.js](https://user-images.githubusercontent.com/70577787/176421898-f98d8bd4-3cf8-4e23-a620-5472c2d75f84.png)
![routes/index.js](https://user-images.githubusercontent.com/70577787/176421937-578efec9-80fd-47eb-ba9f-55d44ecb00c6.png)
![controllers](https://user-images.githubusercontent.com/70577787/176422063-152e63c3-d7cc-4d42-8ff3-86312f31bf4a.png)



