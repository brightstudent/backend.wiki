# Templating engines
Template engines are used to quickly develop web applications that are divided into multiple components. Templates also allow for the rapid display of server-side data that must be given to the application, for example product images, name, titel, description and prize.

You might want to include components such as the header, body, navigation, footer, dashboard, and so on.

Template engines are typically used for server-side programs that run on a single server and are not designed as APIs. Ejs, Jade, Pug, Mustache, HandlebarsJS, Jinja2, and Blade are among the most popular.

When you use a template engine to create a server-side application, the template engine replaces variables in a template file with actual values and presents this value to the client. This allows us to construct our application even faster because we are just creating a template for the information on the database to get presented in. This can result in a very clean document since you can utilize javascript loops like `forEach`. 

## EJS

EJS is one of the most popular template engines for JavaScript. One of the reasons to choose it is that EJS code looks like pure HTML.
It retains the syntax of HTML while allowing data interpolation, unlike Pug which uses a different syntax with indentation and spaces.
EJS files are saved with the .ejs file extension.

**EJS Syntax**
```EJS
<% restaurants.forEach(function(restaurant){ %>
  <article>
    <figure>
      <img src="<%= restaurant.pictures[0] %>" alt="">
    </figure>
    <section>
      <h2>
        <%= restaurant.name %>
      </h2>
      <span>
        <%= restaurant.location %>
      </span>
    </section>
  </article>
  <% }) %>
```


## PUG
**PUG Syntax**
```PUG
  ul
    li
      a(href='/') Home
    li
      a(href='/page-1') Page 1
    li
      a(href='/page-2') Page 2

  input.search(
    type='text'
    name='search'
    placeholder='Enter a search term...'
  )
```

## My choice
<img width="1340" alt="image" src="https://user-images.githubusercontent.com/70577787/176701873-89e4cdb9-564f-4b30-b62f-cdfc3f1a3a4e.png">
**Source:** [https://www.npmtrends.com/ejs-vs-handlebars-vs-pug](https://www.npmtrends.com/ejs-vs-handlebars-vs-pug)