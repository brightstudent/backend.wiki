# Templating engines
Template engines are used to quickly develop web applications that are divided into multiple components. Templates also allow for the rapid display of server-side data that must be given to the application.
You might want to include components such as the body, navigation, footer, dashboard, and so on.

Template engines are mostly used for server-side applications that are run on only one server and are not built as APIs. The popular ones include Ejs, Jade, Pug, Mustache, HandlebarsJS, Jinja2, and Blade.

## How template engines function
When you use a template engine to create a server-side application, the template engine replaces variables in a template file with actual values and presents this value to the client. This means taking data from a database and applying it to a template.

### EJS 
**Pros**

EJS is a very fast templating engine, especially when compared to Handlebars, which is a bit slower. Another advantage is that EJS uses the same lexicon and logic as JavaScript, so if you understand JavaScript, you can jump right into EJS. As a result, EJS is also quite quick to learn if you're just getting started with a templating engine. EJS also has a slime foutafhandeling at his disposal. EJS specifies not only that there is a mistake, but also in which rule and what the possibility of the mistake is.

**Cons**

EJS can be difficult to read and understand, especially when the page becomes packed with characters like % = % >. This can make it difficult to work with at times. Furthermore, EJS lacks typical block capabilities, which allows you to use code fragments on other pages. This capability can be added using a library, however it is much easier if it comes standard with the templating engine.

### PUG
**Pros**

Because the elements are constructed using CSS selector syntax, Pug's syntax is highly clean and legible. Another advantage is that you can use Pug mixings. These are simple to read and make working with templates a breeze. Pug templates can be reused in Scala, PHP, Ruby, and Python in addition to JavaScript. Finally, Pug is one of the quickest templating engines, roughly equal to EJS and hence significantly faster than Handlebars.

**Cons**

The primary downside of Pug is that it is difficult to copy and paste something from the internet to see if it works and how it appears. Pug has its own syntax, therefore you must always convert anything you acquire from the internet to Pug before you can use it. This also means that Pug is prone to errors and that you must be extremely precise while writing the syntax.

**Source**
https://www.educative.io/edpresso/what-are-template-engines