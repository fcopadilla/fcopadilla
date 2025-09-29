# Table of Contents

1. [Lesson 174: Section Intro](#lesson-174-section-intro)
2. [Lesson 175: Recap: Server-Side vs. Client-Side Rendering](#lesson-175-recap-server-side-vs-client-side-rendering)
3. [Lesson 176: Setting Up Pug in Express](#lesson-176-setting-up-pug-in-express)
4. [Lesson 177: First Steps with Pug](#lesson-177-first-steps-with-pug)
5. [Lesson 178: Creating Our Base Template](#lesson-178-creating-our-base-template)
6. [Lesson 179: Including Files into Pug Templates](#lesson-179-including-files-into-pug-templates)
7. [Lesson 180: Extending Our Base Template with Blocks](#lesson-180-extending-our-base-template-with-blocks)
8. [Lesson 181: Setting Up the Project Structure](#lesson-181-setting-up-the-project-structure)
9. [Lesson 182: Building the Tour Overview - Part 1](#lesson-182-building-the-tour-overview---part-1)
10. [Lesson 183: Building the Tour Overview - Part 2](#lesson-183-building-the-tour-overview---part-2)
11. [Lesson 184: Building the Tour Page - Part 1](#lesson-184-building-the-tour-page---part-1)
12. [Lesson 185: Building the Tour Page - Part 2](#lesson-185-building-the-tour-page---part-2)
13. [Lesson 186: Including a Map with Mapbox - Part 1](#lesson-186-including-a-map-with-mapbox---part-1)
14. [Lesson 187: Including a Map with Mapbox - Part 2](#lesson-187-including-a-map-with-mapbox---part-2)
15. [Lesson 188: Building the Login Screen](#lesson-188-building-the-login-screen)
16. [Lesson 189: Logging in Users with Our API - Part 1](#lesson-189-logging-in-users-with-our-api---part-1)
17. [Lesson 190: Logging in Users with Our API - Part 2](#lesson-190-logging-in-users-with-our-api---part-2)
18. [Lesson 191: Logging in Users with Our API - Part 3](#lesson-191-logging-in-users-with-our-api---part-3)
19. [Lesson 192: Logging out Users](#lesson-192-logging-out-users)
20. [Lesson 193: Rendering Error Pages](#lesson-193-rendering-error-pages)
21. [Lesson 194: Building the User Account Page](#lesson-194-building-the-user-account-page)
22. [Lesson 195: Updating User Data](#lesson-195-updating-user-data)
23. [Lesson 196: Updating User Data with Our API](#lesson-196-updating-user-data-with-our-api)
24. [Lesson 197: Updating User Password with Our API](#lesson-197-updating-user-password-with-our-api)

# Lesson 174: Section Intro

Up until this point we have been buiilding our API, which can be consumed by a web client in order to build a web site or a native application. Now we are going to use this API to build a server-side rendered website. This is quite easy to do because we have already done the preparation work before, like building a working authentication system, modelling our data, and more.

We will use a UI built out of HTML and CSS, and not just JSON data.

# Lesson 175: Recap: Server-Side vs. Client-Side Rendering

In Client-Side rendering the actual building of the website happens on the client side. For that we need a data source which is usually an API that sends data to the client as requested.

The main aspect of Server-Side rendering is building the actual HTML. Basically, because it is where all our data will be stored. For doing that we use **templates**, which have placeholders where we will inject our data as necessary. Whenever there is a request, let's say for the "Home" page, we then get all the necessary data from the database, inject it to a template which will then output HTML and finally send this HTML along with CSS, Javascript and image files to the client. We can still use the API for some of the things on the frontend.

# Lesson 176: Setting Up Pug in Express

Let's start by setting up our templating engine in Express, which will then allow us to then render out websites using simple templates. We are going to use **Pug** as the templating engine for this project. Pug is the most common templating engine used with Express.

First we need to install Pug using NPM:

```shell
npm i pug
```

Once installed, our next step is to actually tell Express which templating engine we are going to use. We do so in the "app.js" file, by adding:

```javascript
// DEFINE THE TEMPLATING ENGINE:
app.set('view engine', 'pug');
```

Now we also need to define where the views are located in our file system (Pug templates are also called "views" in Express, because these templates are the views in the MVC architecture). We already have the "models" and "controllers" folders, and we also need to create the "views" folder. With that, we have the three components of the MVC architecture.

Once our "views" folder is created, we can set it in "app.js" using `app.set('views', path)`, where "path" is the path to the "views" folder. The path we should provide here is always relative to the directory where we launch the Node application. That is usually the root project folder, but it might not be and so we need to use the `__dirmane` variable. We can do that together with a trick we can use with Node, which is using the **path** module. The `path` module is a buil-in NodeJS module that is used to manipulate paths. We need to import it to "app.js" first:

```javascript
const path = require('path');
const express = require('express');
const morgan = require('morgan');
const rateLimit = require('express-rate-limit');
const helmet = require('helmet');
const mongoSanitize = require('express-mongo-sanitize');
const xss = require('xss-clean');
const hpp = require('hpp');
```

With this, we can build the path to the "views folder as `path.join(__dirname, 'views')`:

```javascript
// DEFINE THE TEMPLATING ENGINE:
app.set('view engine', 'pug');
app.set('views', path.join(__dirname, 'views'));
```

This will create the relative path to the "views" folder behind the scenes.

We can do the exact thing in the middleware for serving the static files, also in "app.js":

```javascript
// Serving static files:
// app.use(express.static(`${__dirname}/public`));
app.use(express.static(path.join(__dirname, 'public')));
```

Now that we have set up our Pug engine, we can create our first template. For this, we can create the file named "base.pug" in the "views" folder. In it, we will create a sigle "h1" element, with the name of some tour as an example.

```pug
h1 The Park Camper
```

Pug will translate this into HTML, generating something like:

```html
<h1>The Park Camper</h1>
```

Now we can create a route from where we can access this template. We can do it right before the API routes. For that, we use `app.get()`:

```javascript
// ROUTES:
// Webpage routes:
app.get();

// API routes:
app.use('/api/v1/tours', tourRouter);
app.use('/api/v1/users', userRouter);
app.use('/api/v1/reviews', reviewRouter);
```

Then, we can specify the root of our website as the route. We also need a handler function. To render our webpage we use the "response" object, still set the status to "200" but then, instead of using `json()`, we need to use `render()`. `render()` will then render the specified template, in this case "base":

```javascript
// ROUTES:
// Webpage routes:
app.get('/', (req, res) => {
  res.status(200).render('base');
});

// API routes:
app.use('/api/v1/tours', tourRouter);
app.use('/api/v1/users', userRouter);
app.use('/api/v1/reviews', reviewRouter);
```

We can test this now, searching for "http://127.0.0.1/3000" in our browser. We will be able to see a webpage with the h1 header we defined before. If we inspect it, we will see there is the single h1 element, without any styling:

```html
<html>
  <head></head>
  <body>
    <h1>The Park Camper</h1>
  </body>
</html>
```

This is now a dynamically rendered webpage based on oun "base.pug" template.

# Lesson 177: First Steps with Pug

In essence, Pug is a whitespace sensitive syntax for writing HTML. All we use to write HTML elements is their name and indentation in our code.

We can start by creating a very simple HTML structure in our "base.pug" template. HTML usually starts with the `!DOCTYPE html`, and then we need to follow with the first element in the hierarchy, which is the `html` tag:

```pug
doctype html
html
```

Inside that, there is usually a `head` element. In Pug we need to add indentation in order to specify that one element is inside another one:

```pug
doctype html
html
    head
```

Inside of the `head` element we can create the `title`, adding yet another indentation:

```pug
doctype html
html
    head
        title Natours
```

Now we also want to create a `body` element. The body should be at the same indentation level as the `head` (as a child of the `html` element). In there, we want to include the `h1` and a paragraph, for which we will use a `p` element:

```pug
doctype html
html
    head
        title Natours

    body
        h1 The Park Camper
        p This is just some text
```

Next up we can add a CSS file, and also the favicon to be displayed on the tab. Those should be added to the `head` element.

For the CSS stylesheet, in normal HTML we would do something like `<link rel="stylesheet" href="css/style.css" />`, where `rel` and `href` are attributes. With Pug we can add a `link` element, and then add the attributes in parenthesis, and replacing the double quotes by single quotes:

```pug
doctype html
html
    head
        title Natours
        link(rel='stylesheet' href='css/style.css')

    body
        h1 The Park Camper
        p This is just some text
```

> [!NOTE]  
> We can also use regular HTML in Pug.

We can do the same for the favicon, which is in the "img" folder:

```pug
doctype html
html
    head
        title Natours
        link(rel='stylesheet' href='css/style.css')
        link(rel='shortcut icon' type='image/png' href='img/favicon.png')

    body
        h1 The Park Camper
        p This is just some text
```

The CSS and favicon are loaded automatically from the "css" and "img" folders. Each one of these assets triggers its own HTTP request. Although we do not a have a dedicated route handler for them, they are routes, because we are getting requests to those URLs. This works because of the middleware we defined for serving static files:

```javascript
// Serving static files:
app.use(express.static(path.join(__dirname, 'public')));
```

By using `express.static()` we defined that all the static assets will always be served from the "public" folder. So we just need to specify the relative route to it.

Another thing we can do in Pug besides creating **elements** and **attributes** is to add **variables**. With variables, we can pass data into a template.

For that, we need to pass in an object to the `render()` function in the route, and add the data there. the data we add here will be available in the template.

```javascript
// Webpage routes:
app.get('/', (req, res) => {
  res.status(200).render('base', {
    tour: 'The Forest Hiker',
    user: 'Jonas',
  });
});
```

These variables we pass in are called "locals" in the Pug file. There, we can now put the tour name into an `h1` element. the simplest way to do this is to use the "equal" syntax, like this: `h1= tour`:

```pug
doctype html
html
    head
        title Natours
        link(rel='stylesheet' href='css/style.css')
        link(rel='shortcut icon' type='image/png' href='img/favicon.png')

    body
        h1= tour
        // h1 The Park Camper
        p This is just some text
```

In Pug we can create two types of comments:

- The simplest one is using "//" like in Javascript. this is going to create a comment that is visible in the HTML.
- If we add a dash, like "//-", then we will get a comment in Pug that will not be visible in the output HTML.

```pug
doctype html
html
    head
        title Natours
        link(rel='stylesheet' href='css/style.css')
        link(rel='shortcut icon' type='image/png' href='img/favicon.png')

    body
        h1= tour
        //- h1 The Park Camper
        p This is just some text
```

This code we have put here `h1= tour`, is called "**buffered code**". And we can also write Javascript here:

```pug
doctype html
html
    head
        title Natours
        link(rel='stylesheet' href='css/style.css')
        link(rel='shortcut icon' type='image/png' href='img/favicon.png')

    body
        h1= tour
        h2= user.toUpperCase()
        //- h1 The Park Camper
        p This is just some text
```

This will generate the following HTML code:

```html
<html>
  <head>
    <title>Natours</title>
    <link rel="stylesheet" href="css/style.css" />
    <link rel="shortcut icon" type="image/png" href="img/favicon.png" />
  </head>
  <body>
    <h1>The Forest Hiker</h1>
    <h2>JONAS</h2>
    <p>This is just some text</p>
  </body>
</html>
```

We can also have "**unbuffered code**". This is code that is not going to add anything to the output. We start the line writing a dash, and then we can start writing Javascript code, for example defining a variable. the buffered code that comes after this will get access to that variable:

```pug
doctype html
html
    head
        title Natours
        link(rel='stylesheet' href='css/style.css')
        link(rel='shortcut icon' type='image/png' href='img/favicon.png')

    body
        h1= tour
        h2= user.toUpperCase()
        //- h1 The Park Camper

        - const x = 9
        h2= 2 * x

        p This is just some text
```

This will generate the following output HTML:

```html
<html>
  <head>
    <title>Natours</title>
    <link rel="stylesheet" href="css/style.css" />
    <link rel="shortcut icon" type="image/png" href="img/favicon.png" />
  </head>
  <body>
    <h1>The Forest Hiker</h1>
    <h2>JONAS</h2>
    <h2>18</h2>
    <p>This is just some text</p>
  </body>
</html>
```

There is a third way of writing code, which is called "**interpolation**". Interpolation looks a litle like Es6 way of template strings, but using "#" instead of "$":

```pug
doctype html
html
    head
        title Natours | #{tour}
        link(rel='stylesheet' href='css/style.css')
        link(rel='shortcut icon' type='image/png' href='img/favicon.png')

    body
        h1= tour
        h2= user.toUpperCase()
        //- h1 The Park Camper

        - const x = 9
        h2= 2 * x

        p This is just some text
```

Here we cannot use the "equal syntax" because we are mixing variables with text. The HTML output will look like this:

```html
<html>
  <head>
    <title>Natours | The Forest Hiker</title>
    <link rel="stylesheet" href="css/style.css" />
    <link rel="shortcut icon" type="image/png" href="img/favicon.png" />
  </head>
  <body>
    <h1>The Forest Hiker</h1>
    <h2>JONAS</h2>
    <h2>18</h2>
    <p>This is just some text</p>
  </body>
</html>
```

# Lesson 178: Creating Our Base Template

The base template is the template upon all other templates will be based. In order to build our base template, we will convert a regular HTML file already available on the starteer files, to a Pug template.

We will create a layout consisting on a header, a blank body and a footer. the content will be added dinamically on a later stage.

We will start by getting rid of the content we currently have on our "base.pug" file:

```pug
doctype html
html
    head
        title Natours | #{tour}
        link(rel='stylesheet' href='css/style.css')
        link(rel='shortcut icon' type='image/png' href='img/favicon.png')

    body
```

Now we will open the "overview.html" file in order to convert it to Pug. We can start by the `head` element:

```pug
doctype html
html
    head
        meta(charset='UTF-8')
        meta(name='viewport' content='width=device-width, initial-scale=1.0')
        link(rel='stylesheet' href='css/style.css')
        link(rel='shortcut icon' type='image/png' href='img/favicon.png')
        link(rel='stylesheet' href='https://fonts.googleapis.com/css?family=Lato:300,300i,700')
        title Natours | Exciting tours for adventurous people

    body
```

Now we can take a look at our header. We have a `header` element with the class of "header". We can specify classes in Pug by adding a "." followed by the class name:

```pug
doctype html
html
    head
        meta(charset='UTF-8')
        meta(name='viewport' content='width=device-width, initial-scale=1.0')
        link(rel='stylesheet' href='css/style.css')
        link(rel='shortcut icon' type='image/png' href='img/favicon.png')
        link(rel='stylesheet' href='https://fonts.googleapis.com/css?family=Lato:300,300i,700')
        title Natours | Exciting tours for adventurous people

    body
        // HEADER
        //- This is the header of the page. It contains the logo and the navigation bar.
        //- The header is fixed to the top of the page and is always visible.
        //- The header contains the logo, the navigation bar, and the search bar
        header.header
```

In there we have a `nav` element with two classes defined, "nav" and "nav--tours" (we are using the "BEM architecture", where "nav2 is the block and "tours" is the modifier):

```pug
html
    head
        meta(charset='UTF-8')
        meta(name='viewport' content='width=device-width, initial-scale=1.0')
        link(rel='stylesheet' href='css/style.css')
        link(rel='shortcut icon' type='image/png' href='img/favicon.png')
        link(rel='stylesheet' href='https://fonts.googleapis.com/css?family=Lato:300,300i,700')
        title Natours | Exciting tours for adventurous people

    body
        // HEADER
        //- This is the header of the page. It contains the logo and the navigation bar.
        //- The header is fixed to the top of the page and is always visible.
        //- The header contains the logo, the navigation bar, and the search bar
        header.header
            nav.nav.nav--tours
```

Inside of the navigation we have a `link` element, whith the class "nav\_\_el" (where "el" is an element inside the block, also follwing the BEM architecture). It has a reference to "#", and the content, which is "All tours":

```pug
doctype html
html
    head
        meta(charset='UTF-8')
        meta(name='viewport' content='width=device-width, initial-scale=1.0')
        link(rel='stylesheet' href='css/style.css')
        link(rel='shortcut icon' type='image/png' href='img/favicon.png')
        link(rel='stylesheet' href='https://fonts.googleapis.com/css?family=Lato:300,300i,700')
        title Natours | Exciting tours for adventurous people

    body
        // HEADER
        //- This is the header of the page. It contains the logo and the navigation bar.
        //- The header is fixed to the top of the page and is always visible.
        //- The header contains the logo, the navigation bar, and the search bar
        header.header
            nav.nav.nav--tours
            a.nav__el(href='#') All tours
```

Next up we have the header logo, at the same indentation level as the `nav` element. this is modelled as a `div` element containing the image in it. In Pug it is not necessary to specify the `div` label. We can go directly with the class name:

```pug
doctype html
html
    head
        meta(charset='UTF-8')
        meta(name='viewport' content='width=device-width, initial-scale=1.0')
        link(rel='stylesheet' href='css/style.css')
        link(rel='shortcut icon' type='image/png' href='img/favicon.png')
        link(rel='stylesheet' href='https://fonts.googleapis.com/css?family=Lato:300,300i,700')
        title Natours | Exciting tours for adventurous people

    body
        // HEADER
        //- This is the header of the page. It contains the logo and the navigation bar.
        //- The header is fixed to the top of the page and is always visible.
        //- The header contains the logo, the navigation bar, and the search bar
        header.header
            nav.nav.nav--tours
                a.nav__el(href='#') All tours
            .header__logo
                img(src='img/logo-white.png' alt='Natours logo')
```

Next up we have a second navigation, at the same level of indentation as the first one and the logo. This `nav` elements has the classes "nav" and "nav--user". In there, we have a link to "My bookings" and another link containing the user picture and name:

```pug
doctype html
html
    head
        meta(charset='UTF-8')
        meta(name='viewport' content='width=device-width, initial-scale=1.0')
        link(rel='stylesheet' href='css/style.css')
        link(rel='shortcut icon' type='image/png' href='img/favicon.png')
        link(rel='stylesheet' href='https://fonts.googleapis.com/css?family=Lato:300,300i,700')
        title Natours | Exciting tours for adventurous people

    body
        // HEADER
        //- This is the header of the page. It contains the logo and the navigation bar.
        //- The header is fixed to the top of the page and is always visible.
        //- The header contains the logo, the navigation bar, and the search bar
        header.header
            nav.nav.nav--tours
                a.nav__el(href='#') All tours
            .header__logo
                img(src='img/logo-white.png' alt='Natours logo')
            nav.nav-nav--user
                a.nav__el(href='#') My bookings
                a.nav__el(href='#')
                    img(src='img/user.jpg' alt='User photo' class='nav__user-img')
                    span Jonas
```

The last part of the header are the login or sign up buttons. They will be available depending on if there is a logged in user or not. So we will add them and then comment out what we don't need:

```pug
doctype html
html
    head
        meta(charset='UTF-8')
        meta(name='viewport' content='width=device-width, initial-scale=1.0')
        link(rel='stylesheet' href='css/style.css')
        link(rel='shortcut icon' type='image/png' href='img/favicon.png')
        link(rel='stylesheet' href='https://fonts.googleapis.com/css?family=Lato:300,300i,700')
        title Natours | Exciting tours for adventurous people

    body
        // HEADER
        //- This is the header of the page. It contains the logo and the navigation bar.
        //- The header is fixed to the top of the page and is always visible.
        //- The header contains the logo, the navigation bar, and the search bar
        header.header
            nav.nav.nav--tours
                a.nav__el(href='#') All tours
            .header__logo
                img(src='img/logo-white.png' alt='Natours logo')
            nav.nav-nav--user
                //- a.nav__el(href='#') My bookings
                //- a.nav__el(href='#')
                //-     img(src='img/user.jpg' alt='User photo' class='nav__user-img')
                //-     span Jonas
                button.nav__el Log in
                button.nav__el.nav__el--cta Sign up
```

Next up we have the content. For now, we will only add a `section` element with the class of "overview". In there, we can simply add an `h1` element with the name of the tour that comes in as a variable:

```pug
doctype html
html
    head
        meta(charset='UTF-8')
        meta(name='viewport' content='width=device-width, initial-scale=1.0')
        link(rel='stylesheet' href='css/style.css')
        link(rel='shortcut icon' type='image/png' href='img/favicon.png')
        link(rel='stylesheet' href='https://fonts.googleapis.com/css?family=Lato:300,300i,700')
        title Natours | Exciting tours for adventurous people

    body
        // HEADER
        //- This is the header of the page. It contains the logo and the navigation bar.
        //- The header is fixed to the top of the page and is always visible.
        //- The header contains the logo, the navigation bar, and the search bar
        header.header
            nav.nav.nav--tours
                a.nav__el(href='#') All tours
            .header__logo
                img(src='img/logo-white.png' alt='Natours logo')
            nav.nav-nav--user
                //- a.nav__el(href='#') My bookings
                //- a.nav__el(href='#')
                //-     img(src='img/user.jpg' alt='User photo' class='nav__user-img')
                //-     span Jonas
                button.nav__el Log in
                button.nav__el.nav__el--cta Sign up

        // CONTENT
        //- This is the main content of the page. It contains the main heading, the subheading, and the call to action button.
        section.overview
            h1= tour
```

All we are missing now is the footer at the bottom the page. We have a `footer` element with the class of "footer", in which we have a `div`element with the class of "footer\_\_logo", with an image in it. We also have the footer navigation, modelled as an unordered list (`ul` element), with some `li` elements inside which have links in them:

```pug
doctype html
html
    head
        meta(charset='UTF-8')
        meta(name='viewport' content='width=device-width, initial-scale=1.0')
        link(rel='stylesheet' href='css/style.css')
        link(rel='shortcut icon' type='image/png' href='img/favicon.png')
        link(rel='stylesheet' href='https://fonts.googleapis.com/css?family=Lato:300,300i,700')
        title Natours | Exciting tours for adventurous people

    body
        // HEADER
        //- This is the header of the page. It contains the logo and the navigation bar.
        //- The header is fixed to the top of the page and is always visible.
        //- The header contains the logo, the navigation bar, and the search bar
        header.header
            nav.nav.nav--tours
                a.nav__el(href='#') All tours
            .header__logo
                img(src='img/logo-white.png' alt='Natours logo')
            nav.nav-nav--user
                //- a.nav__el(href='#') My bookings
                //- a.nav__el(href='#')
                //-     img(src='img/user.jpg' alt='User photo' class='nav__user-img')
                //-     span Jonas
                button.nav__el Log in
                button.nav__el.nav__el--cta Sign up

        // CONTENT
        //- This is the main content of the page. It contains the main heading, the subheading, and the call to action button.
        section.overview
            h1= tour

        // FOOTER
        //- This is the footer of the page. It contains the copyright information and the links to the social media pages.
        footer.footer
            .footer__logo
                img(src='img/logo-green.png' alt='Natours logo')
            ul.footer__nav
                li
                    a(href='#') About us
                li
                    a(href='#') Download apps
                li
                    a(href='#') Become a guide
                li
                    a(href='#') Careers
                li
                    a(href='#') About us
                li
                    a(href='#') Contact
```

Having the extra lines just for the `li` elements is not ideal, so we can put the `li` element and links in just one line per each pair, dding a semi-colon between them: `li: a(href='#') About us`.

As the last element, we have a `p` element, with tha class of "footer\_\_copyright", containing the copyright info:

```pug
doctype html
html
    head
        meta(charset='UTF-8')
        meta(name='viewport' content='width=device-width, initial-scale=1.0')
        link(rel='stylesheet' href='css/style.css')
        link(rel='shortcut icon' type='image/png' href='img/favicon.png')
        link(rel='stylesheet' href='https://fonts.googleapis.com/css?family=Lato:300,300i,700')
        title Natours | Exciting tours for adventurous people

    body
        // HEADER
        //- This is the header of the page. It contains the logo and the navigation bar.
        //- The header is fixed to the top of the page and is always visible.
        //- The header contains the logo, the navigation bar, and the search bar
        header.header
            nav.nav.nav--tours
                a.nav__el(href='#') All tours
            .header__logo
                img(src='img/logo-white.png' alt='Natours logo')
            nav.nav-nav--user
                //- a.nav__el(href='#') My bookings
                //- a.nav__el(href='#')
                //-     img(src='img/user.jpg' alt='User photo' class='nav__user-img')
                //-     span Jonas
                button.nav__el Log in
                button.nav__el.nav__el--cta Sign up

        // CONTENT
        //- This is the main content of the page. It contains the main heading, the subheading, and the call to action button.
        section.overview
            h1= tour

        // FOOTER
        //- This is the footer of the page. It contains the copyright information and the links to the social media pages.
        footer.footer
            .footer__logo
                img(src='img/logo-green.png' alt='Natours logo')
            ul.footer__nav
                li: a(href='#') About us
                li: a(href='#') Download apps
                li: a(href='#') Become a guide
                li: a(href='#') Careers
                li: a(href='#') About us
                li: a(href='#') Contact
            p.footer__copyright &copy; by Jonas Schmedtmann. All rights reserved.
```

# Lesson 179: Including Files into Pug Templates

We want to add one template into another template. Let's say that we wanted to keep our base template very clean, without any content in it. For example, we can put all the "header" and "footer" content on independent files and then include them in "base.pug".

So we can create the "\_header.pug" file in the "views" folder (following the Sass naming conventions). We can then paste the "header" part in it:

```pug
header.header
            nav.nav.nav--tours
                a.nav__el(href='#') All tours
            .header__logo
                img(src='img/logo-white.png' alt='Natours logo')
            nav.nav-nav--user
                //- a.nav__el(href='#') My bookings
                //- a.nav__el(href='#')
                //-     img(src='img/user.jpg' alt='User photo' class='nav__user-img')
                //-     span Jonas
                button.nav__el Log in
                button.nav__el.nav__el--cta Sign up
```

Now we have to fix the indentation. We can do that manually or use a VS Code extension thsat does this work for us: "Pug beautify". Once it is installed, we can select all the code, and create a new VS Code command, using Cmd + Shift + P, and texting "pug" in the form that is opened. This will automatically beautify the selected pug code after hitting "Enter":

```pug
header.header
    nav.nav.nav--tours
        a.nav__el(href='#') All tours
    .header__logo
        img(src='img/logo-white.png' alt='Natours logo')
    nav.nav-nav--user
        //- a.nav__el(href='#') My bookings
        //- a.nav__el(href='#')
        //-     img(src='img/user.jpg' alt='User photo' class='nav__user-img')
        //-     span Jonas
        button.nav__el Log in
        button.nav__el.nav__el--cta Sign up
```

Then we can go back to "base.pug" and add `include _header` wherever we want to include the code in "\_header.pug". We can do the same for the footer:

```pug
doctype html
html
    head
        meta(charset='UTF-8')
        meta(name='viewport' content='width=device-width, initial-scale=1.0')
        link(rel='stylesheet' href='css/style.css')
        link(rel='shortcut icon' type='image/png' href='img/favicon.png')
        link(rel='stylesheet' href='https://fonts.googleapis.com/css?family=Lato:300,300i,700')
        title Natours | Exciting tours for adventurous people

    body
        // HEADER
        //- This is the header of the page. It contains the logo and the navigation bar.
        //- The header is fixed to the top of the page and is always visible.
        //- The header contains the logo, the navigation bar, and the search bar
        include _header

        // CONTENT
        //- This is the main content of the page. It contains the main heading, the subheading, and the call to action button.
        section.overview
            h1= tour

        // FOOTER
        //- This is the footer of the page. It contains the copyright information and the links to the social media pages.
        include _footer
```

If we reload the page, we will see that all keeps working the same.

# Lesson 180: Extending Our Base Template with Blocks

One of the most important (and also most complex) features of Pug are the **Extends**. With extends we will beable to use the same base layout for every single page that we want to render.

Right now we have our base template kind of finished, including our header and footer. We can now start filling out its content. Of course, we want to load different content for different pages. to start, we want to have an "overview" page with all the tours, and then a page with all the tour details for one specific tour.

We can implement the routes for both of these pages, in the "app.js" file. For the "Overview" page, we want to render a template called "overview", that we will need to create ("overview.pug"). We will also need to pass in some data, such as the title of the page, which will be "All Tours". Fot the "Tour" page we will render a template called "tour" (we need to create a template called "tour.pug" for that). We can specify "The Forest Hiker" as the title for the moment:

```javascript
// ROUTES:
// Webpage routes:
app.get('/', (req, res) => {
  res.status(200).render('base', {
    tour: 'The Forest Hiker',
    user: 'Jonas',
  });
});

app.get('/overview', (req, res) => {
  res.status(200).render('overview', {
    title: 'All Tours',
  });
});

app.get('/tour', (req, res) => {
  res.status(200).render('tour', {
    title: 'The Forest Hiker',
  });
});
```

In these new templates we only want to include the content for those specific pages, without any footer or header. The plan is to include just the content, and then inject it into the "base" template, which we can call the **parent template**. This process is then called **extending**: whenever the "overview" template is rendered, we then take the "base" template and fill it up with the content of this file and so we extend it.

For this, we first add a **block** in the "base" template, which we can call "content". Inside this block we can also have some content, an `h1` for instance, but this content will be later overwritten:

```pug
doctype html
html
    head
        meta(charset='UTF-8')
        meta(name='viewport' content='width=device-width, initial-scale=1.0')
        link(rel='stylesheet' href='css/style.css')
        link(rel='shortcut icon' type='image/png' href='img/favicon.png')
        link(rel='stylesheet' href='https://fonts.googleapis.com/css?family=Lato:300,300i,700')
        title Natours | Exciting tours for adventurous people

    body
        // HEADER
        //- This is the header of the page. It contains the logo and the navigation bar.
        //- The header is fixed to the top of the page and is always visible.
        //- The header contains the logo, the navigation bar, and the search bar
        include _header

        // CONTENT
        //- This is the main content of the page. It contains the main heading, the subheading, and the call to action button.
        block content
            h1 This is a placeholder heading

        // FOOTER
        //- This is the footer of the page. It contains the copyright information and the links to the social media pages.
        include _footer
```

Then we can go to our "overview" template and specify that we want to extend our "base" template, adding `extends base`. We must also define the block we are going to replace, creating a block with the same name. In there, we can re-define the content we want to display:

```pug
extends base

block content
    h1 This is the tour overview
```

One file can only extend one other file, but we can have different blocks in each of the files. We could have a block for the `head` for instance, and then extend the "base" template in the "header" template.

We can do the same in the "tour" template:

```pug
extends base

block content
    h1 This is the tour detail page
```

In summary:

- We want to use our "base" template as our starting point, as a skeleton that has all the HTML stuff like the `head` and also the `header` and the `footer` in its `body`, but not the specific content for each page.
- Then, in all of the rest of the templates we only have the content for that page itself. We can do that because we can inject all of their code into the parent "base" template by using `extends`.
- This is basically the opposite of `include`, where the "base" template included two child templates ("\_header" and "\_footer"). With `include`, the parent includes its children templates, whereas in `extends`, the children extend the parent template. All the code in parent template that is not included in the "content" block is added to the content in the child templates. That allows us to use the "overview" and "tour" templates in the routes instead of using "base", but still using all the HTML in it.

When we extend the "base" template, it still has access to the locals (the variables we pass into the templates). So we could use the "title" parameter we are passing in to display it as the page title. And we can do that in the "base" template. we can use **interpolation** for that:

```pug
doctype html
html
    head
        meta(charset='UTF-8')
        meta(name='viewport' content='width=device-width, initial-scale=1.0')
        link(rel='stylesheet' href='css/style.css')
        link(rel='shortcut icon' type='image/png' href='img/favicon.png')
        link(rel='stylesheet' href='https://fonts.googleapis.com/css?family=Lato:300,300i,700')
        title Natours | #{title}

    body
        // HEADER
        //- This is the header of the page. It contains the logo and the navigation bar.
        //- The header is fixed to the top of the page and is always visible.
        //- The header contains the logo, the navigation bar, and the search bar
        include _header

        // CONTENT
        //- This is the main content of the page. It contains the main heading, the subheading, and the call to action button.
        block content
            h1 This is a placeholder heading

        // FOOTER
        //- This is the footer of the page. It contains the copyright information and the links to the social media pages.
        include _footer
```

# Lesson 181: Setting Up the Project Structure

Now we are going to refactor our code, so it fits better into the MVC architecture. Same as we did for the API resources, we are going to build a router and a controller for the views.

For the routes we are going to create the "viewRoutes.js" file in the "routes" folder. Then, in there, we will start by requiring Express:

```javascript
const express = require('express');
```

This one will work exactly the same way as the rest of the routers: we need to create a router and then by the end we export it:

```javascript
const express = require('express');
const { router } = require('../app');

const router = express.Router();

module.exports = router;
```

Now we can actually grab the routes we already created in the "app.js" file and paste them here. Of course we will need to replace "app" by "router":

```javascript
const express = require('express');

const router = express.Router();

// CREATE THE ROUTER:
const router = express.Router();

// ROUTES FOR THE VIEW PAGES:
// Root page:
router.get('/', (req, res) => {
  res.status(200).render('base', {
    tour: 'The Forest Hiker',
    user: 'Jonas',
  });
});

// Overview page:
router.get('/overview', (req, res) => {
  res.status(200).render('overview', {
    title: 'All Tours',
  });
});

// Tour details page:
router.get('/tour', (req, res) => {
  res.status(200).render('tour', {
    title: 'The Forest Hiker',
  });
});

// EXPORT THE ROUTER:
module.exports = router;
```

> [!NOTE]  
> For the webpage views we will only use the `GET` method.

Next up we need to mount this router to our application, in the "app.js" file. We start by requiring the "viewRouter" there:

```javascript
const path = require('path');
const express = require('express');
const morgan = require('morgan');
const rateLimit = require('express-rate-limit');
const helmet = require('helmet');
const mongoSanitize = require('express-mongo-sanitize');
const xss = require('xss-clean');
const hpp = require('hpp');

const AppError = require('./utils/appError');
const globalErrorHandler = require('./controllers/errorController');
const tourRouter = require('./routes/tourRoutes');
const userRouter = require('./routes/userRoutes');
const reviewRouter = require('./routes/reviewRoutes');
const viewRouter = require('./routes/viewRoutes');
```

And then we can mount the router aloong with the rest (we will do that in the first position). The difference with the other is that this router is mounted on the root URL (`/`):

```javascript
// ROUTES:
// API routes:
app.use('/', viewRouter); // View routes
app.use('/api/v1/tours', tourRouter); // Tours API routes
app.use('/api/v1/users', userRouter); // Users API routes
app.use('/api/v1/reviews', reviewRouter); // Reviews API routes
```

As the last step, we will export the callback functions defined in the "viewRouter.js" to a controller. For that we will create a "viewController.js" file in the "controllers" folder. And then create the new controller functions there, pasting the existing code:

```javascript
// Get the Overview page:
exports.getOverview = (req, res) => {
  res.status(200).render('overview', {
    title: 'All Tours',
  });
};

// Get the Tour details page:
exports.getTour = (req, res) => {
  res.status(200).render('tour', {
    title: 'The Forest Hiker',
  });
};
```

Now, we need to import the "viewController.js" file into the "viewRoutes.js" file, and call the controller functions from the routes.

We can delete the "root" page, which was just for testing purposes. Now, we do not want to have a page called "overview", but we want to get the overview just as we open the page, so this one will be our new "root" page:

```javascript
const express = require('express');
const viewController = require('../controllers/viewController');

// CREATE THE ROUTER:
const router = express.Router();

// ROUTES FOR THE VIEW PAGES:
router.get('/', viewController.getOverview); // Overview page
router.get('/tour', viewController.getTour); // Tour details page

// EXPORT THE ROUTER:
module.exports = router;
```

# Lesson 182: Building the Tour Overview - Part 1

The controller in charge of rendering the "overview" page is `getOverview()`. So we are going to move to the "viewController.js" file and outline the steps we are going to take inside the `getOverview()` function.

- The first thing we are going to do is to get all the tour data from our "Tour" collection.
- Second, we are going to build the template
- Render the template using the data from step 1

```javascript
// Get the Overview page:
exports.getOverview = (req, res) => {
  // Get tour data from collection

  // Build the template

  // Render that template using tour data from the collection
  res.status(200).render('overview', {
    title: 'All Tours',
  });
};
```

In order to get the data from the collection, we will need to first import the "Tour" model. we will also need to import the `catchAsync()` function, because `getOverview()` will become an asynchronous function:

```javascript
const Tour = require('../models/tourModel');
const catchAsync = require('../utils/catchAsync');

// Get the Overview page:
exports.getOverview = catchAsync(async (req, res, next) => {
  // Get tour data from collection

  // Build the template

  // Render that template using tour data from the collection
  res.status(200).render('overview', {
    title: 'All Tours',
  });
});

// Get the Tour details page:
exports.getTour = (req, res) => {
  res.status(200).render('tour', {
    title: 'The Forest Hiker',
  });
};
```

Now, in order to get the tours, we only need to use the `find()` method on "Tours", without any additional query and store that into the "tours" variable:

```javascript
// GET THE OVERVIEW PAGE:
exports.getOverview = catchAsync(async (req, res, next) => {
  // Get tour data from collection
  const tours = await Tour.find();

  // Build the template

  // Render that template using tour data from the collection
  res.status(200).render('overview', {
    title: 'All Tours',
    tours, // Pass the tours data to the template
  });
});
```

Now we will need to pass in the tours data (stored in "tours") to the "overview" template, in order to be a ble to use the data there. For that, we will need to add it into the object we pass in to the template when we render it. We can do that by usung `tours: tours`, which is equivalent as using just `tours`:

```javascript
// GET THE OVERVIEW PAGE:
exports.getOverview = catchAsync(async (req, res, next) => {
  // Get tour data from collection
  const tours = await Tour.find();

  // Build the template

  // Render that template using tour data from the collection
  res.status(200).render('overview', {
    title: 'All Tours',
    tours, // Pass the tours data to the template
  });
});
```

So now, whenever we get a request to the "overview" page (our home page) all the tour data will be retrieved from our database and then that data will get passed in to our template.

Now all we have to do is to build that template. For that we need to move over to "overview.pug", where we can get rid of the current `h1` element and start building, following the design of the application (as in "overview.html").

In there, we first have a `main` element, with a `div` in it, of the class "card-container":

```pug
extends base

block content
    main.main
        .card-container
```

Inside the `div` element, we have all the "cards" that will display the tours data. We will have a card for each of the tours in the database.

> [!NOTE]  
> The code for the cards template is already included in the "/dev-data/templates/tourCardTemplate.pug" file, from where we can copy the code and paste on our "overview.pug" template.

```pug
extends base

block content
    main.main
        .card-container
            .card
                .card__header
                    .card__picture
                        .card__picture-overlay &nbsp;
                        img.card__picture-img(src='img/tour-1-cover.jpg', alt='Tour 1')
                    h3.heading-tertirary
                        span The Forest Hiker

                .card__details
                    h4.card__sub-heading Easy 5-day tour
                    p.card__text Breathtaking hike through the Canadian Banff National Park
                    .card__data
                        svg.card__icon
                            use(xlink:href='img/icons.svg#icon-map-pin')
                        span Banff, Canada
                    .card__data
                        svg.card__icon
                            use(xlink:href='img/icons.svg#icon-calendar')
                        span April 2021
                    .card__data
                        svg.card__icon
                            use(xlink:href='img/icons.svg#icon-flag')
                        span 3 stops
                    .card__data
                        svg.card__icon
                            use(xlink:href='img/icons.svg#icon-user')
                        span 25 people

                .card__footer
                    p
                        span.card__footer-value $297
                        span.card__footer-text per person
                    p.card__ratings
                        span.card__footer-value 4.9
                        span.card__footer-text rating (21)
                    a.btn.btn--green.btn--small(href='#') Details
```

This is still a static card, it does not use the data that is passed in yet. Anyway, if we render the page we will see one card looking as intended. But we need one card for each one of the tours. For that, we will need to loop over the array of tours that we passed into the template (the "tours" variable). We can do this in Pug because it comes in with built-in loops (we can use something like `each tour in tours`):

```pug
extends base

block content
    main.main
        .card-container
            each tour in tours
                .card
                    .card__header
                        .card__picture
                            .card__picture-overlay &nbsp;
                            img.card__picture-img(src='img/tour-1-cover.jpg', alt='Tour 1')
                        h3.heading-tertirary
                            span The Forest Hiker

                    .card__details
                        h4.card__sub-heading Easy 5-day tour
                        p.card__text Breathtaking hike through the Canadian Banff National Park
                        .card__data
                            svg.card__icon
                                use(xlink:href='img/icons.svg#icon-map-pin')
                            span Banff, Canada
                        .card__data
                            svg.card__icon
                                use(xlink:href='img/icons.svg#icon-calendar')
                            span April 2021
                        .card__data
                            svg.card__icon
                                use(xlink:href='img/icons.svg#icon-flag')
                            span 3 stops
                        .card__data
                            svg.card__icon
                                use(xlink:href='img/icons.svg#icon-user')
                            span 25 people

                    .card__footer
                        p
                            span.card__footer-value $297
                            span.card__footer-text per person
                        p.card__ratings
                            span.card__footer-value 4.9
                            span.card__footer-text rating (21)
                        a.btn.btn--green.btn--small(href='#') Details
```

If we reload the page now, we will see 9 cards (as we have 9 tours in our collection), all of them showing the same static content.

# Lesson 183: Building the Tour Overview - Part 2

We now have to fill each of the card elements with the correct data from each of the tours in the array we pass into the array.

We can start with the tour name. For that we can use `span= tour.name` instead of the fixed value we currently have:

```pug
extends base

block content
    main.main
        .card-container
            each tour in tours
                .card
                    .card__header
                        .card__picture
                            .card__picture-overlay &nbsp;
                            img.card__picture-img(src='img/tour-1-cover.jpg', alt='Tour 1')
                        h3.heading-tertirary
                            span= tour.name

                    .card__details
                        h4.card__sub-heading Easy 5-day tour
                        p.card__text Breathtaking hike through the Canadian Banff National Park
                        .card__data
                            svg.card__icon
                                use(xlink:href='img/icons.svg#icon-map-pin')
                            span Banff, Canada
                        .card__data
                            svg.card__icon
                                use(xlink:href='img/icons.svg#icon-calendar')
                            span April 2021
                        .card__data
                            svg.card__icon
                                use(xlink:href='img/icons.svg#icon-flag')
                            span 3 stops
                        .card__data
                            svg.card__icon
                                use(xlink:href='img/icons.svg#icon-user')
                            span 25 people

                    .card__footer
                        p
                            span.card__footer-value $297
                            span.card__footer-text per person
                        p.card__ratings
                            span.card__footer-value 4.9
                            span.card__footer-text rating (21)
                        a.btn.btn--green.btn--small(href='#') Details
```

If we now reload the page in the browser we will see the tour names updated, so that we have the right name for all the 9 tours displayed.

We can continue with the image and its alternative text, replacing the code in `img.card__picture-img(src='img/tour-1-cover.jpg', alt='Tour 1')`. Here we cannot simply replace `alt='Tour 1'` by `alt= tour.name`, because it is inside an string, and `alt` expects a string as its value. So the easiest way of doing this is using ES6 template strings:

```pug
extends base

block content
    main.main
        .card-container
            each tour in tours
                .card
                    .card__header
                        .card__picture
                            .card__picture-overlay &nbsp;
                            img.card__picture-img(src='img/tours/tour-1-cover.jpg', alt= `${tour.name}`)
                        h3.heading-tertirary
                            span= tour.name

                    .card__details
                        h4.card__sub-heading Easy 5-day tour
                        p.card__text Breathtaking hike through the Canadian Banff National Park
                        .card__data
                            svg.card__icon
                                use(xlink:href='img/icons.svg#icon-map-pin')
                            span Banff, Canada
                        .card__data
                            svg.card__icon
                                use(xlink:href='img/icons.svg#icon-calendar')
                            span April 2021
                        .card__data
                            svg.card__icon
                                use(xlink:href='img/icons.svg#icon-flag')
                            span 3 stops
                        .card__data
                            svg.card__icon
                                use(xlink:href='img/icons.svg#icon-user')
                            span 25 people

                    .card__footer
                        p
                            span.card__footer-value $297
                            span.card__footer-text per person
                        p.card__ratings
                            span.card__footer-value 4.9
                            span.card__footer-text rating (21)
                        a.btn.btn--green.btn--small(href='#') Details
```

For the image, we get something like "/tour-1-cover.jpg" for every tour, in the "imageCover" property. So we will have to manually specify the path to the image. The image data is inside the "public" folder (the folder where all the static assets are going to e served). there we have the folder "img" and a "tours" folder inside it, so the path should be `img/tours/` and then the nae of the image:

```pug
extends base

block content
    main.main
        .card-container
            each tour in tours
                .card
                    .card__header
                        .card__picture
                            .card__picture-overlay &nbsp;
                            img.card__picture-img(src=`img/tours/${tour.imageCover}`, alt= `${tour.name}`)
                        h3.heading-tertirary
                            span= tour.name

                    .card__details
                        h4.card__sub-heading Easy 5-day tour
                        p.card__text Breathtaking hike through the Canadian Banff National Park
                        .card__data
                            svg.card__icon
                                use(xlink:href='img/icons.svg#icon-map-pin')
                            span Banff, Canada
                        .card__data
                            svg.card__icon
                                use(xlink:href='img/icons.svg#icon-calendar')
                            span April 2021
                        .card__data
                            svg.card__icon
                                use(xlink:href='img/icons.svg#icon-flag')
                            span 3 stops
                        .card__data
                            svg.card__icon
                                use(xlink:href='img/icons.svg#icon-user')
                            span 25 people

                    .card__footer
                        p
                            span.card__footer-value $297
                            span.card__footer-text per person
                        p.card__ratings
                            span.card__footer-value 4.9
                            span.card__footer-text rating (21)
                        a.btn.btn--green.btn--small(href='#') Details
```

We can now continue with the rest of the data:

- For the string with the difficulty level and the duration (`h4.card__sub-heading Easy 5-day tour`), we can use a template literal: `` h4.card__sub-heading= \`${tour.difficulty} ${tour.duration}-day tour`  ``.
- For the string with the tour summary (`p.card__text Breathtaking hike through the Canadian Banff National Park`), we can use: `p.card__text= tour.summary`.
- For the start location (`span Banff, Canada`), what we have in our collection is the "startLocation" property, which contains an object with the "description" property in it. The content looks like: `description: "Banff, CAN"`. So we could use `span= tour.startLocation.description`.
- For the date when the next tour starts (`span April 2021`). That will be the first element in the "startDates" array: `span= tour.startDates[0]`.
- For the number of stops (`span 3 stops`) we need to count the number of elements in the "locations" array. We can use: `` span=  `${tour.locations.length} stops`  ``.
- For the number of people (`span 25 people`), we can use: `` `${tour.maxGroupSize} people` ``.
- For the tour price (`span.card__footer-value $297`) we can build the following template literal: `` span.card__footer-value=  `$${tour.price}` ``.
- For the average rating (`span.card__footer-value 4.9`) we can use: `span.card__footer-value= tour.ratingsAverage`.
- And for the number of reviews (`span.card__footer-text rating (21)`) we can build the following template literal: `` span.card__footer-text= `rating (${tour.ratingsQuantity})` ``.

```pug
extends base

block content
    main.main
        .card-container
            each tour in tours
                .card
                    .card__header
                        .card__picture
                            .card__picture-overlay &nbsp;
                            img.card__picture-img(src=`img/tours/${tour.imageCover}`, alt= `${tour.name}`)
                        h3.heading-tertirary
                            span= tour.name

                    .card__details
                        h4.card__sub-heading= `${tour.difficulty} ${tour.duration}-day tour`
                        p.card__text= tour.summary
                        .card__data
                            svg.card__icon
                                use(xlink:href='img/icons.svg#icon-map-pin')
                            span= tour.startLocation.description
                        .card__data
                            svg.card__icon
                                use(xlink:href='img/icons.svg#icon-calendar')
                            span= tour.startDates[0]
                        .card__data
                            svg.card__icon
                                use(xlink:href='img/icons.svg#icon-flag')
                            span=  `${tour.locations.length} stops`
                        .card__data
                            svg.card__icon
                                use(xlink:href='img/icons.svg#icon-user')
                            span= `${tour.maxGroupSize} people`

                    .card__footer
                        p
                            span.card__footer-value= `$${tour.price}`
                            span.card__footer-text per person
                        p.card__ratings
                            span.card__footer-value= tour.ratingsAverage
                            span.card__footer-text= `rating (${tour.ratingsQuantity})`
                        a.btn.btn--green.btn--small(href='#') Details
```

We now have something that looks pretty similar to the expected result. But we still need to change how we display the start date, so that it looks like "April 2021", instead of displaying the complete date details. For that, we can use the `toLocaleString()` JS function, that will return a date string out of the given date object. We can pass in options for the language and also an object with some options, `{ month: 'long', year: 'numeric' }`, in our case.

```pug
extends base

block content
    main.main
        .card-container
            each tour in tours
                .card
                    .card__header
                        .card__picture
                            .card__picture-overlay &nbsp;
                            img.card__picture-img(src=`img/tours/${tour.imageCover}`, alt= `${tour.name}`)
                        h3.heading-tertirary
                            span= tour.name

                    .card__details
                        h4.card__sub-heading= `${tour.difficulty} ${tour.duration}-day tour`
                        p.card__text= tour.summary
                        .card__data
                            svg.card__icon
                                use(xlink:href='img/icons.svg#icon-map-pin')
                            span= tour.startLocation.description
                        .card__data
                            svg.card__icon
                                use(xlink:href='img/icons.svg#icon-calendar')
                            span= tour.startDates[0].toLocaleString('en-us', { month: 'long', year: 'numeric' })
                        .card__data
                            svg.card__icon
                                use(xlink:href='img/icons.svg#icon-flag')
                            span=  `${tour.locations.length} stops`
                        .card__data
                            svg.card__icon
                                use(xlink:href='img/icons.svg#icon-user')
                            span= `${tour.maxGroupSize} people`

                    .card__footer
                        p
                            span.card__footer-value= `$${tour.price}`
                            span.card__footer-text per person
                        p.card__ratings
                            span.card__footer-value= tour.ratingsAverage
                            span.card__footer-text= `rating (${tour.ratingsQuantity})`
                        a.btn.btn--green.btn--small(href='#') Details
```

Finally, we need to build the URL to the details page. When we click on a card, we want to navigate to the tour details page, and for that we need to specify the link in `a.btn.btn--green.btn--small(href='#') Details`, which will depend on each tour.

For rendering the tour details, we will want to query the tours by their `slug`. Not by their `id`, how we did in the API:

```pug
extends base

block content
    main.main
        .card-container
            each tour in tours
                .card
                    .card__header
                        .card__picture
                            .card__picture-overlay &nbsp;
                            img.card__picture-img(src=`img/tours/${tour.imageCover}`, alt= `${tour.name}`)
                        h3.heading-tertirary
                            span= tour.name

                    .card__details
                        h4.card__sub-heading= `${tour.difficulty} ${tour.duration}-day tour`
                        p.card__text= tour.summary
                        .card__data
                            svg.card__icon
                                use(xlink:href='img/icons.svg#icon-map-pin')
                            span= tour.startLocation.description
                        .card__data
                            svg.card__icon
                                use(xlink:href='img/icons.svg#icon-calendar')
                            span= tour.startDates[0].toLocaleString('en-us', { month: 'long', year: 'numeric' })
                        .card__data
                            svg.card__icon
                                use(xlink:href='img/icons.svg#icon-flag')
                            span=  `${tour.locations.length} stops`
                        .card__data
                            svg.card__icon
                                use(xlink:href='img/icons.svg#icon-user')
                            span= `${tour.maxGroupSize} people`

                    .card__footer
                        p
                            span.card__footer-value= `$${tour.price}`
                            span.card__footer-text per person
                        p.card__ratings
                            span.card__footer-value= tour.ratingsAverage
                            span.card__footer-text= `rating (${tour.ratingsQuantity})`
                        a.btn.btn--green.btn--small(href=`/tour/${tour.slug}`) Details
```

We start the URL with "/" because we are building a **relative URL**. What this will do is to add the string we have built after the hostname.

With this we are almost ready to go. The only thing left is we are missing some space in some of the strings displayed (the price and the number of people). This is due to how we built our HTML in the first place (we have to correlative inline block elements). In order to fix this, we can use the so called "**empty piped line**": we can add a new line between two inline elements, starting with a pipe ("|"), and add content after it, which will be outside any element. If we add a whitespace, it will be render a whitespace between the two `span` elements:

```pug
extends base

block content
    main.main
        .card-container
            each tour in tours
                .card
                    .card__header
                        .card__picture
                            .card__picture-overlay &nbsp;
                            img.card__picture-img(src=`img/tours/${tour.imageCover}`, alt= `${tour.name}`)
                        h3.heading-tertirary
                            span= tour.name

                    .card__details
                        h4.card__sub-heading= `${tour.difficulty} ${tour.duration}-day tour`
                        p.card__text= tour.summary
                        .card__data
                            svg.card__icon
                                use(xlink:href='img/icons.svg#icon-map-pin')
                            span= tour.startLocation.description
                        .card__data
                            svg.card__icon
                                use(xlink:href='img/icons.svg#icon-calendar')
                            span= tour.startDates[0].toLocaleString('en-us', { month: 'long', year: 'numeric' })
                        .card__data
                            svg.card__icon
                                use(xlink:href='img/icons.svg#icon-flag')
                            span=  `${tour.locations.length} stops`
                        .card__data
                            svg.card__icon
                                use(xlink:href='img/icons.svg#icon-user')
                            span= `${tour.maxGroupSize} people`

                    .card__footer
                        p
                            span.card__footer-value= `$${tour.price}`
                            |
                            span.card__footer-text per person
                        p.card__ratings
                            span.card__footer-value= tour.ratingsAverage
                            |
                            span.card__footer-text= `rating (${tour.ratingsQuantity})`
                        a.btn.btn--green.btn--small(href=`/tour/${tour.slug}`) Details
```

# Lesson 184: Building the Tour Page - Part 1

Right now we have the "overview" page and the buttons with the URL of the "tour details" pages. But when we try to access them we get an error ("404"), because we still do not have a route defined for these detail pages. We need to build the route in the "viewRoutes.js" page and the controller in "viewController.js".

We can create the route in our "viewRoutes.js" file, adding the slug as a parameter to the `/tour` route:

```javascript
const express = require('express');
const viewController = require('../controllers/viewController');

// CREATE THE ROUTER:
const router = express.Router();

// ROUTES FOR THE VIEW PAGES:
router.get('/', viewController.getOverview); // Overview page
router.get('/tour/:slug', viewController.getTour); // Tour details page

// EXPORT THE ROUTER:
module.exports = router;
```

We will now use the slug to query for the tour in the `getTour()` controller function in the "viewController.js" file. We will await the result of `Tour.findOne()`, searching the tour which has the given slug, which is `req.params.slug`. For that, we will need to make the function asynchronous and wrap it into `catchAsync()` first:

```javascript
// GET THE TOUR DETAILS PAGE:
exports.getTour = catchAsync(async (req, res, next) => {
  // Get the data from the collection (tour, guides and reviews)
  const tour = await Tour.findOne({ slug: req.params.slug });

  // Build the template

  // Render the template using the data from the collection
  res.status(200).render('tour', {
    title: 'The Forest Hiker',
  });
});
```

We will now have to populate the arrays fields (reviews in this case). The path to populate is `reviews`, and we do not need all the fields here, so we can specify only the "review", the "rating" and the "user".

We can also pass in the "tour" variable into the template:

```javascript
// GET THE TOUR DETAILS PAGE:
exports.getTour = catchAsync(async (req, res, next) => {
  // Get the data from the collection (tour, guides and reviews)
  const tour = await Tour.findOne({ slug: req.params.slug }).populate({
    path: 'reviews',
    fields: 'review rating user',
  });

  // Build the template

  // Render the template using the data from the collection
  res.status(200).render('tour', {
    title: 'The Forest Hiker',
    tour, // Pass the tour data to the template
  });
});
```

With this we can go ahead an start building our template, in the "tourTemplate.pug" file. we can start by taking a look at the original HTML file, "tour.html", available in the "public" folder. In order to save some time, we can use the code already translated to "pug" from the file "tourTemplate.pug", available in the "dev-data/templates" folder. We will copy the code and paste into our "tour.pug" file, under the "content" block element.

> [!NOTE]  
> We will need to adjust the indentation after pasting the code into "tour.pug".

If we now try this route in the browser, we will actually get the right navigation, but the CSS will not be loaded. If we inspect the page, we will be able to see that this is because we are trying to load it from a wrong route: `http://127.0.0.1:3000/tour/css/style.css`. To avoid this, we will need to fix the way we import our CSS in the "base.pug" template. We can do it simply by adding a slash (`/`) before the relative route (this will apply for the favicon image as well) in the header:

```pug
html
    head
        meta(charset='UTF-8')
        meta(name='viewport' content='width=device-width, initial-scale=1.0')
        link(rel='stylesheet' href='/css/style.css')
        link(rel='shortcut icon' type='image/png' href='/img/favicon.png')
        link(rel='stylesheet' href='https://fonts.googleapis.com/css?family=Lato:300,300i,700')
        title Natours | #{title}
```

We will need to do the same for the images displayed on the header ("\_header.pug") and footer ("\_footer.pug"):

```pug
header.header
    nav.nav.nav--tours
        a.nav__el(href='/') All tours
    .header__logo
        img(src='/img/logo-white.png' alt='Natours logo')
    nav.nav-nav--user
        //- a.nav__el(href='#') My bookings
        //- a.nav__el(href='#')
        //-     img(src='img/user.jpg' alt='User photo' class='nav__user-img')
        //-     span Jonas
        button.nav__el Log in
        button.nav__el.nav__el--cta Sign up
```

```pug
footer.footer
    .footer__logo
        img(src='/img/logo-green.png' alt='Natours logo')
    ul.footer__nav
        li: a(href='#') About us
        li: a(href='#') Download apps
        li: a(href='#') Become a guide
        li: a(href='#') Careers
        li: a(href='#') About us
        li: a(href='#') Contact
    p.footer__copyright &copy; by Jonas Schmedtmann. All rights reserved.
```

We need to do the same for all the images in the "overview.pug" file:

```pug
extends base

block content
    main.main
        .card-container
            each tour in tours
                .card
                    .card__header
                        .card__picture
                            .card__picture-overlay &nbsp;
                            img.card__picture-img(src=`/img/tours/${tour.imageCover}`, alt= `${tour.name}`)
                        h3.heading-tertirary
                            span= tour.name

                    .card__details
                        h4.card__sub-heading= `${tour.difficulty} ${tour.duration}-day tour`
                        p.card__text= tour.summary
                        .card__data
                            svg.card__icon
                                use(xlink:href='/img/icons.svg#icon-map-pin')
                            span= tour.startLocation.description
                        .card__data
                            svg.card__icon
                                use(xlink:href='/img/icons.svg#icon-calendar')
                            span= tour.startDates[0].toLocaleString('en-us', { month: 'long', year: 'numeric' })
                        .card__data
                            svg.card__icon
                                use(xlink:href='/img/icons.svg#icon-flag')
                            span=  `${tour.locations.length} stops`
                        .card__data
                            svg.card__icon
                                use(xlink:href='/img/icons.svg#icon-user')
                            span= `${tour.maxGroupSize} people`

                    .card__footer
                        p
                            span.card__footer-value= `$${tour.price}`
                            |
                            span.card__footer-text per person
                        p.card__ratings
                            span.card__footer-value= tour.ratingsAverage
                            |
                            span.card__footer-text= `rating (${tour.ratingsQuantity})`
                        a.btn.btn--green.btn--small(href=`/tour/${tour.slug}`) Details
```

We now have to replace all the static data with the data coming from the tour the slug we have passed in belongs to. This is "tour". For the header we will have:

```pug
extends base

block content
    section.section-header
        .header__hero
            .header__hero-overlay &nbsp;
            img.header__hero-img(src=`/img/tours/${tour.imageCover}`, alt=`${tour.name}`)

        .heading-box
            h1.heading-primary
                span= tour.name
            .heading-box__group
                .heading-box__detail
                    svg.heading-box__icon
                        use(xlink:href='/img/icons.svg#icon-clock')
                    span.heading-box__text= `${tour.duration} days`
                .heading-box__detail
                    svg.heading-box__icon
                        use(xlink:href='/img/icons.svg#icon-map-pin')
                    span.heading-box__text= tour.startLocation.description
```

Then we have four "overview" boxes, with the same structure, only changing the description and the data to be displayed. Sin ce we don not like repeting code, we can use another Pug feature which is called "**Mixins**". Mixins are re-usable pieces of code that we can pass in arguments into.

> [!NOTE]  
> Mixins in Pug follow the same principle as Mixins in Sass.

We can copy the code from one of the boxes, and copy it outside of the block, starting with "mixing" and the name we want to give to it. we can then specify some argments as if it was a regular function ("overview", "text" and "icon" in our case). Then we can add the Pug code indentated below this line:

```pug
mixin overviewBox(label, text, icon)
    .overview-box__detail
        svg.overview-box__icon
            use(xlink:href='/img/icons.svg#icon-calendar')
        span.overview-box__label Next date
        span.overview-box__text= April 2021
```

Now we can use the variables just like any other variabñes in Pug:

```pug
mixin overviewBox(label, text, icon)
    .overview-box__detail
        svg.overview-box__icon
            use(xlink:href=`/img/icons.svg#${icon}`)
        span.overview-box__label= label
        span.overview-box__text= text
```

We could have created the mixin in another file and include that file in out "tour.pug" file. Since it is not a lot of code, we can still leave it here.

We can now use this mixin. For that, we need to call it adding a "+" before its name and, as in any other regular function, we can pass in the arguments:

```pug
extends base

mixin overviewBox(label, text, icon)
    .overview-box__detail
        svg.overview-box__icon
            use(xlink:href=`/img/icons.svg#icon-${icon}`)
        span.overview-box__label= label
        span.overview-box__text= text

block content
    section.section-header
        .header__hero
            .header__hero-overlay &nbsp;
            img.header__hero-img(src=`/img/tours/${tour.imageCover}`, alt=`${tour.name}`)

        .heading-box
            h1.heading-primary
                span= tour.name
            .heading-box__group
                .heading-box__detail
                    svg.heading-box__icon
                        use(xlink:href='/img/icons.svg#icon-clock')
                    span.heading-box__text= `${tour.duration} days`
                .heading-box__detail
                    svg.heading-box__icon
                        use(xlink:href='/img/icons.svg#icon-map-pin')
                    span.heading-box__text= tour.startLocation.description

    section.section-description
        .overview-box
            div
                .overview-box__group
                    h2.heading-secondary.ma-bt-lg Quick facts
                    +overviewBox('Next date', tour.startDates[0].toLocaleString('en-us', { month: 'long', year: 'numeric' }), 'calendar')
                    +overviewBox('Difficulty', tour.difficulty, 'trending-up')
                    +overviewBox('Participants', `${tour.maxGroupSize} people`, 'user')
                    +overviewBox('Rating', `${tour.ratingsAverage} / 5`, 'star')
```

We can improve this code a bit by creating a JS variable for the formatted date. We can do so by adding the code preceded by a "-":

```pug
extends base

mixin overviewBox(label, text, icon)
    .overview-box__detail
        svg.overview-box__icon
            use(xlink:href=`/img/icons.svg#icon-${icon}`)
        span.overview-box__label= label
        span.overview-box__text= text

block content
    section.section-header
        .header__hero
            .header__hero-overlay &nbsp;
            img.header__hero-img(src=`/img/tours/${tour.imageCover}`, alt=`${tour.name}`)

        .heading-box
            h1.heading-primary
                span= tour.name
            .heading-box__group
                .heading-box__detail
                    svg.heading-box__icon
                        use(xlink:href='/img/icons.svg#icon-clock')
                    span.heading-box__text= `${tour.duration} days`
                .heading-box__detail
                    svg.heading-box__icon
                        use(xlink:href='/img/icons.svg#icon-map-pin')
                    span.heading-box__text= tour.startLocation.description

    section.section-description
        .overview-box
            div
                .overview-box__group
                    h2.heading-secondary.ma-bt-lg Quick facts
                    - const date = tour.startDates[0].toLocaleString('en-us', { month: 'long', year: 'numeric' })
                    +overviewBox('Next date', date, 'calendar')
                    +overviewBox('Difficulty', tour.difficulty, 'trending-up')
                    +overviewBox('Participants', `${tour.maxGroupSize} people`, 'user')
                    +overviewBox('Rating', `${tour.ratingsAverage} / 5`, 'star')
```

# Lesson 185: Building the Tour Page - Part 2

Now it is time to build the **guides** part of the page. we do not know beforehand how many guides there are for each tour, so we will need to use a loop over all the guides on a certain tour (`each guide in tour.guides`):

```pug
extends base

mixin overviewBox(label, text, icon)
    .overview-box__detail
        svg.overview-box__icon
            use(xlink:href=`/img/icons.svg#icon-${icon}`)
        span.overview-box__label= label
        span.overview-box__text= text

block content
    section.section-header
        .header__hero
            .header__hero-overlay &nbsp;
            img.header__hero-img(src=`/img/tours/${tour.imageCover}`, alt=`${tour.name}`)

        .heading-box
            h1.heading-primary
                span= tour.name
            .heading-box__group
                .heading-box__detail
                    svg.heading-box__icon
                        use(xlink:href='/img/icons.svg#icon-clock')
                    span.heading-box__text= `${tour.duration} days`
                .heading-box__detail
                    svg.heading-box__icon
                        use(xlink:href='/img/icons.svg#icon-map-pin')
                    span.heading-box__text= tour.startLocation.description

    section.section-description
        .overview-box
            div
                .overview-box__group
                    h2.heading-secondary.ma-bt-lg Quick facts
                    - const date = tour.startDates[0].toLocaleString('en-us', { month: 'long', year: 'numeric' })
                    +overviewBox('Next date', date, 'calendar')
                    +overviewBox('Difficulty', tour.difficulty, 'trending-up')
                    +overviewBox('Participants', `${tour.maxGroupSize} people`, 'user')
                    +overviewBox('Rating', `${tour.ratingsAverage} / 5`, 'star')

                .overview-box__group
                    h2.heading-secondary.ma-bt-lg Your tour guides
                    each guide in tour.guides
                        .overview-box__detail
                            img.overview-box__img(src='/img/users/user-19.jpg', alt='Lead guide')
                            span.overview-box__label Lead guide
                            span.overview-box__text Steven Miller
```

The output of this will be the same box repeated by the number of guides in the tour. We now have to replace the static data by the data in our database. In there, we have an array od IDs, that we can populate with the users's data using Mongoose:

```pug
extends base

mixin overviewBox(label, text, icon)
    .overview-box__detail
        svg.overview-box__icon
            use(xlink:href=`/img/icons.svg#icon-${icon}`)
        span.overview-box__label= label
        span.overview-box__text= text

block content
    section.section-header
        .header__hero
            .header__hero-overlay &nbsp;
            img.header__hero-img(src=`/img/tours/${tour.imageCover}`, alt=`${tour.name}`)

        .heading-box
            h1.heading-primary
                span= tour.name
            .heading-box__group
                .heading-box__detail
                    svg.heading-box__icon
                        use(xlink:href='/img/icons.svg#icon-clock')
                    span.heading-box__text= `${tour.duration} days`
                .heading-box__detail
                    svg.heading-box__icon
                        use(xlink:href='/img/icons.svg#icon-map-pin')
                    span.heading-box__text= tour.startLocation.description

    section.section-description
        .overview-box
            div
                .overview-box__group
                    h2.heading-secondary.ma-bt-lg Quick facts
                    - const date = tour.startDates[0].toLocaleString('en-us', { month: 'long', year: 'numeric' })
                    +overviewBox('Next date', date, 'calendar')
                    +overviewBox('Difficulty', tour.difficulty, 'trending-up')
                    +overviewBox('Participants', `${tour.maxGroupSize} people`, 'user')
                    +overviewBox('Rating', `${tour.ratingsAverage} / 5`, 'star')

                .overview-box__group
                    h2.heading-secondary.ma-bt-lg Your tour guides
                    each guide in tour.guides
                        .overview-box__detail
                            img.overview-box__img(src=`/img/users/${guide.photo}`, alt=`${guide.name}`)
                            span.overview-box__label= guide.role
                            span.overview-box__text= guide.name
```

This already works, but we still need to change the way we display the roles in the webpage: we want to display "LEAD GUIDE" or "TOUR GUIDE" depending on the role. For that, we can use "**conditionals**". Pug has built-in conditionals, but they are very simple and we cannot do much with them (they cannot test for equality, for example). But we can still use JS conditionals for that.

We can use some "unbuffered code" (using the `-` syntax) and add our JS "if" statement there:

```pug
extends base

mixin overviewBox(label, text, icon)
    .overview-box__detail
        svg.overview-box__icon
            use(xlink:href=`/img/icons.svg#icon-${icon}`)
        span.overview-box__label= label
        span.overview-box__text= text

block content
    section.section-header
        .header__hero
            .header__hero-overlay &nbsp;
            img.header__hero-img(src=`/img/tours/${tour.imageCover}`, alt=`${tour.name}`)

        .heading-box
            h1.heading-primary
                span= tour.name
            .heading-box__group
                .heading-box__detail
                    svg.heading-box__icon
                        use(xlink:href='/img/icons.svg#icon-clock')
                    span.heading-box__text= `${tour.duration} days`
                .heading-box__detail
                    svg.heading-box__icon
                        use(xlink:href='/img/icons.svg#icon-map-pin')
                    span.heading-box__text= tour.startLocation.description

    section.section-description
        .overview-box
            div
                .overview-box__group
                    h2.heading-secondary.ma-bt-lg Quick facts
                    - const date = tour.startDates[0].toLocaleString('en-us', { month: 'long', year: 'numeric' })
                    +overviewBox('Next date', date, 'calendar')
                    +overviewBox('Difficulty', tour.difficulty, 'trending-up')
                    +overviewBox('Participants', `${tour.maxGroupSize} people`, 'user')
                    +overviewBox('Rating', `${tour.ratingsAverage} / 5`, 'star')

                .overview-box__group
                    h2.heading-secondary.ma-bt-lg Your tour guides
                    each guide in tour.guides
                        .overview-box__detail
                            img.overview-box__img(src=`/img/users/${guide.photo}`, alt=`${guide.name}`)
                            - if (guide.role === 'lead-guide')
                                span.overview-box__label Lead guide
                            - if (guide.role === 'guide')
                                span.overview-box__label Tour guide
                            span.overview-box__text= guide.name
```

With this, the desired labels ("Lead guide" and "Tour guide") are displayed on the webpage.

Now we can move on to the next box, which is the **tour description**. First we have the name of the tour in the box header, for which we can create a template string:

```pug
h2.heading-secondary.ma-bt-lg= `About ${tour.name} tour`
```

Then, we want to separate the different paragraphs we have in the description. In our collection we have only one big string, but we can have it divided by a new line character (`\n`). So we can split this string using the `\n` as separator, and iterate over the resulting array. For taht, we can use again unbuffered code to write JS:

```pug
extends base

mixin overviewBox(label, text, icon)
    .overview-box__detail
        svg.overview-box__icon
            use(xlink:href=`/img/icons.svg#icon-${icon}`)
        span.overview-box__label= label
        span.overview-box__text= text

block content
    section.section-header
        .header__hero
            .header__hero-overlay &nbsp;
            img.header__hero-img(src=`/img/tours/${tour.imageCover}`, alt=`${tour.name}`)

        .heading-box
            h1.heading-primary
                span= `${tour.name} tour`
            .heading-box__group
                .heading-box__detail
                    svg.heading-box__icon
                        use(xlink:href='/img/icons.svg#icon-clock')
                    span.heading-box__text= `${tour.duration} days`
                .heading-box__detail
                    svg.heading-box__icon
                        use(xlink:href='/img/icons.svg#icon-map-pin')
                    span.heading-box__text= tour.startLocation.description

    section.section-description
        .overview-box
            div
                .overview-box__group
                    h2.heading-secondary.ma-bt-lg Quick facts
                    - const date = tour.startDates[0].toLocaleString('en-us', { month: 'long', year: 'numeric' })
                    +overviewBox('Next date', date, 'calendar')
                    +overviewBox('Difficulty', tour.difficulty, 'trending-up')
                    +overviewBox('Participants', `${tour.maxGroupSize} people`, 'user')
                    +overviewBox('Rating', `${tour.ratingsAverage} / 5`, 'star')

                .overview-box__group
                    h2.heading-secondary.ma-bt-lg Your tour guides
                    each guide in tour.guides
                        .overview-box__detail
                            img.overview-box__img(src=`/img/users/${guide.photo}`, alt=`${guide.name}`)
                            - if (guide.role === 'lead-guide')
                                span.overview-box__label Lead guide
                            - if (guide.role === 'guide')
                                span.overview-box__label Tour guide
                            span.overview-box__text= guide.name

        .description-box
            h2.heading-secondary.ma-bt-lg= `About ${tour.name} tour`

            - const paragraphs = tour.description.split('\n')
            each paragraph in paragraphs
                p.description__text= paragraph
```

This displays the description divided in different paragraphs as defined in the collection.

The next box is for the **images**. There are three images that should be displayed side by side. Those images are in side an array on the "images" field for each of the tours in the collection. So once again we can use a loop in order to loop through it.

Here it is important to notice that the number of the image (1, 2 or 3) is in both the alt text and the class name:

```pug
    section.section-pictures
        each image in tour.images
            .picture-box
                img.picture-box__img.picture-box__img--1(src='/img/tour-5-1.jpg', alt='The Park Camper Tour 1')
            .picture-box
                img.picture-box__img.picture-box__img--2(src='/img/tour-5-2.jpg', alt='The Park Camper Tour 1')
            .picture-box
                img.picture-box__img.picture-box__img--3(src='/img/tour-5-3.jpg', alt='The Park Camper Tour 1')
```

For that, in Pug loops we can define a second variable, that is going to be the index. This will be zero-based index.

For the alt text we can simply use a template literal. But for the class name we cannot use them. So whart we can do instead is to copy the class name and use as a class attribute for the image. We will be able to use a template literal in there:

```pug
extends base

mixin overviewBox(label, text, icon)
    .overview-box__detail
        svg.overview-box__icon
            use(xlink:href=`/img/icons.svg#icon-${icon}`)
        span.overview-box__label= label
        span.overview-box__text= text

block content
    section.section-header
        .header__hero
            .header__hero-overlay &nbsp;
            img.header__hero-img(src=`/img/tours/${tour.imageCover}`, alt=`${tour.name}`)

        .heading-box
            h1.heading-primary
                span= `${tour.name} tour`
            .heading-box__group
                .heading-box__detail
                    svg.heading-box__icon
                        use(xlink:href='/img/icons.svg#icon-clock')
                    span.heading-box__text= `${tour.duration} days`
                .heading-box__detail
                    svg.heading-box__icon
                        use(xlink:href='/img/icons.svg#icon-map-pin')
                    span.heading-box__text= tour.startLocation.description

    section.section-description
        .overview-box
            div
                .overview-box__group
                    h2.heading-secondary.ma-bt-lg Quick facts
                    - const date = tour.startDates[0].toLocaleString('en-us', { month: 'long', year: 'numeric' })
                    +overviewBox('Next date', date, 'calendar')
                    +overviewBox('Difficulty', tour.difficulty, 'trending-up')
                    +overviewBox('Participants', `${tour.maxGroupSize} people`, 'user')
                    +overviewBox('Rating', `${tour.ratingsAverage} / 5`, 'star')

                .overview-box__group
                    h2.heading-secondary.ma-bt-lg Your tour guides
                    each guide in tour.guides
                        .overview-box__detail
                            img.overview-box__img(src=`/img/users/${guide.photo}`, alt=`${guide.name}`)
                            - if (guide.role === 'lead-guide')
                                span.overview-box__label Lead guide
                            - if (guide.role === 'guide')
                                span.overview-box__label Tour guide
                            span.overview-box__text= guide.name

        .description-box
            h2.heading-secondary.ma-bt-lg= `About ${tour.name} tour`

            - const paragraphs = tour.description.split('\n')
            each paragraph in paragraphs
                p.description__text= paragraph

    section.section-pictures
        each img, i in tour.images
            .picture-box
                img.picture-box__img(src=`/img/tours/${img}`, alt=`The Park Camper Tour ${i+1}`, class=`picture-box__img--${i + 1}`)
```

We can now focus on the **tour reviews**. The reviews are coming from the result of populating the "reviews" field with the reviews data (that we did on the "viewController.js" file), so now we have "tour.reviews" which is an array containing all the reviews.

So we can create another loop inside the "reviews" element in the template. For each review we will have the defined "review card":

```pug
    section.section-reviews
        .reviews
            each review in tour.reviews
                .reviews__card
                    .reviews__avatar
                        img.reviews__avatar-img(src='/img/users/user-7.jpg', alt='Jim Brown')
                        h6.reviews__user Jim Brown
                    p.reviews__text Lorem ipsum dolor sit amet consectetur adipisicing elit. Cumque dignissimos sint quo commodi corrupti accusantium veniam saepe numquam.
                    .reviews__rating
                        svg.reviews__star.reviews__star--active
                            use(xlink:href='/img/icons.svg#icon-star')
                        svg.reviews__star.reviews__star--active
                            use(xlink:href='/img/icons.svg#icon-star')
                        svg.reviews__star.reviews__star--active
                            use(xlink:href='/img/icons.svg#icon-star')
                        svg.reviews__star.reviews__star--active
                            use(xlink:href='/img/icons.svg#icon-star')
                        svg.reviews__star.reviews__star--active
                            use(xlink:href='/img/icons.svg#icon-star')
```

Since this is a lot of code, we can create a mixin. This mixin will be called "reviewCard" and we will pass in the review itself:

```pug
mixin reviewCard(review)
    .reviews__card
        .reviews__avatar
            img.reviews__avatar-img(src='/img/users/user-7.jpg', alt='Jim Brown')
            h6.reviews__user Jim Brown
        p.reviews__text Lorem ipsum dolor sit amet consectetur adipisicing elit. Cumque dignissimos sint quo commodi corrupti accusantium veniam saepe numquam.
        .reviews__rating
            svg.reviews__star.reviews__star--active
                use(xlink:href='/img/icons.svg#icon-star')
            svg.reviews__star.reviews__star--active
                use(xlink:href='/img/icons.svg#icon-star')
            svg.reviews__star.reviews__star--active
                use(xlink:href='/img/icons.svg#icon-star')
            svg.reviews__star.reviews__star--active
                use(xlink:href='/img/icons.svg#icon-star')
            svg.reviews__star.reviews__star--active
                use(xlink:href='/img/icons.svg#icon-star')
```

We can now start filling in the template with the review data. For that, we can take a look in Postman at how a populated review look like. For each tour we have an array of reviews, each one of them like the example below:

```json
{
    "_id": "5c8a379a14eb5c17645c9110",
    "review": "Pretium vel inceptos fringilla sit dui fusce varius gravida platea morbi semper erat elit porttitor potenti!",
    "rating": 5,
    "user": {
        "_id": "5c8a24402f8fb814b56fa190",
        "name": "Alexander Jones",
        "photo": "user-17.jpg"
    },
    "tour": "5c88fa8cf4afda39709c2951",
    "__v": 0,
    "id": "5c8a379a14eb5c17645c9110"
},
```

For the first part of the card we are interested on `user.name` and `user.photo`:

```pug
mixin reviewCard(review)
    .reviews__card
        .reviews__avatar
            img.reviews__avatar-img(src=`/img/users/${review.user.photo}`, alt=`${review.user.name}`)
            h6.reviews__user= review.user.name
        p.reviews__text Lorem ipsum dolor sit amet consectetur adipisicing elit. Cumque dignissimos sint quo commodi corrupti accusantium veniam saepe numquam.
        .reviews__rating
            svg.reviews__star.reviews__star--active
                use(xlink:href='/img/icons.svg#icon-star')
            svg.reviews__star.reviews__star--active
                use(xlink:href='/img/icons.svg#icon-star')
            svg.reviews__star.reviews__star--active
                use(xlink:href='/img/icons.svg#icon-star')
            svg.reviews__star.reviews__star--active
                use(xlink:href='/img/icons.svg#icon-star')
            svg.reviews__star.reviews__star--active
                use(xlink:href='/img/icons.svg#icon-star')
```

Then, we need to add the content of the review, which is in the "review" field:

```pug
mixin reviewCard(review)
    .reviews__card
        .reviews__avatar
            img.reviews__avatar-img(src=`/img/users/${review.user.photo}`, alt=`${review.user.name}`)
            h6.reviews__user= review.user.name
        p.reviews__text= review.review
        .reviews__rating
            svg.reviews__star.reviews__star--active
                use(xlink:href='/img/icons.svg#icon-star')
            svg.reviews__star.reviews__star--active
                use(xlink:href='/img/icons.svg#icon-star')
            svg.reviews__star.reviews__star--active
                use(xlink:href='/img/icons.svg#icon-star')
            svg.reviews__star.reviews__star--active
                use(xlink:href='/img/icons.svg#icon-star')
            svg.reviews__star.reviews__star--active
                use(xlink:href='/img/icons.svg#icon-star')
```

The last part is for the rating. For that, we will have to display one of the elements for each of number of stars that the review has.

We will display a green stars and grey stars depending on the rating: a rating = 4 will display 4 green and one grey stars.

For this we will use a loop. since we can have up to 5 stars, we will loop from 1 to 5. Then, for each of the stars we will test if the tour rating is higher or equal the current star. If so, we will print a green star and if not, a grey one. Since we do not have an array for this, we can simply define a new array directly in the loop:

```pug
mixin reviewCard(review)
    .reviews__card
        .reviews__avatar
            img.reviews__avatar-img(src=`/img/users/${review.user.photo}`, alt=`${review.user.name}`)
            h6.reviews__user= review.user.name
        p.reviews__text= review.review
        .reviews__rating
            each star in [1, 2, 3, 4, 5]
                svg.reviews__star.reviews__star--active
                    use(xlink:href='/img/icons.svg#icon-star')
```

Now, the difference between a green and a grey stars is that the green ones have the "reviews**star--active" class attached while the grey ones have "reviews**star--inactive" instead. We will use a template literal for that, so we need to change how we specify the class first:

```pug
mixin reviewCard(review)
    .reviews__card
        .reviews__avatar
            img.reviews__avatar-img(src=`/img/users/${review.user.photo}`, alt=`${review.user.name}`)
            h6.reviews__user= review.user.name
        p.reviews__text= review.review
        .reviews__rating
            each star in [1, 2, 3, 4, 5]
                svg.reviews__star(class="reviews__star--active")
                    use(xlink:href='/img/icons.svg#icon-star')
```

Then, we can define a condition the result of testing if the current star is less than or equal the rating, and use a ternary operator in order to define the template literal for the class:

```pug
mixin reviewCard(review)
    .reviews__card
        .reviews__avatar
            img.reviews__avatar-img(src=`/img/users/${review.user.photo}`, alt=`${review.user.name}`)
            h6.reviews__user= review.user.name
        p.reviews__text= review.review
        .reviews__rating
            each star in [1, 2, 3, 4, 5]
                svg.reviews__star(class=`reviews__star--${star <= review.rating ? 'active' : 'inactive'}`)
                    use(xlink:href='/img/icons.svg#icon-star')
```

Now we need to call the mixin to finally make this work:

```pug
extends base

mixin reviewCard(review)
    .reviews__card
        .reviews__avatar
            img.reviews__avatar-img(src=`/img/users/${review.user.photo}`, alt=`${review.user.name}`)
            h6.reviews__user= review.user.name
        p.reviews__text= review.review
        .reviews__rating
            each star in [1, 2, 3, 4, 5]
                svg.reviews__star(class=`reviews__star--${star <= review.rating ? 'active' : 'inactive'}`)
                    use(xlink:href='/img/icons.svg#icon-star')

mixin overviewBox(label, text, icon)
    .overview-box__detail
        svg.overview-box__icon
            use(xlink:href=`/img/icons.svg#icon-${icon}`)
        span.overview-box__label= label
        span.overview-box__text= text

block content
    section.section-header
        .header__hero
            .header__hero-overlay &nbsp;
            img.header__hero-img(src=`/img/tours/${tour.imageCover}`, alt=`${tour.name}`)

        .heading-box
            h1.heading-primary
                span= `${tour.name} tour`
            .heading-box__group
                .heading-box__detail
                    svg.heading-box__icon
                        use(xlink:href='/img/icons.svg#icon-clock')
                    span.heading-box__text= `${tour.duration} days`
                .heading-box__detail
                    svg.heading-box__icon
                        use(xlink:href='/img/icons.svg#icon-map-pin')
                    span.heading-box__text= tour.startLocation.description

    section.section-description
        .overview-box
            div
                .overview-box__group
                    h2.heading-secondary.ma-bt-lg Quick facts
                    - const date = tour.startDates[0].toLocaleString('en-us', { month: 'long', year: 'numeric' })
                    +overviewBox('Next date', date, 'calendar')
                    +overviewBox('Difficulty', tour.difficulty, 'trending-up')
                    +overviewBox('Participants', `${tour.maxGroupSize} people`, 'user')
                    +overviewBox('Rating', `${tour.ratingsAverage} / 5`, 'star')

                .overview-box__group
                    h2.heading-secondary.ma-bt-lg Your tour guides
                    each guide in tour.guides
                        .overview-box__detail
                            img.overview-box__img(src=`/img/users/${guide.photo}`, alt=`${guide.name}`)
                            - if (guide.role === 'lead-guide')
                                span.overview-box__label Lead guide
                            - if (guide.role === 'guide')
                                span.overview-box__label Tour guide
                            span.overview-box__text= guide.name

        .description-box
            h2.heading-secondary.ma-bt-lg= `About ${tour.name} tour`

            - const paragraphs = tour.description.split('\n')
            each paragraph in paragraphs
                p.description__text= paragraph

    section.section-pictures
        each img, i in tour.images
            .picture-box
                img.picture-box__img(src=`/img/tours/${img}`, alt=`The Park Camper Tour ${i+1}`, class=`picture-box__img--${i + 1}`)

    section.section-map
        #map

    section.section-reviews
        .reviews
            each review in tour.reviews
                +reviewCard(review)

    section.section-cta
        .cta
            .cta__img.cta__img--logo
                img(src='/img/logo-white.png', alt='Natours logo')
            img.cta__img.cta__img--1(src='/img/tour-5-2.jpg', alt='')
            img.cta__img.cta__img--2(src='/img/tour-5-1.jpg', alt='')
            .cta__content
                h2.heading-secondary What are you waiting for?
                p.cta__text 10 days. 1 adventure. Infinite memories. Make it yours today!
                button.btn.btn--green.span-all-rows Book tour now!
```

We can export mixins to their own file. For that, we can copy the mixin code and create a new Pug file: "\_reviewCard.pug". We can paste the code there, and then add `include _reviewCard` to the "tour.pug" file:

```pug
extends base
include _reviewCard

mixin overviewBox(label, text, icon)
    .overview-box__detail
        svg.overview-box__icon
            use(xlink:href=`/img/icons.svg#icon-${icon}`)
        span.overview-box__label= label
        span.overview-box__text= text

block content
    section.section-header
        .header__hero
            .header__hero-overlay &nbsp;
            img.header__hero-img(src=`/img/tours/${tour.imageCover}`, alt=`${tour.name}`)

        .heading-box
            h1.heading-primary
                span= `${tour.name} tour`
            .heading-box__group
                .heading-box__detail
                    svg.heading-box__icon
                        use(xlink:href='/img/icons.svg#icon-clock')
                    span.heading-box__text= `${tour.duration} days`
                .heading-box__detail
                    svg.heading-box__icon
                        use(xlink:href='/img/icons.svg#icon-map-pin')
                    span.heading-box__text= tour.startLocation.description

    section.section-description
        .overview-box
            div
                .overview-box__group
                    h2.heading-secondary.ma-bt-lg Quick facts
                    - const date = tour.startDates[0].toLocaleString('en-us', { month: 'long', year: 'numeric' })
                    +overviewBox('Next date', date, 'calendar')
                    +overviewBox('Difficulty', tour.difficulty, 'trending-up')
                    +overviewBox('Participants', `${tour.maxGroupSize} people`, 'user')
                    +overviewBox('Rating', `${tour.ratingsAverage} / 5`, 'star')

                .overview-box__group
                    h2.heading-secondary.ma-bt-lg Your tour guides
                    each guide in tour.guides
                        .overview-box__detail
                            img.overview-box__img(src=`/img/users/${guide.photo}`, alt=`${guide.name}`)
                            - if (guide.role === 'lead-guide')
                                span.overview-box__label Lead guide
                            - if (guide.role === 'guide')
                                span.overview-box__label Tour guide
                            span.overview-box__text= guide.name

        .description-box
            h2.heading-secondary.ma-bt-lg= `About ${tour.name} tour`

            - const paragraphs = tour.description.split('\n')
            each paragraph in paragraphs
                p.description__text= paragraph

    section.section-pictures
        each img, i in tour.images
            .picture-box
                img.picture-box__img(src=`/img/tours/${img}`, alt=`The Park Camper Tour ${i+1}`, class=`picture-box__img--${i + 1}`)

    section.section-map
        #map

    section.section-reviews
        .reviews
            each review in tour.reviews
                +reviewCard(review)
```

The only thing left to do (except for the map) is the **call to action** section, which includes the tour duration and some of the tour images (we will use always the second and the third ones):

```pug
extends base
include _reviewCard

mixin overviewBox(label, text, icon)
    .overview-box__detail
        svg.overview-box__icon
            use(xlink:href=`/img/icons.svg#icon-${icon}`)
        span.overview-box__label= label
        span.overview-box__text= text

block content
    section.section-header
        .header__hero
            .header__hero-overlay &nbsp;
            img.header__hero-img(src=`/img/tours/${tour.imageCover}`, alt=`${tour.name}`)

        .heading-box
            h1.heading-primary
                span= `${tour.name} tour`
            .heading-box__group
                .heading-box__detail
                    svg.heading-box__icon
                        use(xlink:href='/img/icons.svg#icon-clock')
                    span.heading-box__text= `${tour.duration} days`
                .heading-box__detail
                    svg.heading-box__icon
                        use(xlink:href='/img/icons.svg#icon-map-pin')
                    span.heading-box__text= tour.startLocation.description

    section.section-description
        .overview-box
            div
                .overview-box__group
                    h2.heading-secondary.ma-bt-lg Quick facts
                    - const date = tour.startDates[0].toLocaleString('en-us', { month: 'long', year: 'numeric' })
                    +overviewBox('Next date', date, 'calendar')
                    +overviewBox('Difficulty', tour.difficulty, 'trending-up')
                    +overviewBox('Participants', `${tour.maxGroupSize} people`, 'user')
                    +overviewBox('Rating', `${tour.ratingsAverage} / 5`, 'star')

                .overview-box__group
                    h2.heading-secondary.ma-bt-lg Your tour guides
                    each guide in tour.guides
                        .overview-box__detail
                            img.overview-box__img(src=`/img/users/${guide.photo}`, alt=`${guide.name}`)
                            - if (guide.role === 'lead-guide')
                                span.overview-box__label Lead guide
                            - if (guide.role === 'guide')
                                span.overview-box__label Tour guide
                            span.overview-box__text= guide.name

        .description-box
            h2.heading-secondary.ma-bt-lg= `About ${tour.name} tour`

            - const paragraphs = tour.description.split('\n')
            each paragraph in paragraphs
                p.description__text= paragraph

    section.section-pictures
        each img, i in tour.images
            .picture-box
                img.picture-box__img(src=`/img/tours/${img}`, alt=`The Park Camper Tour ${i+1}`, class=`picture-box__img--${i + 1}`)

    section.section-map
        #map

    section.section-reviews
        .reviews
            each review in tour.reviews
                +reviewCard(review)

    section.section-cta
        .cta
            .cta__img.cta__img--logo
                img(src='/img/logo-white.png', alt='Natours logo')
            img.cta__img.cta__img--1(src=`/img/tours/${tour.images[2]}`, alt='Tour picture')
            img.cta__img.cta__img--2(src=`/img/tours/${tour.images[1]}`, alt='Tour picture')
            .cta__content
                h2.heading-secondary What are you waiting for?
                p.cta__text= `${tour.duration} days. 1 adventure. Infinite memories. Make it yours today!`
                button.btn.btn--green.span-all-rows Book tour now!
```

# Lesson 186: Including a Map with Mapbox - Part 1

Now we are going to add a map that will display all the locations of a certain tour into our website, using Mapbox. for that, we will need to use the "Mapbox" library, that works in the frontend. So we will have to write some front-end code and then integrate it into our templates.

All the assets that are available to the client are on the "public" library. We already have the "css" and "img" folders, and now we will also create another one for Javascript, "js". In there, we can create a file called "mapbox.js". This is a Javascript file we are going to integrate in our HTML and that will then run on the client side.

for now, we will just add some `console.log()` before connecting it to our backend:

```javascript
console.log('Hello from the client side :D');
```

And now we can integrate it into our templates. It may look like the best place to integrate it is on the Base template, but we only want to include the Mapbox script on the Tour page. The way to do it is by extending a block in our Base template: we are going to create a block in the Base template, that we will later extend from the Tour.

For that, we will create a "head" block inside the "head" element, and include the existing content into it:

```pug
doctype html
html
    head
        block head
            meta(charset='UTF-8')
            meta(name='viewport' content='width=device-width, initial-scale=1.0')
            link(rel='stylesheet' href='/css/style.css')
            link(rel='shortcut icon' type='image/png' href='/img/favicon.png')
            link(rel='stylesheet' href='https://fonts.googleapis.com/css?family=Lato:300,300i,700')
            title Natours | #{title}

    body
        // HEADER
        //- This is the header of the page. It contains the logo and the navigation bar.
        //- The header is fixed to the top of the page and is always visible.
        //- The header contains the logo, the navigation bar, and the search bar
        include _header

        // CONTENT
        //- This is the main content of the page. It contains the main heading, the subheading, and the call to action button.
        block content
            h1 This is a placeholder heading

        // FOOTER
        //- This is the footer of the page. It contains the copyright information and the links to the social media pages.
        include _footer
```

In order to preserve the "head" content in our files, we need to change a little bit the code in them, calling directly the "head" block, but this time using `block append head`, instead of just `block head`:

```pug
extends base
include _reviewCard

block append head

mixin overviewBox(label, text, icon)
    .overview-box__detail
        svg.overview-box__icon
            use(xlink:href=`/img/icons.svg#icon-${icon}`)
        span.overview-box__label= label
        span.overview-box__text= text

block content
    section.section-header
        .header__hero
            .header__hero-overlay &nbsp;
            img.header__hero-img(src=`/img/tours/${tour.imageCover}`, alt=`${tour.name}`)
```

Now, whatever we add to this block here will be appended to the content that is already on that block. We could have also used `preppend`, if we wanted to add content at the beginning of the block.

All that we need to do here is to add a new script, by adding a `script` element and specifying the "source" attribute:

```pug
extends base
include _reviewCard

block append head
    script(src='/js/mapbox.js')

mixin overviewBox(label, text, icon)
    .overview-box__detail
        svg.overview-box__icon
            use(xlink:href=`/img/icons.svg#icon-${icon}`)
        span.overview-box__label= label
        span.overview-box__text= text

block content
    section.section-header
        .header__hero
            .header__hero-overlay &nbsp;
            img.header__hero-img(src=`/img/tours/${tour.imageCover}`, alt=`${tour.name}`)

        .heading-box
            h1.heading-primary
                span= `${tour.name} tour`
            .heading-box__group
                .heading-box__detail
                    svg.heading-box__icon
                        use(xlink:href='/img/icons.svg#icon-clock')
                    span.heading-box__text= `${tour.duration} days`
                .heading-box__detail
                    svg.heading-box__icon
                        use(xlink:href='/img/icons.svg#icon-map-pin')
                    span.heading-box__text= tour.startLocation.description

    section.section-description
        .overview-box
            div
                .overview-box__group
                    h2.heading-secondary.ma-bt-lg Quick facts
                    - const date = tour.startDates[0].toLocaleString('en-us', { month: 'long', year: 'numeric' })
                    +overviewBox('Next date', date, 'calendar')
                    +overviewBox('Difficulty', tour.difficulty, 'trending-up')
                    +overviewBox('Participants', `${tour.maxGroupSize} people`, 'user')
                    +overviewBox('Rating', `${tour.ratingsAverage} / 5`, 'star')

                .overview-box__group
                    h2.heading-secondary.ma-bt-lg Your tour guides
                    each guide in tour.guides
                        .overview-box__detail
                            img.overview-box__img(src=`/img/users/${guide.photo}`, alt=`${guide.name}`)
                            - if (guide.role === 'lead-guide')
                                span.overview-box__label Lead guide
                            - if (guide.role === 'guide')
                                span.overview-box__label Tour guide
                            span.overview-box__text= guide.name

        .description-box
            h2.heading-secondary.ma-bt-lg= `About ${tour.name} tour`

            - const paragraphs = tour.description.split('\n')
            each paragraph in paragraphs
                p.description__text= paragraph

    section.section-pictures
        each img, i in tour.images
            .picture-box
                img.picture-box__img(src=`/img/tours/${img}`, alt=`The Park Camper Tour ${i+1}`, class=`picture-box__img--${i + 1}`)

    section.section-map
        #map

    section.section-reviews
        .reviews
            each review in tour.reviews
                +reviewCard(review)

    section.section-cta
        .cta
            .cta__img.cta__img--logo
                img(src='/img/logo-white.png', alt='Natours logo')
            img.cta__img.cta__img--1(src=`/img/tours/${tour.images[2]}`, alt='Tour picture')
            img.cta__img.cta__img--2(src=`/img/tours/${tour.images[1]}`, alt='Tour picture')
            .cta__content
                h2.heading-secondary What are you waiting for?
                p.cta__text= `${tour.duration} days. 1 adventure. Infinite memories. Make it yours today!`
                button.btn.btn--green.span-all-rows Book tour now!
```

By doing this we have injected the script into the "head" block already in our Base template. If we now load the page, we will see the message "Hello from the client side :D" logged to the console in the browser.

Once we have connected the script to the template, we can start working on it. The first thing we will need to do is to get access to the location data of the tour we want to display in the Javascript file. For that, we could do an AJAX request and get the data from thsa API. But that is not really necessary in this case, because in the Tour template we already have all the data about the tour itself. So we can put all that data into our HTML so that out JS script can read it from there.

We are going th expose the locations data as a string in the HTML. For that, we can move to the section with the class "section-map". This section already has a "div" element with the "map" class (with an ID):

```pug
    section.section-map
        #map
```

We can no specify a data attribute here. There is a trick in JS where we can specify a data attribute in HTML and read it in a very easy way. For that, we need to add `data-` followed by whatever we want to call it ("locations" in our case) and then assign that to `tour.locations`:

```pug
    section.section-map
        #map(data-locations=`${tour.locations}`)
```

Before doing that, we need to transform the original string into an array, using `JSON.stringify()` function:

```pug
    section.section-map
        #map(data-locations=`${JSON.stringify(tour.locations)}`)
```

> [!NOTE]  
> We cannot have arrays in HTML, only strings.

If we now reload tha page in the browser, we will see the huge string with the locations in the "div" element with the "map" class, containing all the tour locations data::

```html
<section class="section-map">
  <div
    id="map"
    data-locations='[{"type":"Point","coordinates":[-116.214531,51.417611],"_id":"5c88fa8cf4afda39709c2954","description":"Banff National Park","day":1},{"type":"Point","coordinates":[-118.076152,52.875223],"_id":"5c88fa8cf4afda39709c2953","description":"Jasper National Park","day":3},{"type":"Point","coordinates":[-117.490309,51.261937],"_id":"5c88fa8cf4afda39709c2952","description":"Glacier National Park of Canada","day":5}]'
  ></div>
</section>
```

Now we can get it very easily in our JS script. Whatever we put in a data attribiute like we have done before, will be stored into the `dataset` property (it will be `dataset.locations` in this case).

So we can create the "locations" variable, and assign it the content of `dataset.locations` on `document.getElementById('map')`. This will return a string, so we need to convert it back to JSON, using `JSON.parse()`:

```javascript
const locations = JSON.parse(document.getElementById('map').dataset.locations);
console.log(locations);
```

We can log "locations" to the console to chack that we have all the data we need in the browser. If we do so, we get an error:

```shell
mapbox.js:5 Uncaught TypeError: Cannot read properties of null (reading 'dataset')
```

This may be because by the time the script runs, the DOM is not completely loaded, and that is because we have added the script into the "header" element. We can fix it by changing it to the footer.

So we can add the script directly at the borrom of the Base template. We will have to remove it from the block append we did on the Tour template:

```javascript
doctype html
html
    head
        block head
            meta(charset='UTF-8')
            meta(name='viewport' content='width=device-width, initial-scale=1.0')
            link(rel='stylesheet' href='/css/style.css')
            link(rel='shortcut icon' type='image/png' href='/img/favicon.png')
            link(rel='stylesheet' href='https://fonts.googleapis.com/css?family=Lato:300,300i,700')
            title Natours | #{title}

    body
        // HEADER
        //- This is the header of the page. It contains the logo and the navigation bar.
        //- The header is fixed to the top of the page and is always visible.
        //- The header contains the logo, the navigation bar, and the search bar
        include _header

        // CONTENT
        //- This is the main content of the page. It contains the main heading, the subheading, and the call to action button.
        block content
            h1 This is a placeholder heading

        // FOOTER
        //- This is the footer of the page. It contains the copyright information and the links to the social media pages.
        include _footer

        script(src='/js/mapbox.js')
```

By doing this, we can now see the locations logged to the console in the browser.

We should also disable ESLint for "mapbox.js", because we have configured ESLint for NodeJS, so it will return a bunch of errors for this file. We can do so by adding `/* eslint-disable */` at the beginning of the file:

```javascript
/* eslint-disable */

const locations = JSON.parse(document.getElementById('map').dataset.locations);
console.log(locations);
```

# Lesson 187: Including a Map with Mapbox - Part 2

The first step for including a Mapbox map on our webpage is to create a free account on http://www.mapbox.com/. Once we have created the account, we need to look for the "Install the Maps SDK" option in the control panel.

We will find 2 different options: NPM and CDN. We will use CDN. The first step is to include the following files into the "head" element of our HTML file:

```html
<script src="https://api.mapbox.com/mapbox-gl-js/v3.12.0/mapbox-gl.js"></script>
<link
  href="https://api.mapbox.com/mapbox-gl-js/v3.12.0/mapbox-gl.css"
  rel="stylesheet"
/>
```

We will do it by appending them to the "head" block in the Tour template:

```pug
extends base
include _reviewCard

block append head
    //- script(src='/js/mapbox.js')
    script(src='https://api.mapbox.com/mapbox-gl-js/v3.12.0/mapbox-gl.js')
    link(href='https://api.mapbox.com/mapbox-gl-js/v3.12.0/mapbox-gl.css' rel='stylesheet')
```

The next step is to add the following JS code to the body of our "mapbox.js" file:

```javascript
mapboxgl.accessToken =
  'pk.eyJ1IjoiZmNvcGFkaWxsYSIsImEiOiJjbWMzbnF1MjMwM3g1Mm1xdm1xN3NhMmMwIn0.Ahm5QOQxX2qIpQLHj9jtOw';
const map = new mapboxgl.Map({
  container: 'map', // container ID
  style: 'mapbox://styles/mapbox/streets-v12', // style URL
  center: [-74.5, 40], // starting position [lng, lat]
  zoom: 9, // starting zoom
});
```

Where the "mapboxgl.accessToken" is pre-filled with the access token generated automatically by Mapbox when creating our account.

```javascript
/* eslint-disable */

const locations = JSON.parse(document.getElementById('map').dataset.locations);
console.log(locations);

mapboxgl.accessToken =
  'pk.eyJ1IjoiZmNvcGFkaWxsYSIsImEiOiJjbWMzbnF1MjMwM3g1Mm1xdm1xN3NhMmMwIn0.Ahm5QOQxX2qIpQLHj9jtOw';

const map = new mapboxgl.Map({
  container: 'map', // container ID
  style: 'mapbox://styles/mapbox/streets-v12', // style URL
  center: [-74.5, 40], // starting position [lng, lat]
  zoom: 9, // starting zoom
});
```

With this we should be good to go. Thi should in fact create a map and display it on our page. This is because the "container" property is set to "map", mesning that it will create a map an place it in a contained with the ID of "map".

If we reload the page directly, we will get an error message: `refused to load script https://api.mapbox.com/mapbox-gl-js/v1.11.1/mapbox-gl.js because it violates the following Content Security Policy directive: "script-src 'self'".Note that scrpt-src-selem was not explicitly set so ;script-scr' is used as a fallback`. It is related to some policy set in the response header that ca restrict the sources we can get from, which is the CSP (Content-Security-Policy). We can check it in the "inspect" panel, under the "network" tab. In order to solve this, we need to modify the header of the `getTour()` method in "viewsController.js", adding the following `.set()`:

```javascript
// GET THE TOUR DETAILS PAGE:
exports.getTour = catchAsync(async (req, res, next) => {
  // Get the data from the collection (tour, guides and reviews)
  const tour = await Tour.findOne({ slug: req.params.slug }).populate({
    path: 'reviews',
    fields: 'review rating user',
  });

  // Build the template

  // Render the template using the data from the collection
  res
    .status(200)
    .set(
      'Content-Security-Policy',
      "default-src 'self' https://*.mapbox.com ;base-uri 'self';block-all-mixed-content;font-src 'self' https: data:;frame-ancestors 'self';img-src 'self' data:;object-src 'none';script-src https://cdnjs.cloudflare.com https://api.mapbox.com 'self' blob: ;script-src-attr 'none';style-src 'self' https: 'unsafe-inline';upgrade-insecure-requests;"
    )
    .render('tour', {
      title: `${tour.name} Tour`, // Set the title dynamically
      tour, // Pass the tour data to the template
    });
});
```

Once we have done this, we can see a map displayed in the "map" container.

The next step is to change the map style, so it fits better with our webpage. For that, we need to go to the "Styleeditor" section in the Mapbox console. There we can find some default styles we can use. We are going to choose "Monochrome - Light" for this project. This will create a "style URL" we can use, replacing the default style:

```javascript
/* eslint-disable */

const locations = JSON.parse(document.getElementById('map').dataset.locations);
console.log(locations);

mapboxgl.accessToken =
  'pk.eyJ1IjoiZmNvcGFkaWxsYSIsImEiOiJjbWMzb2F4Ym4wNDU3Mm1xdnlycHAyZ2ViIn0.So_C7w1O5eAuNo0SfvskZA';

const map = new mapboxgl.Map({
  container: 'map', // container ID
  style: 'mapbox://styles/fcopadilla/cmc3pgvqd00xe01s92p923jju', // style URL
  center: [-74.5, 40], // starting position [lng, lat]
  zoom: 9, // starting zoom
});
```

> [!NOTE]  
> For coordinates, Mapbox works like MongoDB, requiring the longitude first and then the latitude.

There are some other properties we can set, for example `interactive: false` if we do not want the map to be interactive.

We do not want any of these options ("center", "zoom" or "interactive"), because we want to automatically figure out the position of the map based on our tour location points. So we are going to put all the location point in the map and allow Mapbox to figure out automatically the portion of the map to display to fit all of these points correctly.

The first thing we have to do is to create a "bounds" variable:

```javascript
/* eslint-disable */

// Get the locations from the HTML code:
const locations = JSON.parse(document.getElementById('map').dataset.locations);
console.log(locations);

// Use the Mapbox token:
mapboxgl.accessToken =
  'pk.eyJ1IjoiZmNvcGFkaWxsYSIsImEiOiJjbWMzb2F4Ym4wNDU3Mm1xdnlycHAyZ2ViIn0.So_C7w1O5eAuNo0SfvskZA';

// Include the map into the "map" container:
const map = new mapboxgl.Map({
  container: 'map', // container ID
  style: 'mapbox://styles/fcopadilla/cmc3pgvqd00xe01s92p923jju', // style URL
  center: [-74.5, 40], // starting position [lng, lat]
  zoom: 9, // starting zoom
});

// Define the "bounds" variable:
const bounds = new mapboxgl.LngLatBounds();
```

This "bounds" object is basically the area that will be displayed in the map. We will extend it with all the locations we have in our "locations" array. For that, we will loop over "locations", using `forEach()`. For each of the locations we want to add a marker.

For adding a marker we will have to create a new HTML element, using `document.createElement('div')` to create a new "div" element, and add it the "marker" class:

```javascript
// Define the "bounds" variable:
const bounds = new mapboxgl.LngLatBounds();

// Extend the "bounds" with the tour locations:
locations.forEach((loc) => {
  // Add a marker:
  const el = document.createElement('div');
  el.className = 'marker';
});
```

We already have the styles defined for this "marker" class in our CSS file:

```css
.marker {
  background-image: url('../img/pin.png');
  background-size: cover;
  width: 32px;
  height: 40px;
  cursor: pointer;
}
```

The marker itself is a custom image we have added, not really an element coming from Mapbox. This way we can really customise how our webpage looks like.

Now we have to actually create a new marker in Mapbox, using `new mapboxgl.Marker()`, and passing in an object of argument, including the element we just created ("el"), and the "anchor" property, which we will set to "bottom", meaning that it will be the bottom of the element (the pin) which will be located in the exact location.

Then, on the marker we can call a couple of methods:

- `setLngLat()`, to specify the coordinates of the point. We will set the value using `loc.coordinates`. `loc.coordinates` is an array of "longitude" and "latitude", which is exactly what Mapbox expects.
- `addTo()`, to add it to our "map" variable:

```javascript
// Define the "bounds" variable:
const bounds = new mapboxgl.LngLatBounds();

// Extend the "bounds" with the tour locations:
locations.forEach((loc) => {
  // Add a marker:
  const el = document.createElement('div');
  el.className = 'marker';

  new mapboxgl.Marker({
    element: el,
    anchor: 'bottom',
  })
    .setLngLat(loc.coordinates)
    .addTo(map);
});
```

Now, all we need to do to finish is to extend our bounds, using `bounds.extend(loc.coordinates)`:

```javascript
// Define the "bounds" variable:
const bounds = new mapboxgl.LngLatBounds();

// Extend the "bounds" with the tour locations:
locations.forEach((loc) => {
  // Create a marker:
  const el = document.createElement('div');
  el.className = 'marker';

  // Add the marker:
  new mapboxgl.Marker({
    element: el,
    anchor: 'bottom',
  })
    .setLngLat(loc.coordinates)
    .addTo(map);

  // Extend map bounds to include the current location:
  bounds.extend(loc.coordinates);
});
```

The last thing we need to do is to specify that the map fits the bounds, using the `fitBounds()` methon on map, and passing in the "bounds":

```javascript
// Define the "bounds" variable:
const bounds = new mapboxgl.LngLatBounds();

// Extend the "bounds" with the tour locations:
locations.forEach((loc) => {
  // Create a marker:
  const el = document.createElement('div');
  el.className = 'marker';

  // Add the marker:
  new mapboxgl.Marker({
    element: el,
    anchor: 'bottom',
  })
    .setLngLat(loc.coordinates)
    .addTo(map);

  // Extend map bounds to include the current location:
  bounds.extend(loc.coordinates);
});

// Make the map fit the bounds:
map.fitBounds(bounds);
```

If we test this on the browser, we will already see the markers. Due to the design of the page, there is some overlapping of elements, and some of the markers are not visible. We can fix it by manually adding some padding to them. For that, we can add an options object to the `fitBounds()` method:

```javascript
// Define the "bounds" variable:
const bounds = new mapboxgl.LngLatBounds();

// Extend the "bounds" with the tour locations:
locations.forEach((loc) => {
  // Create a marker:
  const el = document.createElement('div');
  el.className = 'marker';

  // Add the marker:
  new mapboxgl.Marker({
    element: el,
    anchor: 'bottom',
  })
    .setLngLat(loc.coordinates)
    .addTo(map);

  // Extend map bounds to include the current location:
  bounds.extend(loc.coordinates);
});

// Make the map fit the bounds:
map.fitBounds(bounds, {
  padding: {
    top: 200,
    bottom: 200,
    left: 100,
    right: 100,
  },
});
```

We can still improve the map a bit, because right now we cannot know anything about the locations displayed on the map. We want to add a pop-up in each one of them, which displays information about the location. We can do that by using `new mapboxgl.Popup()` and then specifying its coordinates, and define its HTML. We can do it using the `setHTML()` method, which will then allow us to add some content into that HTML, passing in a template string to it, with the HTML code we want to add (a paragraph with the day of the trip in which we are going to be at that location, and the name of the location). The last thing to do is to finally add the pop-up to the map:

```javascript
// Define the "bounds" variable:
const bounds = new mapboxgl.LngLatBounds();

// Extend the "bounds" with the tour locations:
locations.forEach((loc) => {
  // Create a marker:
  const el = document.createElement('div');
  el.className = 'marker';

  // Add the marker:
  new mapboxgl.Marker({
    element: el,
    anchor: 'bottom',
  })
    .setLngLat(loc.coordinates)
    .addTo(map);

  // Add a pop-up with info:
  new mapboxgl.Popup()
    .setLngLat(loc.coordinates)
    .setHTML(`<p>Day ${loc.day}: ${loc.description}</p>`)
    .addTo(map);

  // Extend map bounds to include the current location:
  bounds.extend(loc.coordinates);
});
```

At this point, the pop-ups will be displayed directly in the map, on top of the markers. We can fix that by using an "offset" property. We can pass in that options into the `Popup()` method:

```javascript
// Define the "bounds" variable:
const bounds = new mapboxgl.LngLatBounds();

// Extend the "bounds" with the tour locations:
locations.forEach((loc) => {
  // Create a marker:
  const el = document.createElement('div');
  el.className = 'marker';

  // Add the marker:
  new mapboxgl.Marker({
    element: el,
    anchor: 'bottom',
  })
    .setLngLat(loc.coordinates)
    .addTo(map);

  // Add a pop-up with info:
  new mapboxgl.Popup({
    offset: 30,
  })
    .setLngLat(loc.coordinates)
    .setHTML(`<p>Day ${loc.day}: ${loc.description}</p>`)
    .addTo(map);

  // Extend map bounds to include the current location:
  bounds.extend(loc.coordinates);
});
```

There are many other options we could add to the map, like connecting the locations with straight lines, or displaying the actual itinerary, using "directions".

Now the last thing to do is to disable the "zoom" feature, to avoid zooming in or out in the map when the user is trying to scrollaup or down the webpage. We have to do that in the map defnition, setting the "scrollZoom" property to "false" in the options object we pass in to the `mapboxgl.Map()` method:

```javascript
// Include the map into the "map" container:
const map = new mapboxgl.Map({
  container: 'map', // container ID
  style: 'mapbox://styles/fcopadilla/cmc3pgvqd00xe01s92p923jju', // style URL
  center: [-74.5, 40], // starting position [lng, lat]
  zoom: 9, // starting zoom
  scrollZoom: false,
});
```

Now, when scroll over the map, it wil not zoom in or out, but continue with the scrolling.

# Lesson 188: Building the Login Screen

Now we are going to build the page that will allow existing users to log into their accounts on the webpage. For that, we will need to:

- Create the `/login` route
- Create the "getLoginForm" controller
- Create a Pug template (this time it will contain just static HTML, with no variables)

The first step is to create the `/login` route, in the "viewRoutes.js" file:

```javascript
const express = require('express');
const viewController = require('../controllers/viewController');

// CREATE THE ROUTER:
const router = express.Router();

// ROUTES FOR THE VIEW PAGES:
router.get('/', viewController.getOverview); // Overview page
router.get('/tour/:slug', viewController.getTour); // Tour details page
router.get('/login', viewController.getLoginForm); // Login page

// EXPORT THE ROUTER:
module.exports = router;
```

Where "getLoginForm" is the view controller we are going to create next, in the "viewController.js" file. Since all we want to render is a static page, there is no need of asynchronous behaviour, or passing in "next". We will just render a "login" template (and we want to give it sa custom title, "Log into your account"):

```javascript
// GET THE LOGIN PAGE:
exports.getLoginForm = (req, res) => {
  // Render the template:
  res.status(200).render('login', {
    title: 'Log into your account',
  });
};
```

Now we have to create the "login" template, based on the "loginTemplate.pug" file in the "dev-data" folder. For that, we will create the "logon.pug" file in the "views" folder. In there, we will extend the Base template, and include the code from "logonTemplate.pug" under `block content`:

```pug
extends base

block content
    main.main
        .login-form
            h2.heading-secondary.ma-bt-lg Log into your account
            form.form
                .form__group
                    label.form__label(for='email') Email address
                    input#email.form__input(type='email', placeholder='you@example.com', required)
                .form__group.ma-bt-md
                    label.form__label(for='password') Password
                    input#password.form__input(type='password', placeholder='••••••••', required, minlength='8')
                .form__group
                    button.btn.btn--green Login
```

After doing this, we need to add a link to the login page, so that we can actually access it. That will be on the "Log in" button on the header:

```pug
header.header
    nav.nav.nav--tours
        a.nav__el(href='/') All tours
    .header__logo
        img(src='/img/logo-white.png' alt='Natours logo')
    nav.nav-nav--user
        //- a.nav__el(href='#') My bookings
        //- a.nav__el(href='#')
        //-     img(src='img/user.jpg' alt='User photo' class='nav__user-img')
        //-     span Jonas
        button.nav__el Log in
        button.nav__el.nav__el--cta Sign up
```

Right now both "Log in" and "Sign up" are modelled using `button` elements. With this we cannot specify the `href` attribute. We will need to change to real links, using `a` elements:

```pug
header.header
    nav.nav.nav--tours
        a.nav__el(href='/') All tours
    .header__logo
        img(src='/img/logo-white.png' alt='Natours logo')
    nav.nav-nav--user
        //- a.nav__el(href='#') My bookings
        //- a.nav__el(href='#')
        //-     img(src='img/user.jpg' alt='User photo' class='nav__user-img')
        //-     span Jonas
        a.nav__el(href='/login') Log in
        a.nav__el.nav__el--cta(href='#') Sign up
```

With this, we can access the "Log in" by hitting the "Log in" link in the header. Of course, nothing happens yet when we send the form, for that we still need to implement the Loggin in functionality, calling our API endpoint.

# Lesson 189: Logging in Users with Our API - Part 1

For the log in functionality, we will use our log in API. There is a lot of work to do in order to make the frontend interact with the backend.

We are going to allow users to log into their accounts by making an HTTP request (or an AJAX call) to the "log in" endpoint in our API, using the data that the user provided in the form. The backend will then send back a cookie which will automatically be stored in the browser, and that will be sent back with each subsequent request.

Since we will do this HTTP request from the browser, we will be working on client-side Javascript code. So the first thing to do is to create the "login.js" file in the "public/js" folder.

In there, we will start by creating an event listener listening for the "submit" event on our "Log in" form:

```javascript
// Listen to the "submit" event in the Log in form:
document.querySelector('.form').addEventListener('submit', (e) => {});
```

The first thing we are going to add to the callback finction is to add `e.prevetDefault()`, in order to prevent the form from reloading any other page:

```javascript
// Listen to the "submit" event in the Log in form:
document.querySelector('.form').addEventListener('submit', (e) => {
  // Prevent form default behaviour:
  e.preventDefault();
});
```

The next step is to get the user's email and password from the form. They are in the elements with the id of "email" and "password":

```javascript
/* eslint-disable */

// Listen to the "submit" event in the Log in form:
document.querySelector('.form').addEventListener('submit', (e) => {
  // Prevent form default behaviour:
  e.preventDefault();

  // Get email and password from the form:
  const email = document.getElementById('email').value;
  const password = document.getElementById('password').value;
});
```

Now we are going to create the "login" function, that will accept an email and password as arguments. This function will be responsible for the actual logging in. the first thing we are going to do is to check if the code is working, so we are going to create an alert that will display the email and password values:

```javascript
/* eslint-disable */

// Login function:
const login = (email, password) => {
  alert(email, password);
};

// Listen to the "submit" event in the Log in form:
document.querySelector('.form').addEventListener('submit', (e) => {
  // Prevent form default behaviour:
  e.preventDefault();

  // Get email and password from the form:
  const email = document.getElementById('email').value;
  const password = document.getElementById('password').value;

  // Call the "login" function:
  login(email, password);
});
```

In order to make this work, we need to include this script into the Login template:

```pug
extends base

block content
    main.main
        .login-form
            h2.heading-secondary.ma-bt-lg Log into your account
            form.form
                .form__group
                    label.form__label(for='email') Email address
                    input#email.form__input(type='email', placeholder='you@example.com', required)
                .form__group.ma-bt-md
                    label.form__label(for='password') Password
                    input#password.form__input(type='password', placeholder='••••••••', required, minlength='8')
                .form__group
                    button.btn.btn--green(type='submit') Login

    script(src='/js/login.js')
```

If we now fill in the email and password and submit the form, we will be able to see the alert window.

We can now implement the login functionality. In order to do the HTTP request for the login we are going to use a popular library, called "Axios". For now we will use CDN (we wiil download and bundle it laer on). For that, we need to get the CDN script from the Axios webpage.

We then paste the link in our scripts list on the "login.pug" template:

```pug
extends base

block content
    main.main
        .login-form
            h2.heading-secondary.ma-bt-lg Log into your account
            form.form
                .form__group
                    label.form__label(for='email') Email address
                    input#email.form__input(type='email', placeholder='you@example.com', required)
                .form__group.ma-bt-md
                    label.form__label(for='password') Password
                    input#password.form__input(type='password', placeholder='••••••••', required, minlength='8')
                .form__group
                    button.btn.btn--green(type='submit') Login

    scipt(src='https://cdnjs.cloudflare.com/ajax/libs/axios/1.10.0/esm/axios.min.js')
    script(src='/js/login.js')
```

This will expose an "Axios" object to the global scope which we can then use in our `login()` function on the "login.js" file. We can then use `axios()` and passs an options object for our request:

- Method, which we will set to "POST".
- URL, which we can take from Postman ("http://127.0.0.1/api/v1/users/login").
- Data: we need to specify the data we will send along the request in the body, as an object. This will include the email and password the user has inserted in the form.

```javascript
// Login function:
const login = (email, password) => {
  axios({
    method: 'POST',
    url: 'http://127.0.0.1:3000/api/v1/users/login',
    data: {
      email: email,
      password: password,
    },
  });
};
```

We can simplify this taking advantage of the parameters being named the same as the name of the properties ("email", "password"):

```javascript
// Login function:
const login = (email, password) => {
  axios({
    method: 'POST',
    url: 'http://127.0.0.1:3000/api/v1/users/login',
    data: {
      email,
      password,
    },
  });
};
```

Axios will then return a promise, so we need to use "async/await" in order to wait for the value to come back and save the result to the "res" variable. We can take a look to the result by logging it to the console:

```javascript
// Login function:
const login = async (email, password) => {
  // Make request to "login" API endpoint:
  const res = await axios({
    method: 'POST',
    url: 'http://127.0.0.1:3000/api/v1/users/login',
    data: {
      email: email,
      password: password,
    },
  });
  console.log(res);
};
```

Axios will throw an error whenever we get an error back from our endpoint. For instance, if we pass in a wrong password, the API endpoint will send back a 403 error. Then, Axios will trigger an error as well. With that, we can use a "try/catch" block.

We will also log the email and password to the console, just be sure:

```javascript
// Login function:
const login = async (email, password) => {
  console.log(email, password);
  // Make request to "login" API endpoint:
  try {
    const res = await axios({
      method: 'POST',ction
      url: 'http://127.0.0.1:3000/api/v1/users/login',
      data: {
        email: email,
        password: password,
      },
    });
    console.log(res);
  } catch (err) {
    console.log(err.response.data);
  }
};
```

In order to make this work we need to modify the "viewController.js" file again, adding a new content security policy to the `getLoginForm()` handler function:

```javascript
// GET THE LOGIN PAGE:
exports.getLoginForm = (req, res) => {
  // Render the template:
  res
    .status(200)
    .set('Content-Security-Policy', "connect-src 'self' http://127.0.01:3000/")
    .render('login', {
      title: 'Log into your account',
    });
};
```

We can now test this in the browser, inputting correct and incorrect passwords. If we input an incorrect password, we get the "401" error logged to the console:

```shell
{status: 'fail', error: {…}, message: 'Incorrect email or password', stack: 'Error: Incorrect email or password\n    at /Users/f…natours/curro/controllers/authController.js:76:17'}
error: {statusCode: 401, status: 'fail', isOperational: true}
message: "Incorrect email or password"
stack: "Error: Incorrect email or password\n    at /Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/controllers/authController.js:76:17"
status: "fail"
```

If we input the correct email and password, we will get a "200 OK" status, along the following logged to the console:

```shell
{data: {…}, status: 200, statusText: 'OK', headers: {…}, config: {…}, …}
config: {transformRequest: {…}, transformResponse: {…}, timeout: 0, xsrfCookieName: 'XSRF-TOKEN', adapter: ƒ, …}
data:
    data: {user: {…}}
    status: "sucess"
    token: "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjVjOGExZDViMDE5MGIyMTQzNjBkYzA1NyIsImlhdCI6MTc1MTIxMDU1MiwiZXhwIjoxNzU4OTg2NTUyfQ.hUmhXNgat_BSRM43ThtcKG3piYUanLAGypJiKkLvzEw"
    [[Prototype]]: Object
headers: {connection: 'keep-alive', content-length: '350', content-security-policy: "default-src 'self';base-uri 'self';font-src 'self'… https: 'unsafe-inline';upgrade-insecure-requests", content-type: 'application/json; charset=utf-8', cross-origin-opener-policy: 'same-origin', …}
request: XMLHttpRequest {readyState: 4, timeout: 0, withCredentials: false, upload: XMLHttpRequestUpload, onreadystatechange: ƒ, …}
status: 200
statusText: "OK"
```

We can see the JWT has been generated and stored in our browser "Cookies" warehouse. The browser will now send this cookie along with every new request. We can see this in action in our backend.

In order to access to the cookies that are in any request in Express we need to install a certain middleware, called "cookie-parser". We can do that installing the package from NPM:

```shell
npm i cookie-parser
```

After installing it, we wull be able to see it in our "package.json" file:

```json
{
  "name": "natours",
  "version": "1.0.0",
  "description": "Learning node, express and mongoDB",
  "main": "app.js",
  "scripts": {
    "start:dev": "nodemon server.js",
    "start:prod": "NODE_ENV=production nodemon server.js",
    "debug": "ndb server.js"
  },
  "author": "Curro Padilla",
  "license": "ISC",
  "dependencies": {
    "bcryptjs": "^2.4.3",
    "cookie-parser": "^1.4.7",
    "dotenv": "^16.4.5",
    "express": "^4.19.2",
    "express-mongo-sanitize": "^2.2.0",
    "express-rate-limit": "^7.4.1",
    "helmet": "^8.0.0",
    "hpp": "^0.2.3",
    "jsonwebtoken": "^9.0.2",
    "mongoose": "^5.13.22",
    "morgan": "^1.10.0",
    "nodemailer": "^6.9.15",
    "pug": "^3.0.3",
    "slugify": "^1.6.6",
    "validator": "^13.12.0",
    "xss-clean": "^0.1.4"
  },
  "devDependencies": {
    "eslint": "^8.57.0",
    "eslint-config-airbnb": "^19.0.4",
    "eslint-config-prettier": "^9.1.0",
    "eslint-plugin-import": "^2.29.1",
    "eslint-plugin-jsx-a11y": "^6.8.0",
    "eslint-plugin-node": "^11.1.0",
    "eslint-plugin-prettier": "^5.1.3",
    "eslint-plugin-react": "^7.34.2",
    "prettier": "^3.3.0"
  }
}
```

The "cookie-parser" package will parse all the cookies from the incoming requests. In order to use we will need to require it in our "app.js" file:

```javascript
const path = require('path');
const express = require('express');
const morgan = require('morgan');
const rateLimit = require('express-rate-limit');
const helmet = require('helmet');
const mongoSanitize = require('express-mongo-sanitize');
const xss = require('xss-clean');
const hpp = require('hpp');
const cookieParser = require('cookie-parser');

const AppError = require('./utils/appError');
const globalErrorHandler = require('./controllers/errorController');
const tourRouter = require('./routes/tourRoutes');
const userRouter = require('./routes/userRoutes');
const reviewRouter = require('./routes/reviewRoutes');
const viewRouter = require('./routes/viewRoutes');
```

And we can then use it, close to the "Body parser":

```javascript
// Body parser (reading data from the body into 'req.body'):
app.use(express.json({ limit: '10kb' }));
app.use(cookieParser());
```

Those two ones are very similar: one parses the data from the body, and the other the data from the cookies. Now, we can use it in our test middleware, logging to the console `req.cookies`, so that the cookies are displayed to the console on every request:

```javascript
// Test middleware:
app.use((req, res, next) => {
  req.requestTime = new Date().toISOString();
  console.log(req.cookies);

  next();
});
```

If we now reload this page (or any othe page from the project), we will see the "jwt" cookie (along with any others if there were any) logged to the console:

```shell
{
  jwt: 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjVjOGExZDViMDE5MGIyMTQzNjBkYzA1NyIsImlhdCI6MTc1MTIxMDU1MiwiZXhwIjoxNzU4OTg2NTUyfQ.hUmhXNgat_BSRM43ThtcKG3piYUanLAGypJiKkLvzEw'
}
Query took 143 miliseconds
GET / 200 329.547 ms - 13396
```

So we can now use this to protect our routes. But before doing that we need to add that in our "authController.js" file:

Right now we are just reading the JWT from the authorisation header, and only if it starts with "Bearer":

```javascript
// CHECK AUTHORISED USERS FOR PROTECTED ROUTES:
exports.protect = catchAsync(async (req, res, next) => {
  // 1. Get the token and check if it is there:
  let token;
  if (
    req.headers.authorization &&
    req.headers.authorization.startsWith('Bearer')
  ) {
    token = req.headers.authorization.split(' ')[1];
  }

  if (!token) {
    return next(
      new AppError('You are not logged in! Please log in to get access.', 401)
    );
  }
  // 2. Verification of the token:
  const decoded = await promisify(jwt.verify)(token, process.env.JWT_SECRET);

  // 3. Check if the user still exists:
  const currentUser = await User.findById(decoded.id);
  if (!currentUser) {
    return next(
      new AppError(
        'The user belonging to this token does no longer exist"',
        401
      )
    );
  }

  // 4. Check if the user changed his password after the token was issued:
  if (currentUser.changedPasswordAfter(decoded.iat)) {
    return next(
      new AppError('User recently changed password! Please log in again', 401)
    );
  }

  // Grant access to protected route:
  req.user = currentUser;
  next();
});
```

But now we also want to read the JWT from a cookie. We can add an `else if` block for that. If there is no Bearer token in the authorisation header, we will check if there is a cookie called "jwt" coming with the request, and then we will assing its value to the "token" variable:

```javascript
// CHECK AUTHORISED USERS FOR PROTECTED ROUTES:
exports.protect = catchAsync(async (req, res, next) => {
  // 1. Get the token and check if it is there:
  let token;
  if (
    req.headers.authorization &&
    req.headers.authorization.startsWith('Bearer')
  ) {
    token = req.headers.authorization.split(' ')[1];
  } else if (req.cookies.jwt) {
    token = req.cookies.jwt;
  }

  if (!token) {
    return next(
      new AppError('You are not logged in! Please log in to get access.', 401)
    );
  }
  // 2. Verification of the token:
  const decoded = await promisify(jwt.verify)(token, process.env.JWT_SECRET);

  // 3. Check if the user still exists:
  const currentUser = await User.findById(decoded.id);
  if (!currentUser) {
    return next(
      new AppError(
        'The user belonging to this token does no longer exist"',
        401
      )
    );
  }

  // 4. Check if the user changed his password after the token was issued:
  if (currentUser.changedPasswordAfter(decoded.iat)) {
    return next(
      new AppError('User recently changed password! Please log in again', 401)
    );
  }

  // Grant access to protected route:
  req.user = currentUser;
  next();
});
```

For this we will need to require the "cookie-parser" package first in this file:

```javascript
const crypto = require('crypto');
const cookieParser = require('cookie-parser');
const { promisify } = require('util');
const jwt = require('jsonwebtoken');
const User = require('../models/userModel');
const catchAsync = require('../utils/catchAsync');
const AppError = require('../utils/appError');
const sendEmail = require('../utils/email');
```

With this we are also able to authenticate users based on tokens sent via cookies, and not only the authorisation header.

In order to test this, we can protect on of our view routes. We will need to require "authController.js" in our "viewRoutes.js" file, and then protect the "tour details" route (for testing purposes only):

```javascript
const express = require('express');
const viewController = require('../controllers/viewController');
const authController = require('../controllers/authController');

// CREATE THE ROUTER:
const router = express.Router();

// ROUTES FOR THE VIEW PAGES:
router.get('/', viewController.getOverview); // Overview page
router.get('/tour/:slug', authController.protect, viewController.getTour); // Tour details page
router.get('/login', viewController.getLoginForm); // Login page

// EXPORT THE ROUTER:
module.exports = router;
```

This way, we can access the tours details if the user is logged in. In order to test this, we need to delete the cookie from the browser and try to access the details page for any of the tours. If we do so, we get the following error message in the browser:

```json
{
    "status":"fail",
    "error":{
            "statusCode":401,
            "status":"fail",
            "isOperational":true},
            "message":"You are not logged in! Please log in to get access."
            "stack": ...
            },
}
```

If we then log in (and thus get a "jwt" cookie again) and try to access the tour details page, we will be able to do so.

# Lesson 190: Logging in Users with Our API - Part 2

Ideally, when a user is logged in, we will not want to display the "Log In" and "Sign Up" buttons, but some user menu or a picture of the logged in user, showing that the user is actually logged in. So we are going to render theses buttons conditionally:

- We want to render the "Log in" and "Sign up" buttons whenever the user is not logged in.
- When the user is logged in, we want to render a user menu and a "Log out" button.

This kind of rendering should happen on the backend (on one of our pug templates). We will need to create a new middleware function in order to know when a user is logged in. Our "protect" middleware already does something similar, but it only works for protected routes. Our new middleware will be running on each and every request on our rendered website.

We will implement this in the "authController.js" file. Since it is very similar to the "protect" middleware, we will start by copying it and then we will add some modifications. The new middleware function will be called "isLoggedIn":

```javascript
// CHECK IF THERE IS A LOGGED IN USER:
exports.isLoggedIn = catchAsync(async (req, res, next) => {
  // 1. Get the token and check if it is there:
  let token;
  if (
    req.headers.authorization &&
    req.headers.authorization.startsWith('Bearer')
  ) {
    token = req.headers.authorization.split(' ')[1];
  } else if (req.cookies.jwt) {
    token = req.cookies.jwt;
  }

  if (!token) {
    return next(
      new AppError('You are not logged in! Please log in to get access.', 401)
    );
  }
  // 2. Verification of the token:
  const decoded = await promisify(jwt.verify)(token, process.env.JWT_SECRET);

  // 3. Check if the user still exists:
  const currentUser = await User.findById(decoded.id);
  if (!currentUser) {
    return next(
      new AppError(
        'The user belonging to this token does no longer exist"',
        401
      )
    );
  }

  // 4. Check if the user changed his password after the token was issued:
  if (currentUser.changedPasswordAfter(decoded.iat)) {
    return next(
      new AppError('User recently changed password! Please log in again', 401)
    );
  }

  // Grant access to protected route:
  req.user = currentUser;
  next();
});
```

This middleware is only intended for rendered pages, and we are not protecting any route. So there it will never return an error. Our token should come from the cookies, so we can delete the part in which we check if there is a JWT in the request headers.

We can actually change the `if` block so that all the code is run only if there is a token. If there is a token in the cookies:

1. We need to verify the token.
2. We need to check if the user still exists. In this step we need to change the code so that we do not return any errors. We will simply move on to the next middleware, but nothing else will happen.
3. We need to check if the user recently changed his password. Again, if that is the case, we will simply move on to the next middleware, without returning any error.
4. Then, if everything else is correct, it means there is a logged in user. In this case, we want to make this user accessible to our templates. For that, we can use `res.locals` and then put any variable in there. Pug templates will get access to `res.locals`, and whatever we put htere will be a variable inside these templates.

We also need to call `next()` outside of the `if` block, in case there is no "jwt" cookie:

```javascript
// CHECK IF THERE IS A LOGGED IN USER:
exports.isLoggedIn = catchAsync(async (req, res, next) => {
  // If there is a "jwt" cookie:
  if (req.cookies.jwt) {
    // 1. Verify the token:
    const decoded = await promisify(jwt.verify)(
      req.cookies.jwt,
      process.env.JWT_SECRET
    );

    // 2. Check if the user still exists:
    const currentUser = await User.findById(decoded.id);
    if (!currentUser) {
      return next();
    }

    // 3. Check if the user changed his password after the token was issued:
    if (currentUser.changedPasswordAfter(decoded.iat)) {
      return next();
    }

    // 4. Add the logged in user to the browser local variables:
    res.locals.user = currentUser;
    next();
  }

  // If there is no "jwt" cookie, go to the next middleware:
  next();
});
```

This is like passing data into our templates using the `render()` function. We have to access this specific data in the header ("\_header.pug"), where this navigation will be.

Before doing any change in the template, we need to add it to the routes, in the "viewRoutes.js" file. We want it to aply to al the routes, so we can do as we did before for the protected routes, adding the call to the `isLoggedIn()` middleware before the "routes" block. This way it will be put in the middleware stack for each and every request that comes in:

```javascript
const express = require('express');
const viewController = require('../controllers/viewController');
const authController = require('../controllers/authController');

// CREATE THE ROUTER:
const router = express.Router();

// CHECK IF THE USER IS LOGGED IN:
router.use(authController.isLoggedIn);

// ROUTES FOR THE VIEW PAGES:
router.get('/', viewController.getOverview); // Overview page
router.get('/tour/:slug', viewController.getTour); // Tour details page
router.get('/login', viewController.getLoginForm); // Login page

// EXPORT THE ROUTER:
module.exports = router;
```

We are ready to use this in the "\_header.pug" template. We can use a conditional for that. Conditional in Pug work for very simple stuff, like this:

```pug
header.header
    nav.nav.nav--tours
        a.nav__el(href='/') All tours
    .header__logo
        img(src='/img/logo-white.png' alt='Natours logo')
    nav.nav-nav--user
        if user
            a.nav__el(href='#') My bookings
            a.nav__el(href='#')
                img(src='img/user.jpg' alt='User photo' class='nav__user-img')
                span Jonas
        else
            a.nav__el(href='/login') Log in
            a.nav__el.nav__el--cta(href='#') Sign up
```

Instead of "My bookings", we want to display "Log out", and we also have a special class for it "nav\_\_el--logout". we do not want the `href` attribute in there any more.

Instead of "Jonas", we want the name of the user, which is `user.name`. In fact, we only need the first name. So we are going to split the name using spaces, and then we will keep the first element of the resulting array.

For the user picture, we also want to use the photo of the logged in user. We can use a string literal for that:

```pug
header.header
    nav.nav.nav--tours
        a.nav__el(href='/') All tours
    .header__logo
        img(src='/img/logo-white.png' alt='Natours logo')
    nav.nav.nav--user
        if user
            a.nav__el.nav__el--logout Log out
            a.nav__el(href='#')
                img(src=`img/users/${user.photo}` alt=`Photo of ${user.name}` class='nav__user-img')
                span= user.name.split(" ")[0]
        else
            a.nav__el(href='/login') Log in
            a.nav__el.nav__el--cta(href='#') Sign up
```

We are ready to test this out. The functionality works OK when we log in a user and reload the "Log in" page: we see the header changes. And it changes back if we delete the "jwt" cookie. But we get a 404 error when we log in a user and try to load any other user. The error is due to the new middleware, because when we comment it, all the pages are rendered properly.

The error is due to the way we have called `next()` in the last step: we have simply called `next()`, while we should have used `return next()` instead. By not doing that, we were calling `next()` twice (one within the `if` clause, and one after exiting it). We can only call `next()` once. So we should change the code like:

```javascript
// CHECK IF THERE IS A LOGGED IN USER:
exports.isLoggedIn = catchAsync(async (req, res, next) => {
  // If there is a "jwt" cookie:
  if (req.cookies.jwt) {
    // 1. Verify the token:
    const decoded = await promisify(jwt.verify)(
      req.cookies.jwt,
      process.env.JWT_SECRET
    );

    // 2. Check if the user still exists:
    const currentUser = await User.findById(decoded.id);
    if (!currentUser) {
      return next();
    }

    // 3. Check if the user changed his password after the token was issued:
    if (currentUser.changedPasswordAfter(decoded.iat)) {
      return next();
    }

    // 4. Add the logged in user to the browser local variables:
    res.locals.user = currentUser;
    return next();
  }

  // If there is no "jwt" cookie, go to the next middleware:
  next();
});
```

Once we have fixed this, we now want to display an alert and send the user back to the "Home" page some time after the user has been successfully logged in. We are going to add those to the `login` function.

We only want to display the alert and re-direct the user when we get a successful login, so we can create an `if` block for that, with the logical condition `res.data.status === 'success'`. We can use a simple JS alert for that:

```javascript
// Login function:
const login = async (email, password) => {
  // Make request to "login" API endpoint:
  try {
    // API request:
    const res = await axios({
      method: 'POST',
      url: 'http://127.0.0.1:3000/api/v1/users/login',
      data: {
        email,
        password,
      },
    });

    // Display an alert and navigate to the "Home" window if success:
    if (res.data.status === 'success') {
      alert('Logged in successfully!');
    }
  } catch (err) {
    console.log(err.response.data);
  }
};
```

Then, we want to navigate to the "Home" page after 1.5 seconds:

```javascript
// Login function:
const login = async (email, password) => {
  // Make request to "login" API endpoint:
  try {
    // API request:
    const res = await axios({
      method: 'POST',
      url: 'http://127.0.0.1:3000/api/v1/users/login',
      data: {
        email,
        password,
      },
    });

    // Display an alert and navigate to the "Home" window if success:
    if (res.data.status === 'success') {
      alert('Logged in successfully!');
      window.setTimeout(() => {
        location.assign('/');
      }, 1500);
    }
  } catch (err) {
    console.log(err.response.data);
  }
};
```

Then, in case we are not successfull, we want to raise an alert, displaying the error message:

```javascript
// Login function:
const login = async (email, password) => {
  // Make request to "login" API endpoint:
  try {
    // API request:
    const res = await axios({
      method: 'POST',
      url: 'http://127.0.0.1:3000/api/v1/users/login',
      data: {
        email,
        password,
      },
    });

    // Display an alert and navigate to the "Home" window if success:
    if (res.data.status === 'success') {
      alert('Logged in successfully!');
      window.setTimeout(() => {
        location.assign('/');
      }, 1500);
    }
  } catch (err) {
    // Display an alert with the error message:
    alert(err.response.data.message);
  }
};
```

# Lesson 191: Logging in Users with Our API - Part 3

We can now improve the alert we will display when the user successfully logs in (instead of the JS `alert`). We will create a new JS file for that, called "alerts.js".

## Bundling the frontend Javascript together

Before moving on, we need to think about our front-end architecture: we are creating a lot of JS files in the project, and includeing all of them into all our pages is not a good practice. We should have a big JS file that includes all the code. In modern JS front-end development we use "**module bundlers**" for that.

The most popular module bundler is **Webpack**. But it is quite complicated to setup, and it usually ends up creating issues. Because of that, we will use **Parcel** for this project. We can install it to our project using NPM (as a "dev" dependency, because it is a development tool):

```shell
npm i parcel-bundler
```

Once the installation is complete, we will be able to see it on our "package.json" file:

```json
{
  "name": "natours",
  "version": "1.0.0",
  "description": "Learning node, express and mongoDB",
  "main": "app.js",
  "scripts": {
    "start:dev": "nodemon server.js",
    "start:prod": "NODE_ENV=production nodemon server.js",
    "debug": "ndb server.js"
  },
  "author": "Curro Padilla",
  "license": "ISC",
  "dependencies": {
    "bcryptjs": "^2.4.3",
    "cookie-parser": "^1.4.7",
    "dotenv": "^16.4.5",
    "express": "^4.19.2",
    "express-mongo-sanitize": "^2.2.0",
    "express-rate-limit": "^7.4.1",
    "helmet": "^8.0.0",
    "hpp": "^0.2.3",
    "jsonwebtoken": "^9.0.2",
    "mongoose": "^5.13.22",
    "morgan": "^1.10.0",
    "nodemailer": "^6.9.15",
    "pug": "^3.0.3",
    "slugify": "^1.6.6",
    "validator": "^13.12.0",
    "xss-clean": "^0.1.4"
  },
  "devDependencies": {
    "eslint": "^8.57.0",
    "eslint-config-airbnb": "^19.0.4",
    "eslint-config-prettier": "^9.1.0",
    "eslint-plugin-import": "^2.29.1",
    "eslint-plugin-jsx-a11y": "^6.8.0",
    "eslint-plugin-node": "^11.1.0",
    "eslint-plugin-prettier": "^5.1.3",
    "eslint-plugin-react": "^7.34.2",
    "parcel-bundler": "^1.12.5",
    "prettier": "^3.3.0"
  }
}
```

In order to use Parcel, we need to add some scripts to our "package.json" file:

1. The first one is called "watch:js", which will use the `watch` Parcel command. It will look at a defined JS file ("index.js" in our case) and see if something changes. We need to specify the file to watch and the directory where the final bundle file will be stored: `"watch:js": "parcel watch ./public/js/index.js --out-dir ./public/js --out-file bundle.js"`. Whenever something changes on "index.js" or any of its dependencies, the script will bundle all of the files together again into the "bundle.js" file.

> [!NOTE]  
> Many times we will have different folders for development and the output. But in this case, since it is a very simple architecture, we will put the bundle file in the same directory as the development files.

2. We will also need a final "production" script, which we will run when we are really finished. We will define it later in the project.

```json
{
  "name": "natours",
  "version": "1.0.0",
  "description": "Learning node, express and mongoDB",
  "main": "app.js",
  "scripts": {
    "start:dev": "nodemon server.js",
    "start:prod": "NODE_ENV=production nodemon server.js",
    "debug": "ndb server.js",
    "watch:js": "parcel watch ./public/js/index.js --out-dir ./public/js --out-file bundle.js",
    "build:js": "parcel watch ./public/js/index.js --out-dir ./public/js --out-file bundle.js"
  },
  "author": "Curro Padilla",
  "license": "ISC",
  "dependencies": {
    "bcryptjs": "^2.4.3",
    "cookie-parser": "^1.4.7",
    "dotenv": "^16.4.5",
    "express": "^4.19.2",
    "express-mongo-sanitize": "^2.2.0",
    "express-rate-limit": "^7.4.1",
    "helmet": "^8.0.0",
    "hpp": "^0.2.3",
    "jsonwebtoken": "^9.0.2",
    "mongoose": "^5.13.22",
    "morgan": "^1.10.0",
    "nodemailer": "^6.9.15",
    "pug": "^3.0.3",
    "slugify": "^1.6.6",
    "validator": "^13.12.0",
    "xss-clean": "^0.1.4"
  },
  "devDependencies": {
    "eslint": "^8.57.0",
    "eslint-config-airbnb": "^19.0.4",
    "eslint-config-prettier": "^9.1.0",
    "eslint-plugin-import": "^2.29.1",
    "eslint-plugin-jsx-a11y": "^6.8.0",
    "eslint-plugin-node": "^11.1.0",
    "eslint-plugin-prettier": "^5.1.3",
    "eslint-plugin-react": "^7.34.2",
    "parcel-bundler": "^1.12.5",
    "prettier": "^3.3.0"
  }
}
```

We can run the script using `npm run watch:js` in the Terminal. But first we need to create the "index.js" file. For the moment, we will include a simple `console.log()`:

```javascript
console.log('Hello from Parcel!');
```

We also need to change the script in the "base.pug" file, so that we only include "bundle.js":

```pug
doctype html
html
    head
        block head
            meta(charset='UTF-8')
            meta(name='viewport' content='width=device-width, initial-scale=1.0')
            link(rel='stylesheet' href='/css/style.css')
            link(rel='shortcut icon' type='image/png' href='/img/favicon.png')
            link(rel='stylesheet' href='https://fonts.googleapis.com/css?family=Lato:300,300i,700')
            title Natours | #{title}

    body
        // HEADER
        //- This is the header of the page. It contains the logo and the navigation bar.
        //- The header is fixed to the top of the page and is always visible.
        //- The header contains the logo, the navigation bar, and the search bar
        include _header

        // CONTENT
        //- This is the main content of the page. It contains the main heading, the subheading, and the call to action button.
        block content
            h1 This is a placeholder heading

        // FOOTER
        //- This is the footer of the page. It contains the copyright information and the links to the social media pages.
        include _footer

        //- script(src='https://cdnjs.cloudflare.com/ajax/libs/axios/0.18.0/axios.min.js')
        //- script(src='/js/mapbox.js')
        //- script(src='/js/login.js')
        script(src='/js/bundle.js')
```

The "bundle.js" file will contain all the code and all the dependencies in all the rest of the JS files.

We can now run the script, writing the following in the Terminal:

```shell
npm run watch:js
```

Once the script runs, the "bundle.js" is generated, containing all the code from the rest of the JS files. And we also get "Hello from Parcel!" logged to the console in the browser.

We can now go ahead and set up the "index.js" file. It is our entry file, and in it we can get data from the UI and then delegate actions to some functions coming from the other JS files ("ligin.js", "alerts.js"). As in NodeJS, we can export functions from these modules.

> [!NOTE]  
> Modules in front-end Javascript have a different syntax than in NodeJS, but the principle behing them is basically the same. ES6 modules use the "export/import" syntax.

The first function we want to export is `login()`, in the "login.js" file. For that, we can add `export` before the function definition:

```javascript
/* eslint-disable */

// Login function:
export const login = async (email, password) => {
  // Make request to "login" API endpoint:
  try {
    // API request:
    const res = await axios({
      method: 'POST',
      url: 'http://127.0.0.1:3000/api/v1/users/login',
      data: {
        email,
        password,
      },
    });

    console.log(res.data.status);
    // Display an alert and navigate to the "Home" window if success:
    if (res.data.status === 'success') {
      alert('Logged in successfully!');
      window.setTimeout(() => {
        location.assign('/');
      }, 1500);
    }
  } catch (err) {
    // Display an alert with the error message:
    alert(err.response.data.message);
  }
};
```

We will move the event listener for "submit" (now in the "login.js" file) to the "index.js" file, since it is in here where we are going to get data from the UI and delegate the actions:

```javascript
/* eslint-disable */

// LISTEN TO THE "SUBMIT" EVENT IN THE LOG IN FORM:
document.querySelector('.form').addEventListener('submit', (e) => {
  // Prevent form default behaviour:
  e.preventDefault();

  // Get email and password from the form:
  const email = document.getElementById('email').value;
  const password = document.getElementById('password').value;

  // Call the "login" function:
  login(email, password);
});
```

Now, we can import the `login()` function from the "login.js" module into the "index.js". For that, we need to use `import` instead of `require` at the beginning of the file:

```javascript
/* eslint-disable */

// IMPORTS FROM OTHER MODULES:
import { login } from './login';

// LISTEN TO THE "SUBMIT" EVENT IN THE LOG IN FORM:
document.querySelector('.form').addEventListener('submit', (e) => {
  // Prevent form default behaviour:
  e.preventDefault();

  // Get email and password from the form:
  const email = document.getElementById('email').value;
  const password = document.getElementById('password').value;

  // Call the "login" function:
  login(email, password);
});
```

In "login.js" we have used "Axios". We can install it from NPM as an NPM module, instead of using CDN (we have commented the Axios CDN script before, so right now it is unavailable). We can do that by using the NPM install:

```shell
npm i axios
```

Once installed, we can see it in the project's dependencies in our "package.json" file:

```json
{
  "name": "natours",
  "version": "1.0.0",
  "description": "Learning node, express and mongoDB",
  "main": "app.js",
  "scripts": {
    "start:dev": "nodemon server.js",
    "start:prod": "NODE_ENV=production nodemon server.js",
    "debug": "ndb server.js",
    "watch:js": "parcel watch ./public/js/index.js --out-dir ./public/js --out-file bundle.js",
    "build:js": "parcel watch ./public/js/index.js --out-dir ./public/js --out-file bundle.js"
  },
  "author": "Curro Padilla",
  "license": "ISC",
  "dependencies": {
    "axios": "^1.10.0",
    "bcryptjs": "^2.4.3",
    "cookie-parser": "^1.4.7",
    "dotenv": "^16.4.5",
    "express": "^4.19.2",
    "express-mongo-sanitize": "^2.2.0",
    "express-rate-limit": "^7.4.1",
    "helmet": "^8.0.0",
    "hpp": "^0.2.3",
    "jsonwebtoken": "^9.0.2",
    "mongoose": "^5.13.22",
    "morgan": "^1.10.0",
    "nodemailer": "^6.9.15",
    "pug": "^3.0.3",
    "slugify": "^1.6.6",
    "validator": "^13.12.0",
    "xss-clean": "^0.1.4"
  },
  "devDependencies": {
    "eslint": "^8.57.0",
    "eslint-config-airbnb": "^19.0.4",
    "eslint-config-prettier": "^9.1.0",
    "eslint-plugin-import": "^2.29.1",
    "eslint-plugin-jsx-a11y": "^6.8.0",
    "eslint-plugin-node": "^11.1.0",
    "eslint-plugin-prettier": "^5.1.3",
    "eslint-plugin-react": "^7.34.2",
    "parcel-bundler": "^1.12.5",
    "prettier": "^3.3.0"
  }
}
```

we can then import Axios into our "login.js" file:

```javascript
/* eslint-disable */
import axios from 'axios';

// Login function:
export const login = async (email, password) => {
  // Make request to "login" API endpoint:
  try {
    // API request:
    const res = await axios({
      method: 'POST',
      url: 'http://127.0.0.1:3000/api/v1/users/login',
      data: {
        email,
        password,
      },
    });

    console.log(res.data.status);
    // Display an alert and navigate to the "Home" window if success:
    if (res.data.status === 'success') {
      alert('Logged in successfully!');
      window.setTimeout(() => {
        location.assign('/');
      }, 1500);
    }
  } catch (err) {
    // Display an alert with the error message:
    alert(err.response.data.message);
  }
};
```

Next up we should also install "Polyfill", which will make some of newer Javascript features work in older browsers:

```shell
npm i @babel/polyfill
```

And then we can import it on our "index.js" file:

```javascript
/* eslint-disable */

// IMPORTS FROM OTHER MODULES:
import '@babel/polyfill';
import { login } from './login';

// LISTEN TO THE "SUBMIT" EVENT IN THE LOG IN FORM:
document.querySelector('.form').addEventListener('submit', (e) => {
  // Prevent form default behaviour:
  e.preventDefault();

  // Get email and password from the form:
  const email = document.getElementById('email').value;
  const password = document.getElementById('password').value;

  // Call the "login" function:
  login(email, password);
});
```

We do not need to add Polyfill to any variable. We only need to add it to the final bundle, in order to "polyfill" some of the features of Javascript.

We will also need to import Mapbox, but for that we will nedd to create a function first which will be in charge of everything on the "mapbox.js" file. The function will be calleed `displayMap()` and will take in the array of locations, which will be read in the "index.js" file:

```javascript
/* eslint-disable */

// Define and export the "displayMap()" function:
export const displayMap = (locations) => {
  // Use the Mapbox token:
  mapboxgl.accessToken =
    'pk.eyJ1IjoiZmNvcGFkaWxsYSIsImEiOiJjbWMzb2F4Ym4wNDU3Mm1xdnlycHAyZ2ViIn0.So_C7w1O5eAuNo0SfvskZA';

  // Include the map into the "map" container:
  const map = new mapboxgl.Map({
    container: 'map', // container ID
    style: 'mapbox://styles/fcopadilla/cmc3pgvqd00xe01s92p923jju', // style URL
    center: [-74.5, 40], // starting position [lng, lat]
    zoom: 9, // starting zoom
    scrollZoom: false,
  });

  // Define the "bounds" variable:
  const bounds = new mapboxgl.LngLatBounds();

  // Extend the "bounds" with the tour locations:
  locations.forEach((loc) => {
    // Create a marker:
    const el = document.createElement('div');
    el.className = 'marker';

    // Add the marker:
    new mapboxgl.Marker({
      element: el,
      anchor: 'bottom',
    })
      .setLngLat(loc.coordinates)
      .addTo(map);

    // Add a pop-up with info:
    new mapboxgl.Popup({
      offset: 30,
    })
      .setLngLat(loc.coordinates)
      .setHTML(`<p>Day ${loc.day}: ${loc.description}</p>`)
      .addTo(map);

    // Extend map bounds to include the current location:
    bounds.extend(loc.coordinates);
  });

  // Make the map fit the bounds:
  map.fitBounds(bounds, {
    padding: {
      top: 200,
      bottom: 150,
      left: 100,
      right: 100,
    },
  });
};
```

So, the part where we get the locations from the UI should be moved to "index.js":

```javascript
/* eslint-disable */

// IMPORTS FROM OTHER MODULES:
import '@babel/polyfill';
import { login } from './login';

// DISPLAY THE MAPBOX MAP:
// Get the locations from the HTML code:
const locations = JSON.parse(document.getElementById('map').dataset.locations);

// LISTEN TO THE "SUBMIT" EVENT IN THE LOG IN FORM:
document.querySelector('.form').addEventListener('submit', (e) => {
  // Prevent form default behaviour:
  e.preventDefault();

  // Get email and password from the form:
  const email = document.getElementById('email').value;
  const password = document.getElementById('password').value;

  // Call the "login" function:
  login(email, password);
});
```

We can also import the `displayMap()` function from the "mapbox.js" file and call it in "index.js":

```javascript
// IMPORTS FROM OTHER MODULES:
import '@babel/polyfill';
import { displayMap } from './mapbox';
import { login } from './login';

// DISPLAY THE MAPBOX MAP:
// Get the locations from the HTML code:
const locations = JSON.parse(document.getElementById('map').dataset.locations);

// Call the "displayMap()" function:
displayMap(locations);

// LISTEN TO THE "SUBMIT" EVENT IN THE LOG IN FORM:
document.querySelector('.form').addEventListener('submit', (e) => {
  // Prevent form default behaviour:
  e.preventDefault();

  // Get email and password from the form:
  const email = document.getElementById('email').value;
  const password = document.getElementById('password').value;

  // Call the "login" function:
  login(email, password);
});
```

Now could also install Mapbox from NPM, instead of using the CDN Mapbox library. However, there is a problem using this library together with Parcel, so we need to keep using CDN for this specific case.

There is an error that shows up in pages where we are not displaying the map, because the JS code in charge of it does still run. In order to fix this, we will create an element with `ocument.getElementById('map')` and only run the code if this element exists:

```javascript
/* eslint-disable */

// IMPORTS FROM OTHER MODULES:
import '@babel/polyfill';
import { displayMap } from './mapbox';
import { login } from './login';

// DISPLAY THE MAPBOX MAP:
// Create the "MapBox" DOM element:
const mapBox = document.getElementById('map');

// Only execute the code if the "mapBox" element exists:
if (mapBox) {
  // Get the locations from the HTML code:
  const locations = JSON.parse(mapBox.dataset.locations);

  // Call the "displayMap()" function:
  displayMap(locations);
}

// LISTEN TO THE "SUBMIT" EVENT IN THE LOG IN FORM:
document.querySelector('.form').addEventListener('submit', (e) => {
  // Prevent form default behaviour:
  e.preventDefault();

  // Get email and password from the form:
  const email = document.getElementById('email').value;
  const password = document.getElementById('password').value;

  // Call the "login" function:
  login(email, password);
});
```

We can also add a condition for calling the `login()` function only when the `document.querySelector('.form')` element exists:

```javascript
/* eslint-disable */

// IMPORTS FROM OTHER MODULES:
import '@babel/polyfill';
import { displayMap } from './mapbox';
import { login } from './login';

// DOM ELEMENTS:
const mapBox = document.getElementById('map');
const loginForm = document.querySelector('.form');

// DISPLAY THE MAPBOX MAP:
// Only execute the code if the "mapBox" element exists:
if (mapBox) {
  // Get the locations from the HTML code:
  const locations = JSON.parse(mapBox.dataset.locations);

  // Call the "displayMap()" function:
  displayMap(locations);
}

// LISTEN TO THE "SUBMIT" EVENT IN THE LOG IN FORM:
// Listen only if the "loginForm" element exists:
if (loginForm) {
  loginForm.addEventListener('submit', (e) => {
    // Prevent form default behaviour:
    e.preventDefault();

    // Get the email and password from the form:
    const email = document.getElementById('email').value;
    const password = document.getElementById('password').value;

    // Call the "login" function:
    login(email, password);
  });
}
```

In order to make this work, we need to change again the content policies for the `getOverview(), `getTour()`and`getLoginForm()`handler functions in "viewController.js", adding "ws" to the`default src 'self'` content policy:

```javascript
const Tour = require('../models/tourModel');
const Review = require('../models/reviewModel');
const User = require('../models/userModel');
const catchAsync = require('../utils/catchAsync');

// GET THE OVERVIEW PAGE:
exports.getOverview = catchAsync(async (req, res, next) => {
  // Get tour data from collection
  const tours = await Tour.find();

  // Build the template

  // Render that template using tour data from the collection
  res
    .status(200)
    .set(
      'Content-Security-Policy',
      "connect-src 'self' http://127.0.0.1:3000/ ws:"
    )
    .render('overview', {
      title: 'All Tours',
      tours, // Pass the tours data to the template
    });
});

// GET THE TOUR DETAILS PAGE:
exports.getTour = catchAsync(async (req, res, next) => {
  // Get the data from the collection (tour, guides and reviews)
  const tour = await Tour.findOne({ slug: req.params.slug }).populate({
    path: 'reviews',
    fields: 'review rating user',
  });

  // Build the template

  // Render the template using the data from the collection
  res
    .status(200)
    .set(
      'Content-Security-Policy',
      "default-src 'self' https://*.mapbox.com ws:;base-uri 'self';block-all-mixed-content;font-src 'self' https: data:;frame-ancestors 'self';img-src 'self' data:;object-src 'none';script-src https://cdnjs.cloudflare.com https://api.mapbox.com 'self' blob: ;script-src-attr 'none';style-src 'self' https: 'unsafe-inline';upgrade-insecure-requests;"
    )
    .render('tour', {
      title: `${tour.name} Tour`, // Set the title dynamically
      tour, // Pass the tour data to the template
    });
});

// GET THE LOGIN PAGE:
exports.getLoginForm = (req, res) => {
  // Render the template:
  res
    .status(200)
    .set(
      'Content-Security-Policy',
      "connect-src 'self' http://127.0.0.1:3000/ ws:"
    )
    .render('login', {
      title: 'Log into your account',
    });
};
```

## Creating the alerts

In order to create our new alerts we will create a function in the "alerts.js" file, called `showAlert()` and export it, so that we can use it in the `login()` function. This function will take in "type" and "message" as inputs:

```javascript
/* eslint-disable */

// Define the showAlert() function:
export const showAlert = (type, msg) => {};
```

The type will be either "success" or "error". Depending on the value, we will have different CSS for the alerts.

We are going to create some HTML markup inside this function, and insert it on our HTML. We will use a tempate string to define the HTML markup, and use a different class depending on the type we get `alert--error` or `alert-success`:

```javascript
/* eslint-disable */

// Define the showAlert() function:
export const showAlert = (type, msg) => {
  const markup = `<div class="alert alert--${type}">${msg}</div>`;
};
```

We already have the "alert", "alert--success" and "alert--error" classes defined on our "style.css" file:

```css
.alert {
  position: fixed;
  top: 0;
  left: 50%;
  -webkit-transform: translateX(-50%);
  transform: translateX(-50%);
  z-index: 9999;
  color: #fff;
  font-size: 1.8rem;
  font-weight: 400;
  text-align: center;
  border-bottom-left-radius: 5px;
  border-bottom-right-radius: 5px;
  padding: 1.6rem 15rem;
  -webkit-box-shadow: 0 2rem 4rem rgba(0, 0, 0, 0.25);
  box-shadow: 0 2rem 4rem rgba(0, 0, 0, 0.25);
}
.alert--success {
  background-color: #20bf6b;
}
.alert--error {
  background-color: #eb4d4b;
}
```

Nest up we have to select the element where we want o include the HTML we just created, which will be right at the beginning of the `body` element. we will use the `insertAdjacentHTML()` function on it:

```javascript
/* eslint-disable */

// Define the showAlert() function:
export const showAlert = (type, msg) => {
  // Create the markup:
  const markup = `<div class="alert alert--${type}">${msg}</div>`;

  // Insert the alert into the body:
  document.querySelector('body').insertAdjacentElement('afterbegin', markup);
};
```

This will create a very simple alert based on the type and a message. But we also need a function for hiding alerts, `hideAlert()`, which will not take in any arguments. This function will select the element with the "alert" class and remove it.

For removing the element, we need to use a Javascript trick, where we move one level up to the parent element and from it remove a child on it:

```javascript
/* eslint-disable */

// REMOVE AN ALERT:
export const hideAlert = () => {
  // Select the "alert" element:
  const el = document.querySelector('alert');

  //Move to the parent element and remove the selected element:
  if (el) el.parentElement.removeChild(el);
};

// CREATE AND DISPLAY AN ALERT:
export const showAlert = (type, msg) => {
  // Create the markup:
  const markup = `<div class="alert alert--${type}">${msg}</div>`;

  // Insert the alert into the body:
  document.querySelector('body').insertAdjacentElement('afterbegin', markup);
};
```

Now, we an improve this code a bit: whenever we are displaying an alert, we should hide all the previous existing alerts. We also want to close all alerts after 5 seconds:

```javascript
/* eslint-disable */

// REMOVE AN ALERT:
export const hideAlert = () => {
  // Select the "alert" element:
  const el = document.querySelector('alert');

  //Move to the parent element and remove the selected element:
  if (el) el.parentElement.removeChild(el);
};

// CREATE AND DISPLAY AN ALERT:
export const showAlert = (type, msg) => {
  // Hide existing alerts:
  hideAlert();

  // Create the markup:
  const markup = `<div class="alert alert--${type}">${msg}</div>`;

  // Insert the alert into the body:
  document.querySelector('body').insertAdjacentHTML('afterbegin', markup);

  // Close the alert after 5 seconds:
  window.setTimeout(hideAlert, 5000);
};
```

Now we can import the `showAlert()` function into the "login.js" file, and replace the current functionality (displaying the standard alert) by this alerts:

```javascript
export const login = async (email, password) => {
  // Make request to "login" API endpoint:
  try {
    // API request:
    const res = await axios({
      method: 'POST',
      url: 'http://127.0.0.1:3000/api/v1/users/login',
      data: {
        email,
        password,
      },
    });

    console.log(res.data.status);
    // Display an alert and navigate to the "Home" window if success:
    if (res.data.status === 'success') {
      showAlert('success', 'Logged in successfully!');
      window.setTimeout(() => {
        location.assign('/');
      }, 1500);
    }
  } catch (err) {
    // Display an alert with the error message:
    showAlert('error', err.response.data.message);
  }
};
```

# Lesson 192: Logging out Users

Up until this point, when we wanted to log a user out we will simply remove the cookie from the browser (manually). However, we created this cookie as a HTTP-only cookie, meaning we cannot manipulate ir in any way (we cannot either change it nor delete it). We did that in the `createSendToken()` function in the "authController.js" file:

```javascript
// CREATE AND SEND A JWT VIA COOKIE:
exports.createSendToken = (user, statusCode, res) => {
  // Create and sign the JWT:
  const token = signToken(user._id);

  // Create an object for the cookie options:
  const cookieOptions = {
    expires: new Date(
      Date.now() + process.env.JWT_COOKIE_EXPIRES_IN * 24 * 60 * 60 * 1000,
    ),
    httpOnly: true,
  };
```

We did that in order to add extra security to the cookie, but it prevents us from using the standard logging out feature of JWT. So, in order to log out, what we are going to do is to implement a simple "log out" route that will create a new cookie with the exact same name, but without the token. This will then overrite the current cookie that we have on the browser. When that cookie is sent along with a new request, we will not be able to identify the user as being logged in, resulting in effectively logging him out. We will also give the cookie a very short expiration time.

The first step is to create the `logout()` function in the "authController.js" file, right after the `login()` function. We are goung to send a cookie named "jwt", with a dummy text instead of the token, and some options like an expiration time of 10 seconds, and HTTP-only. This time there is no reason for defining it as "secure", because there is no sensitive data on it:

```javascript
// LOGOUT:
exports.logout = (req, res, next) => {
  // Create the "jwt" cookie (without token):
  res.cookie('jwt', 'loggedout', {
    expires: new Date(Date.now() + 10 * 1000),
    httpOnly: true,
  });

  // Send the response back:
  res.status(200).json({
    status: 'success',
  });
};
```

We will need to create a new "logout" route in "userRoutes.js". It will be a "GET" request, because we are not sending any data along with it:

```javascript
// Unprotected routes:
router.post('/signup', authController.signup);
router.post('/login', authController.login);
router.get('/logout', authController.logout);
router.post('/forgotPassword', authController.forgotPassword);
router.patch('/resetPassword/:token', authController.resetPassword);
```

Now we are ready to make requests to this route with our Axios library in the frontend "login.js" file. After successfully sending the request we will need to refresh the page, using `location.reload()`, passing in "true" to it, so that we force a reload from the backend, and not from the browser cache:

```javascript
// LOGOUT:
export const logout = async () => {
  try {
    // API request:
    const res = await axios({
      method: 'GET',
      url: 'http://127.0.0.1:3000/api/v1/users/logout',
    });

    // Reload the page:
    if (res.data.status === 'success') location.reload(true);
  } catch (err) {
    showAlert('error', 'Error logging out! Please try again.');
  }
};
```

> [!NOTE]  
> Normally we should not find errors while logging out, but we need to handle them anyway, for instance if there is no internet connection.

The last step is to add a trigger to this function in the "index.js" file, when a user hits the "LOGOUT" button. For that we will need to create a DOM element first:

```javascript
// DOM ELEMENTS:
const mapBox = document.getElementById('map');
const loginForm = document.querySelector('.form');
const logoutBtn = document.querySelector('.nav__el--logout');
```

Then, we can import the "logout" function:

```javascript
// IMPORTS FROM OTHER MODULES:
import '@babel/polyfill';
import { displayMap } from './mapbox';
import { login, logout } from './login';
```

And add the part for listening to the "click" event in the "logOut" element if there is a "logoutBtn" element:

```javascript
// LISTEN TO THE "CLICK" EVENT IN THE LOGOUT BUTTON:
if (logoutBtn) {
  logoutBtn.addEventListener('click', logout);
}
```

If we test this now, we will get a status "500" error: "jwt malformed", coming from the `isLoggedIn()` function:

```javascript
// CHECK IF THERE IS A LOGGED IN USER:
exports.isLoggedIn = catchAsync(async (req, res, next) => {
  // If there is a "jwt" cookie:
  if (req.cookies.jwt) {
    // 1. Verify the token:
    const decoded = await promisify(jwt.verify)(
      req.cookies.jwt,
      process.env.JWT_SECRET,
    );

    // 2. Check if the user still exists:
    const currentUser = await User.findById(decoded.id);
    if (!currentUser) {
      return next();
    }

    // 3. Check if the user changed his password after the token was issued:
    if (currentUser.changedPasswordAfter(decoded.iat)) {
      return next();
    }

    // 4. Add the logged in user to the browser local variables:
    res.locals.user = currentUser;
    return next();
  }
```

It is because we set the content to "loggedout" and this is something that cannot be handled by `jwt.verify`. Since this is wrapped by `catchAsync()`, it sends the error through our global error middleware. We do not want to cast any errors from `isLoggedIn()`, so we need to remove the `catchAsync()` wrap:

```javascript
// CHECK IF THERE IS A LOGGED IN USER:
exports.isLoggedIn = async (req, res, next) => {
  // If there is a "jwt" cookie:
  if (req.cookies.jwt) {
    // 1. Verify the token:
    const decoded = await promisify(jwt.verify)(
      req.cookies.jwt,
      process.env.JWT_SECRET
    );

    // 2. Check if the user still exists:
    const currentUser = await User.findById(decoded.id);
    if (!currentUser) {
      return next();
    }

    // 3. Check if the user changed his password after the token was issued:
    if (currentUser.changedPasswordAfter(decoded.iat)) {
      return next();
    }

    // 4. Add the logged in user to the browser local variables:
    res.locals.user = currentUser;
    return next();
  }

  // If there is no "jwt" cookie, go to the next middleware:
  next();
};
```

What we want to do instead is to catch them locally, and if there is an error just say `next()`. We can use a "try/catch" block for that:

```javascript
/ CHECK IF THERE IS A LOGGED IN USER:
exports.isLoggedIn = async (req, res, next) => {
  try {
    // If there is a "jwt" cookie:
    if (req.cookies.jwt) {
      // 1. Verify the token:
      const decoded = await promisify(jwt.verify)(
        req.cookies.jwt,
        process.env.JWT_SECRET,
      );

      // 2. Check if the user still exists:
      const currentUser = await User.findById(decoded.id);
      if (!currentUser) {
        return next();
      }

      // 3. Check if the user changed his password after the token was issued:
      if (currentUser.changedPasswordAfter(decoded.iat)) {
        return next();
      }

      // 4. Add the logged in user to the browser local variables:
      res.locals.user = currentUser;
      return next();
    }
  } catch (err) {
    return next();
  }

  // If there is no "jwt" cookie, go to the next middleware:
  next();
};
```

After this change, everything works fine.

# Lesson 193: Rendering Error Pages

Right now, if we get an error from the backend (for instance if we look for a non-existing tour), we will get just the error object displayed on the browser, just as we would see it on Postman:

```json
{
  "status": "error",
  "error": {
    "statusCode": 500,
    "status": "error"
  },
  "message": "Cannot read properties of null (reading 'name')",
  "stack": "TypeError: Cannot read properties of null (reading 'name')\n    at /Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/controllers/viewController.js:44:22\n    at process.processTicksAndRejections (node:internal/process/task_queues:95:5)"
}
```

First we need to fix this type of error, when we are requesting a non-existing tour. The error happens in the `getTour()` function in the "viewController.js" file, where we can see there is no error handling (we have that in all other route handlers but not in this one). We can add the condition that if there is no tour, we go to the next middleware, raising an "AppError".

For that, we will need to import the "AppError" module first:

```javascript
const Tour = require('../models/tourModel');
const Review = require('../models/reviewModel');
const User = require('../models/userModel');
const catchAsync = require('../utils/catchAsync');
const AppError = require('../utils/appError');
```

We can add the condition for controlling the error to `getTour()`:

```javascript
// GET THE TOUR DETAILS PAGE:
exports.getTour = catchAsync(async (req, res, next) => {
  // Get the data from the collection (tour, guides and reviews)
  const tour = await Tour.findOne({ slug: req.params.slug }).populate({
    path: 'reviews',
    fields: 'review rating user',
  });

  // Raise an error if there is no tour:
  if (!tour) {
    return next(new AppError('There is no tour with that name.', 404));
  }

  // Build the template
  // Render the template using the data from the collection
  res
    .status(200)
    .set(
      'Content-Security-Policy',
      "default-src 'self' https://*.mapbox.com ws:;base-uri 'self';block-all-mixed-content;font-src 'self' https: data:;frame-ancestors 'self';img-src 'self' data:;object-src 'none';script-src https://cdnjs.cloudflare.com https://api.mapbox.com 'self' blob: ;script-src-attr 'none';style-src 'self' https: 'unsafe-inline';upgrade-insecure-requests;"
    )
    .render('tour', {
      title: `${tour.name} Tour`, // Set the title dynamically
      tour, // Pass the tour data to the template
    });
});
```

Now if we try now to request the same non-existing tour, we get a nicer **operational** error:

```json
{
  "status": "fail",
  "error": {
    "statusCode": 404,
    "status": "fail",
    "isOperational": true
  },
  "message": "There is no tour with that name.",
  "stack": "Error: There is no tour with that name.\n    at /Users/franciscopadillalillo/Documents/CURSOS/NODEJS_UDEMY/complete-node-bootcamp-master/4-natours/curro/controllers/viewController.js:37:17\n    at process.processTicksAndRejections (node:internal/process/task_queues:95:5)"
}
```

In our "errorController.js" file we have two functions that send back errors to the client: `sendErrorDev()` for development and `sendErrorProd()` for production. Then in production we distinguish between operational errors and other unknown errors: for operational errors we send back the error message, because they are "controlled" and we know we are not going to send any weird thing. When we get an unknown error, we do not want to send back the details, just a generic error message.

We will follow a similar strategy for the rendered website:

- For requests coming from the API, we will want to send back the error object as JSON.
- For requests coming from the webpage, we will want to render an error page.

So we are going to test if the URL starts with "/api", in that case we will send back the error object in JSON format. If the URL does not start with "/api" we will render an error page as a rendered website.

For that, we can add an `if` block testing for `req.originalUrl`: it is the complete URL, but without the host, so it will look like exactly as the route. When we are hitting our route, then this URL will start with "/api". We can use the Javascript function `startsWith('/api')` for that.

So, if the URL starts with "/api" we want to send back the error as JSON and, if not, we want to render an error webpage (we will create the "error.pug" template for that). We can add just the title of the page for the moment:

We need to include the request as part of the functions arguments in `sendErrorDev()` and `sendErrorProd()`. We will also need to change the way we call them, so that we include the request there:

```javascript
const sendErrorDev = (err, req, res) => {
  if (req.originalUrl.startsWith('/api')) {
    res.status(err.statusCode).json({
      status: err.status,
      error: err,
      message: err.message,
      stack: err.stack,
    });
  } else {
    res.status(err.statusCode).render('error', {
      title: 'Something went wrong!',
    });
  }
};

const sendErrorProd = (err, req, res) => {
  if (err.isOperational) {
    res.status(err.statusCode).json({
      status: err.status,
      message: err.message,
    });
  } else {
    // 1) Log the error to the console:
    console.error('ERROR 💥', err);

    // 2) Send a generic response to the client:
    res.status(500).json({
      status: 500,
      message: 'Something went very wrong!',
    });
  }
};

module.exports = (err, req, res, next) => {
  err.statusCode = err.statusCode || 500;
  err.status = err.status || 'error';

  if (process.env.NODE_ENV === 'development') {
    sendErrorDev(err, req, res);
  } else if (process.env.NODE_ENV === 'production') {
    let error = { ...err };
    error.errmsg = err.errmsg;
    error.message = err.message;

    if (err.name === 'CastError') error = handleCastErrorDB(error);
    if (err.code === 11000) error = handleDuplicateFieldsDB(error);
    if (err.name === 'ValidationError') error = handleValidationErrorDB(error);
    if (err.name === 'JsonWebTokenError') error = handleJWTError();
    if (err.name === 'TokenExpiredError') error = handleJWTExpiredError();

    sendErrorProd(error, req, res);
  }
};
```

Now we have to build the "error.pug" template. For that, we can use the already included template in "dev-data/templates", extending the base and creating the block called "content":

```pug
extends base

block content
    main.main
    .error
        .error__title
        h2.heading-secondary.heading-secondary--error Uh oh! Something went wrong!
        h2.error__emoji 😢 🤯
        .error__msg Page not found!
```

Here we can add the error message coming from the function:

```pug
extends base

block content
    main.main
    .error
        .error__title
        h2.heading-secondary.heading-secondary--error Uh oh! Something went wrong!
        h2.error__emoji 😢 🤯
        .error__msg= msg
```

We can now pass in "msg" to the template in the `sendErrorDev()` function:

```javascript
// ERRORS IN DEVELOPMENT:
const sendErrorDev = (err, req, res) => {
  // Errors coming from the API:
  if (req.originalUrl.startsWith('/api')) {
    // Errors coming from the API:
    res.status(err.statusCode).json({
      status: err.status,
      error: err,
      message: err.message,
      stack: err.stack,
    });
  } else {
    // Errors coming from the rendered website:
    res.status(err.statusCode).render('error', {
      title: 'Something went wrong!',
      msg: err.message,
    });
  }
};
```

We can set "msg" to `err.message` in development, because here we do want to know all the error details. Of course we will not want to do that in production.

If we test this in the browser, requesting a non-existing tour, we get an error page with the error message: "There is no tour with that name.", which comes directly from the "tourController.js".

If we had some error in our code, the entire error is leaked to the client: for instance, if we comment the error contreol from the `getTour()` function in "viewController.js", we would get "Cannot read properties of null (reading 'name')". Of course we do not want our users to read this error, so we will need to take care of this in our production error handler.

In order to display the right error message in our production error handler, we will also have to check if we are handling an API request or not:

```javascript
// ERRORS IN PRODUCTION:
const sendErrorProd = (err, req, res) => {
  // Errors coming from the API:
  if (req.originalUrl.startsWith('/api')) {
    if (err.isOperational) {
      res.status(err.statusCode).json({
        status: err.status,
        message: err.message,
      });
    } else {
      // 1) Log the error to the console:
      console.error('ERROR 💥', err);

      // 2) Send a generic response to the client:
      res.status(500).json({
        status: 500,
        message: 'Something went very wrong!',
      });
    }
  } else {
    // Errors coming from the rendered website:
    if (err.isOperational) {
      res.status(err.statusCode).render('error', {
        title: 'Something went wrong!',
        msg: err.message,
      });
    } else {
      // 1) Log the error to the console:
      console.error('ERROR 💥', err);

      // 2) Send a generic response to the client:
      res.status(500).render('error', {
        title: 'Something went wrong!',
        msg: 'Please try again later.',
      });
    }
  }
};
```

> [!NOTE]  
> There are other strategies we could have followed for this. For instance, we could have built completely separate error handlers for the API and the UI requests.

Once we apply the changes, we will get an ESLint error, because it does not want us to add an "if" statement inside an "else" block (this is called a "lonely if statement" error):

```shell
Unexpected if as the only statement in an else block. eslint(no-lonely-if)
```

We can avoid this error by getting rid of the "else" block. Then, we have to make sure that the code inside the "if" statement really ends the request-response cycle. For that we will need to return all the responses. Doing that for all the "if/else" blocks will end up with the code as follows:

```javascript
// ERRORS IN DEVELOPMENT:
const sendErrorDev = (err, req, res) => {
  // Errors coming from the API:
  if (req.originalUrl.startsWith('/api')) {
    // Errors coming from the API:
    return res.status(err.statusCode).json({
      status: err.status,
      error: err,
      message: err.message,
      stack: err.stack,
    });
  }

  // Errors coming from the rendered website:
  console.error('ERROR 💥', err);
  return res.status(err.statusCode).render('error', {
    title: 'Something went wrong!',
    msg: err.message,
  });
};

// ERRORS IN PRODUCTION:
const sendErrorProd = (err, req, res) => {
  // Errors coming from the API:
  if (req.originalUrl.startsWith('/api')) {
    // Operational errors:
    if (err.isOperational) {
      return res.status(err.statusCode).json({
        status: err.status,
        message: err.message,
      });
    }

    // Programming or other unknown errors:
    // 1) Log the error to the console:
    console.error('ERROR 💥', err);

    // 2) Send a generic response to the client:
    return res.status(500).json({
      status: 500,
      message: 'Something went very wrong!',
    });
  }

  // Errors coming from the rendered website:
  if (err.isOperational) {
    // Operational errors:
    return res.status(err.statusCode).render('error', {
      title: 'Something went wrong!',
      msg: err.message,
    });
  }
  // Programming or other unknown errors:
  // 1) Log the error to the console:
  console.error('ERROR 💥', err);

  // 2) Send a generic response to the client:
  return res.status(500).render('error', {
    title: 'Something went wrong!',
    msg: 'Please try again later.',
  });
};
```

> [!NOTE]
> This code looks much cleaner than before.

In conclussion, we now have an error hanldling strategy that works for development and also for production. Then, in each of them we have two branches: one sends the error message for the API (as we had before) and the other handles the errors coming from the rendered website (in that case we render out our "error" template). In production, just as before, inside each of the two branches we distinguish between operational or programming or other unknown errors. If we get an operational error we will send our "trusted" error message but in case we do not trust the error we will send a generic one.

# Lesson 194: Building the User Account Page

When we click on the logged in user's name we will get access to the user account page. In there, the user can change some basic settings, upload a new photo, and update his password.

There will also be a navigation bar with options we will not implement. If the user is an administrator, the menu bar will render the "Admin" section, which will contain some administration options.

The user account page will run on the "/me" URL.

We will start by implementing the Pug template, using the pre-built "accountTemplate.pug" file in the "/dev-data/templates" folder. We will copy its content into a new "account.pug" view file in the "/views" folder. In there, we need to extend the base and create a block called "content", where we will add the content of the template:

```pug
extend base

block content
    main.main
  .user-view
    nav.user-view__menu
      ul.side-nav
        li.side-nav--active
          a(href='#')
            svg
              use(xlink:href='img/icons.svg#icon-settings')
            | Settings
        li
          a(href='#')
            svg
              use(xlink:href='img/icons.svg#icon-briefcase')
            | My bookings
        li
          a(href='#')
            svg
              use(xlink:href='img/icons.svg#icon-star')
            | My reviews
        li
          a(href='#')
            svg
              use(xlink:href='img/icons.svg#icon-credit-card')
            | Billing
      .admin-nav
        h5.admin-nav__heading Admin
        ul.side-nav
          li
            a(href='#')
              svg
                use(xlink:href='img/icons.svg#icon-map')
              | Manage tours
          li
            a(href='#')
              svg
                use(xlink:href='img/icons.svg#icon-users')
              | Manage users
          li
            a(href='#')
              svg
                use(xlink:href='img/icons.svg#icon-star')
              | Manage reviews
          li
            a(href='#')
              svg
                use(xlink:href='img/icons.svg#icon-briefcase')

    .user-view__content
      .user-view__form-container
        h2.heading-secondary.ma-bt-md Your account settings
        form.form.form-user-data
          .form__group
            label.form__label(for='name') Name
            input#name.form__input(type='text', value='Jonas Schmedtmann', required)
          .form__group.ma-bt-md
            label.form__label(for='email') Email address
            input#email.form__input(type='email', value='admin@natours.io', required)
          .form__group.form__photo-upload
            img.form__user-photo(src='img/user.jpg', alt='User photo')
            a.btn-text(href='') Choose new photo
          .form__group.right
            button.btn.btn--small.btn--green Save settings
      .line &nbsp;
      .user-view__form-container
        h2.heading-secondary.ma-bt-md Password change
        form.form.form-user-settings
          .form__group
            label.form__label(for='password-current') Current password
            input#password-current.form__input(type='password', placeholder='••••••••', required, minlength='8')
          .form__group
            label.form__label(for='password') New password
            input#password.form__input(type='password', placeholder='••••••••', required, minlength='8')
          .form__group.ma-bt-lg
            label.form__label(for='password-confirm') Confirm password
            input#password-confirm.form__input(type='password', placeholder='••••••••', required, minlength='8')
          .form__group.right
            button.btn.btn--small.btn--green Save password
```

First we have our navigation with al the options and also the "Admin" navigation. There is a lot of duplicate code, in the shape of `li` elements. We can create a mixin in order to make our code cleaner.

The mixin wil be created "navItem", and we will create it based on one of the `li` elements. We will need to pass in the link, the text, the icon and the class (in order to set "side-nav--active" or none):

```pug
mixin navItem(link, text, icon, active)
    li.side-nav--active
          a(href='#')
            svg
              use(xlink:href='img/icons.svg#icon-settings')
            | Settings
```

Now we need to change the fixed items by the data coming from the arguments:

```pug
mixin navItem(link, text, icon, active)
    li(class=`side-nav${active ? 'side-nav--active' : ''}`)
          a(href=`${link}`)
            svg
              use(xlink:href=`img/icons.svg#icon-${icon}`)
            | #{text}
```

Now we can replace the `li` items by the mixin, passing in the right values as arguments.

The "Admin" sidebar will only be visible if the user is an admin, so we can add an `if` statement to test if the user role equals to "admin". We will use Javascript for that (using unbuffered code). we will have access to the user from this template, so we can test for `user.role`:

```pug
extend base

mixin navItem(link, text, icon, active)
    li(class=`side-nav${active ? 'side-nav--active' : ''}`)
          a(href=`${link}`)
            svg
              use(xlink:href=`img/icons.svg#icon-${icon}`)
            | #{text}

block content
    main.main
  .user-view
    nav.user-view__menu
      ul.side-nav
        +navItem('#', 'Settings', 'settings', true)
        +navItem('#', 'My bookings', 'briefcase')
        +navItem('#', 'My reviews', 'star')
        +navItem('#', 'Billing', 'credit-card')
      .admin-nav
        - if(user.role === 'admin')
            h5.admin-nav__heading Admin
            ul.side-nav
                +navItem('#', 'Manage tours', 'map')
                +navItem('#', 'Manage users', 'users')
                +navItem('#', 'Manage reviews', 'star')
                +navItem('#', 'Manage bookings', 'briefase')

    .user-view__content
      .user-view__form-container
        h2.heading-secondary.ma-bt-md Your account settings
        form.form.form-user-data
          .form__group
            label.form__label(for='name') Name
            input#name.form__input(type='text', value='Jonas Schmedtmann', required)
          .form__group.ma-bt-md
            label.form__label(for='email') Email address
            input#email.form__input(type='email', value='admin@natours.io', required)
          .form__group.form__photo-upload
            img.form__user-photo(src='img/user.jpg', alt='User photo')
            a.btn-text(href='') Choose new photo
          .form__group.right
            button.btn.btn--small.btn--green Save settings
      .line &nbsp;
      .user-view__form-container
        h2.heading-secondary.ma-bt-md Password change
        form.form.form-user-settings
          .form__group
            label.form__label(for='password-current') Current password
            input#password-current.form__input(type='password', placeholder='••••••••', required, minlength='8')
          .form__group
            label.form__label(for='password') New password
            input#password.form__input(type='password', placeholder='••••••••', required, minlength='8')
          .form__group.ma-bt-lg
            label.form__label(for='password-confirm') Confirm password
            input#password-confirm.form__input(type='password', placeholder='••••••••', required, minlength='8')
          .form__group.right
            button.btn.btn--small.btn--green Save password
```

With this we are done with the navigation bar, and we can continue with the user settings form. The personal data is in the `value` properties in the HTML `input` elements.

The `value` is kind of a pre-defined text we can add to an `input` element. And usually what we put there is the current value of that element (field), for instance the name of the user ("Jonas Schmendtmann"). So we can replace the user's name, email and photo by the values we get from the "user" object:

```pug
extend base

mixin navItem(link, text, icon, active)
    li(class=`${active ? 'side-nav--active' : ''}`)
          a(href=`${link}`)
            svg
              use(xlink:href=`img/icons.svg#icon-${icon}`)
            | #{text}

block content
    main.main
        .user-view
            nav.user-view__menu
                ul.side-nav
                    +navItem('#', 'Settings', 'settings', true)
                    +navItem('#', 'My bookings', 'briefcase')
                    +navItem('#', 'My reviews', 'star')
                    +navItem('#', 'Billing', 'credit-card')
                .admin-nav
                    - if(user.role === 'admin')
                        h5.admin-nav__heading Admin
                        ul.side-nav
                            +navItem('#', 'Manage tours', 'map')
                            +navItem('#', 'Manage users', 'users')
                            +navItem('#', 'Manage reviews', 'star')
                            +navItem('#', 'Manage bookings', 'briefase')

            .user-view__content
                .user-view__form-container
                    h2.heading-secondary.ma-bt-md Your account settings
                    form.form.form-user-data
                    .form__group
                        label.form__label(for='name') Name
                        input#name.form__input(type='text', value=`${user.name}`, required)
                    .form__group.ma-bt-md
                        label.form__label(for='email') Email address
                        input#email.form__input(type='email', value=`${user.email}`, required)
                    .form__group.form__photo-upload
                        img.form__user-photo(src=`/img/users/${user.photo}`, alt='User photo')
                        a.btn-text(href='') Choose new photo
                    .form__group.right
                        button.btn.btn--small.btn--green Save settings
                .line &nbsp;
                .user-view__form-container
                    h2.heading-secondary.ma-bt-md Password change
                    form.form.form-user-settings
                    .form__group
                        label.form__label(for='password-current') Current password
                        input#password-current.form__input(type='password', placeholder='••••••••', required, minlength='8')
                    .form__group
                        label.form__label(for='password') New password
                        input#password.form__input(type='password', placeholder='••••••••', required, minlength='8')
                    .form__group.ma-bt-lg
                        label.form__label(for='password-confirm') Confirm password
                        input#password-confirm.form__input(type='password', placeholder='••••••••', required, minlength='8')
                    .form__group.right
                        button.btn.btn--small.btn--green Save password
```

Now it we can add the route to the "view" router ("viewRoutes.js"). The route will be on "/me", and the controller will be "getAccount". this has to be a protected route, because we only should access it if we are logged in. So we need to use our `protect` middleware:

```javascript
const express = require('express');
const viewController = require('../controllers/viewController');
const authController = require('../controllers/authController');

// CREATE THE ROUTER:
const router = express.Router();

// CHECK IF THE USER IS LOGGED IN:
router.use(authController.isLoggedIn);

// ROUTES FOR THE VIEW PAGES:
router.get('/', viewController.getOverview); // Overview page
router.get('/tour/:slug', viewController.getTour); // Tour details page
router.get('/login', viewController.getLoginForm); // Login page
router.get('/me', authController.protect, viewController.getAccount); // User account page

// EXPORT THE ROUTER:
module.exports = router;
```

This `protect` middleware is very similar to `isLoggedIn`, which runs for all the requests, so we will be executing duplicate operations. In both functions (`authController.isLoggedIn()` and `authController.protect()`) we look for the user using `User.findById()`, so by using both funtions at the same time we will make this query twice. In order to avoid this, we can put the `isLoggedIn()` middleware only in the routes that are not protected (on protected routes the check on the user to see if it is logged will be done as well):

```javascript
const express = require('express');
const viewController = require('../controllers/viewController');
const authController = require('../controllers/authController');

// CREATE THE ROUTER:
const router = express.Router();

// ROUTES FOR THE VIEW PAGES:
// - On unprotected routes we will use the "isLoggedIn()" middleware in order to display the right header and options.
// - On protected routes, we will use the "protect()" middleware, which also checks if a user is logged in.
router.get('/', authController.isLoggedIn, viewController.getOverview); // Overview page
router.get('/tour/:slug', authController.isLoggedIn, viewController.getTour); // Tour details page
router.get('/login', authController.isLoggedIn, viewController.getLoginForm); // Login page
router.get('/me', authController.protect, viewController.getAccount); // User account page

// EXPORT THE ROUTER:
module.exports = router;
```

The only thing we do in `isLoggedIn()` that we do not do in `protect()` is adding the logged in user to the browser locals:

```javascript
// 4. Add the logged in user to the browser local variables:
res.locals.user = currentUser;
return next();
```

We can add this to the `protect()` middleware. We can put the logged in user into `req.user` (as it was before) and also into `res.locals`:

```javascript
// CHECK AUTHORISED USERS FOR PROTECTED ROUTES:
exports.protect = catchAsync(async (req, res, next) => {
  // 1. Get the token and check if it is there:
  let token;
  if (
    req.headers.authorization &&
    req.headers.authorization.startsWith('Bearer')
  ) {
    token = req.headers.authorization.split(' ')[1];
  } else if (req.cookies.jwt) {
    token = req.cookies.jwt;
  }

  if (!token) {
    return next(
      new AppError('You are not logged in! Please log in to get access.', 401)
    );
  }

  // 2. Verification of the token:
  const decoded = await promisify(jwt.verify)(token, process.env.JWT_SECRET);

  // 3. Check if the user still exists:
  const currentUser = await User.findById(decoded.id);
  if (!currentUser) {
    return next(
      new AppError(
        'The user belonging to this token does no longer exist"',
        401
      )
    );
  }

  // 4. Check if the user changed his password after the token was issued:
  if (currentUser.changedPasswordAfter(decoded.iat)) {
    return next(
      new AppError('User recently changed password! Please log in again', 401)
    );
  }

  // Grant access to protected route and add the user to the browser locals:
  req.user = currentUser;
  res.locals.user = currentUser;
  next();
});
```

Now we need to add the `getAccount()` controller to the "view" controller ("viewsController.js" file). In there we will just need to render the template. We do not even need to query for the user, because that has already been done in the `protect()` middleware:

```javascript
// GET THE USER ACCOUNT PAGE:
exports.getLoginForm = (req, res) => {
  // Render the template:
  res
    .status(200)
    .set(
      'Content-Security-Policy',
      "connect-src 'self' http://127.0.0.1:3000/ ws:"
    )
    .render('account', {
      title: 'Your account',
    });
};
```

The only thing left to do is to add the correct URL to the link in the header ("\_header.pug" file):

```pug
header.header
    nav.nav.nav--tours
        a.nav__el(href='/') All tours
    .header__logo
        img(src='/img/logo-white.png' alt='Natours logo')
    nav.nav.nav--user
        if user
            a.nav__el.nav__el--logout Log out
            a.nav__el(href='/me')
                img(src=`/img/users/${user.photo}` alt=`Photo of ${user.name}` class='nav__user-img')
                span= user.name.split(" ")[0]
        else
            a.nav__el(href='/login') Log in
```

With that we can already test the "/me" route, for admin and non-admin users (the sidebar will be different for both of them).

We notice we get an error after logging out: "jwt malformed". This is because we are trying to access the "/me" route withoout being logged in. This error will be displayed only in development. In production we will see something like: "Invalid token. Please sign in again!".

# Lesson 195: Updating User Data

We are now going to allow the users use the account page to update their name and email address. There are two ways in which we an do this:

1. Submit a POST request to our API, just as we did in our Login form.
2. A more traditional way, specifying the POST request in the form, along with the URL where the POST request should be sent to.

Using the second method we do not need Javascript for doing the request. Everything happens within the HTML form, which will then POST thedata to the endpoint in our backend that we specified.

However, the second method has its setbacks: it forces a page reload and it also requires to create yet another route and route handler in our backend. It also makes a little bit more difficult to handle errors.

Depending on the type of application we are building, it may make more sense to work on any of the two methods. For example, our application may not even need an API.

As an example, we will use the second method for the user's name and email, and the API request for the user's photo.

What we have to do in our form in order to submit it automatically is to specify the endpoint. We do that in the form, in the `action` attribute. We can decide to create an endpoint called "submit-user-data". We will also need to specify the `method`, which is "POST" in our case:

```javascript
extend base

mixin navItem(link, text, icon, active)
    li(class=`${active ? 'side-nav--active' : ''}`)
          a(href=`${link}`)
            svg
              use(xlink:href=`img/icons.svg#icon-${icon}`)
            | #{text}

block content
    main.main
        .user-view
            nav.user-view__menu
                ul.side-nav
                    +navItem('#', 'Settings', 'settings', true)
                    +navItem('#', 'My bookings', 'briefcase')
                    +navItem('#', 'My reviews', 'star')
                    +navItem('#', 'Billing', 'credit-card')
                .admin-nav
                    - if(user.role === 'admin')
                        h5.admin-nav__heading Admin
                        ul.side-nav
                            +navItem('#', 'Manage tours', 'map')
                            +navItem('#', 'Manage users', 'users')
                            +navItem('#', 'Manage reviews', 'star')
                            +navItem('#', 'Manage bookings', 'briefase')

            .user-view__content
                .user-view__form-container
                    h2.heading-secondary.ma-bt-md Your account settings
                    form.form.form-user-data(action='/submit-user-data' method='POST')
                    .form__group
                        label.form__label(for='name') Name
                        input#name.form__input(type='text', value=`${user.name}`, required)
                    .form__group.ma-bt-md
                        label.form__label(for='email') Email address
                        input#email.form__input(type='email', value=`${user.email}`, required)
                    .form__group.form__photo-upload
                        img.form__user-photo(src=`/img/users/${user.photo}`, alt='User photo')
                        a.btn-text(href='') Choose new photo
                    .form__group.right
                        button.btn.btn--small.btn--green Save settings
                .line &nbsp;
                .user-view__form-container
                    h2.heading-secondary.ma-bt-md Password change
                    form.form.form-user-settings
                    .form__group
                        label.form__label(for='password-current') Current password
                        input#password-current.form__input(type='password', placeholder='••••••••', required, minlength='8')
                    .form__group
                        label.form__label(for='password') New password
                        input#password.form__input(type='password', placeholder='••••••••', required, minlength='8')
                    .form__group.ma-bt-lg
                        label.form__label(for='password-confirm') Confirm password
                        input#password-confirm.form__input(type='password', placeholder='••••••••', required, minlength='8')
                    .form__group.right
                        button.btn.btn--small.btn--green Save password
```

> [!NOTE]  
> It is important to do always do this in the `form` element for the form we are submitting.

By doing this, when the user hits the "Save settings" button the form will be automatically submitted and the data will be sent using a POST request to the `/submit-user-data` endpoint. There are several ways in which the data is sent, but the default one is "url-encoded": all the data will be encoded in the URL like a query string.

The next step is to specify the `name` attibutes on the fields we want to send. They are on the two inputs of the form ("name" and "email") and their values will be sent with the request based on their `name` attributes.

```javascript
extend base

mixin navItem(link, text, icon, active)
    li(class=`${active ? 'side-nav--active' : ''}`)
          a(href=`${link}`)
            svg
              use(xlink:href=`img/icons.svg#icon-${icon}`)
            | #{text}

block content
    main.main
        .user-view
            nav.user-view__menu
                ul.side-nav
                    +navItem('#', 'Settings', 'settings', true)
                    +navItem('#', 'My bookings', 'briefcase')
                    +navItem('#', 'My reviews', 'star')
                    +navItem('#', 'Billing', 'credit-card')
                .admin-nav
                    - if(user.role === 'admin')
                        h5.admin-nav__heading Admin
                        ul.side-nav
                            +navItem('#', 'Manage tours', 'map')
                            +navItem('#', 'Manage users', 'users')
                            +navItem('#', 'Manage reviews', 'star')
                            +navItem('#', 'Manage bookings', 'briefase')

            .user-view__content
                .user-view__form-container
                    h2.heading-secondary.ma-bt-md Your account settings
                    form.form.form-user-data(action='/submit-user-data' method='POST')
                        .form__group
                            label.form__label(for='name') Name
                            input#name.form__input(type='text', value=`${user.name}`, required, name='name')
                        .form__group.ma-bt-md
                            label.form__label(for='email') Email address
                            input#email.form__input(type='email', value=`${user.email}`, required, name='email')
                        .form__group.form__photo-upload
                            img.form__user-photo(src=`/img/users/${user.photo}`, alt='User photo')
                            a.btn-text(href='') Choose new photo
                        .form__group.right
                            button.btn.btn--small.btn--green Save settings
                .line &nbsp;
                .user-view__form-container
                    h2.heading-secondary.ma-bt-md Password change
                    form.form.form-user-settings
                        .form__group
                            label.form__label(for='password-current') Current password
                            input#password-current.form__input(type='password', placeholder='••••••••', required, minlength='8')
                        .form__group
                            label.form__label(for='password') New password
                            input#password.form__input(type='password', placeholder='••••••••', required, minlength='8')
                        .form__group.ma-bt-lg
                            label.form__label(for='password-confirm') Confirm password
                            input#password-confirm.form__input(type='password', placeholder='••••••••', required, minlength='8')
                        .form__group.right
                            button.btn.btn--small.btn--green Save password
```

Those ("name" and "email") will be the name of the fields in the body of the request our application receives.

> [!NOTE]  
> Only fields with a `name` attribute will be sent when we submit the form.

We can now implement the "/submit-user-data" route in the "View" router ("viewRoutes.js"). It will be handled by a new controller in the "Views" controller, called `updateUserData()`:

```javascript
const express = require('express');
const viewController = require('../controllers/viewController');
const authController = require('../controllers/authController');

// CREATE THE ROUTER:
const router = express.Router();

// ROUTES FOR THE VIEW PAGES:
// - On unprotected routes we will use the "isLoggedIn()" middleware in order to display the right header and options.
// - On protected routes, we will use the "protect()" middleware, which also checks if a user is logged in.
router.get('/', authController.isLoggedIn, viewController.getOverview); // Overview page
router.get('/tour/:slug', authController.isLoggedIn, viewController.getTour); // Tour details page
router.get('/login', authController.isLoggedIn, viewController.getLoginForm); // Login page
router.get('/me', authController.protect, viewController.getAccount); // User account page

router.post('/submit-user-data', viewController.updateUserData); // Update user data (form action)

// EXPORT THE ROUTER:
module.exports = router;
```

We can now create the `updateUserData()` handler in the "Views" controller ("viewController.js"). The first thing we want to do here is to take a look at the body:

```javascript
// UPDATE USER'S DATA (FORM ACTION):
exports.updateUserData = (req, res, next) => {
  console.log('UPDATING USER', req.body);
};
```

If we send the form now, we will see that the action is not finishing. This is because we are not sending any response back, so the "request-response" cycle is not closed. Anyway, after sending the form, we will see the following logged to the console:

```shell
UPDATING USER {}
```

We are not getting any data in the request body, because we need to add another middleware in order to parse data coming from the form. We need to do that in our "app.js" file. We will add it close to the `bodyParser()` function. It is still an Express built-in middleware (`url.encoded`). To it we can pass in some settings:

- `extended: true`: this allows us to pass more complex data, although it is not necessary in this case.
- `limit: '10kb'`: we need to define a limit,as we did in `express.json()`.

```javascript
// Body parser (reading data from the body into 'req.body'):
app.use(express.json({ limit: '10kb' }));
app.use(express.urlencoded({ extended: true, limit: '10kb' }));
app.use(cookieParser());
```

If we try to send the form again we will get the following logged to the console:

```shell
UPDATING USER { name: 'Laura Wilson', email: 'laura@example.com' }
```

This means now we have the form data connected to the `updateUserData()` handler, and we can update the user based on this new data. For that, fist of all we will need to import the "User" model into "viewController.js":

```javascript
const Tour = require('../models/tourModel');
const User = require('../models/userModel');
const catchAsync = require('../utils/catchAsync');
const AppError = require('../utils/appError');
```

Then, we can await `findByIdAndUpdate()` in order to identify the user and update the data (we will need to mark the function as aynchronous and wrap it into `catchAsync()` in order to catch all the errors).

The ID we are looking for is at `req.user.id`:

```javascript
// UPDATE USER'S DATA (FORM ACTION):
exports.updateUserData = catchAsync(async (req, res, next) => {
  const updatedUser = User.findByIdAndUpdate(req.user.id);
});
```

One thing we have not done yet is to protect this route in the "View" router ("viewRoutes.js"), because only that we will have the "user" on the request, and also we will only want to access this route if we are logged in:

```javascript
// ROUTES FOR THE VIEW PAGES:
// - On unprotected routes we will use the "isLoggedIn()" middleware in order to display the right header and options.
// - On protected routes, we will use the "protect()" middleware, which also checks if a user is logged in.
router.get('/', authController.isLoggedIn, viewController.getOverview); // Overview page
router.get('/tour/:slug', authController.isLoggedIn, viewController.getTour); // Tour details page
router.get('/login', authController.isLoggedIn, viewController.getLoginForm); // Login page
router.get('/me', authController.protect, viewController.getAccount); // User account page

router.post(
  '/submit-user-data',
  authController.protect,
  viewController.updateUserData
); // Update user data (form action)

// EXPORT THE ROUTER:
module.exports = router;
```

Once we have done that, we can continue with the data update. The next step is to add the new data to the `findByIdAndUpdate()` function:

```javascript
// UPDATE USER'S DATA (FORM ACTION):
exports.updateUserData = catchAsync(async (req, res, next) => {
  const updatedUser = await User.findByIdAndUpdate(req.user.id, {
    name: req.body.name,
    email: req.body.email,
  });
});
```

> [!NOTE]  
> "name" and "email" are the names of the fields because we were defined that way in the "name" attribute for the inputs in the HTML form.

We only pass in the name and email to the update request to ensure nothing but those properties will be updated. We want to avoid that some hacker adds some more fields to the HTML form and submits unwanted data, like passwords and stuff like that. Besides, passwords are always handled separately (we should never update passwords using `findByIdAndUpdate()`, because it will not trigger the `save()` middleware that will encrypt our password).

We can continue with our options:

- We want to set `new` to "true", to specify we want the updated document as the result.
- We also want to run the validators, so we need to set `runValidators` to "true" as well.

```javascript
// UPDATE USER'S DATA (FORM ACTION):
exports.updateUserData = catchAsync(async (req, res, next) => {
  const updatedUser = await User.findByIdAndUpdate(
    req.user.id,
    {
      name: req.body.name,
      email: req.body.email,
    },
    {
      new: true,
      runValidators: true,
    }
  );
});
```

After submitting the data on the website we want to come back to the User account page, but with the updated data. For that we will need to render the "account" page again. There is a difference, though: **we need to pass in the user**, because otherwise the user that the template is going to use is the one that is coming from the `protect()` middleware:

```javascript
// UPDATE USER'S DATA (FORM ACTION):
exports.updateUserData = catchAsync(async (req, res, next) => {
  // Update the user data:
  const updatedUser = await User.findByIdAndUpdate(
    req.user.id,
    {
      name: req.body.name,
      email: req.body.email,
    },
    {
      new: true,
      runValidators: true,
    }
  );

  // Reload the "account" page to show the updated data:
  res
    .status(200)
    .set(
      'Content-Security-Policy',
      "connect-src 'self' http://127.0.0.1:3000/ ws:"
    )
    .render('account', {
      title: 'Your account',
      user: updatedUser,
    });
});
```

We can test now that the changes are persisted when submitting the form, and that Mongoose validators work: for instance we will get an error like "Validation failed: email: Please provide a valid email" if we try to input an invalid email address. The user experience is not the best, though, because the error will be displayed on a different page. This is why sometimes it is better to use the API in order to update data.

# Lesson 196: Updating User Data with Our API

Just as we did for the login functionality, we are going to make an API call from the frontend. We need to create a new JS file for that, which we are going to call "updateSettings.js". We will update the name, email and later we will also update the password from this file.

First we will create and `updateData()` function in "updateSettings.js" and then we will call it from "index.js".

Before writing any Javascript code, we need to remove the `action` and `method` attributes from the form in the template:

```pug
extend base

mixin navItem(link, text, icon, active)
    li(class=`${active ? 'side-nav--active' : ''}`)
          a(href=`${link}`)
            svg
              use(xlink:href=`img/icons.svg#icon-${icon}`)
            | #{text}

block content
    main.main
        .user-view
            nav.user-view__menu
                ul.side-nav
                    +navItem('#', 'Settings', 'settings', true)
                    +navItem('#', 'My bookings', 'briefcase')
                    +navItem('#', 'My reviews', 'star')
                    +navItem('#', 'Billing', 'credit-card')
                .admin-nav
                    - if(user.role === 'admin')
                        h5.admin-nav__heading Admin
                        ul.side-nav
                            +navItem('#', 'Manage tours', 'map')
                            +navItem('#', 'Manage users', 'users')
                            +navItem('#', 'Manage reviews', 'star')
                            +navItem('#', 'Manage bookings', 'briefase')

            .user-view__content
                .user-view__form-container
                    h2.heading-secondary.ma-bt-md Your account settings
                    //- WITHOUT API:
                    //- form.form.form-user-data(action='/submit-user-data' method='POST')

                    //- WITH API:
                    form.form.form-user-data
                        .form__group
                            label.form__label(for='name') Name
                            input#name.form__input(type='text', value=`${user.name}`, required, name='name')
                        .form__group.ma-bt-md
                            label.form__label(for='email') Email address
                            input#email.form__input(type='email', value=`${user.email}`, required, name='email')
                        .form__group.form__photo-upload
                            img.form__user-photo(src=`/img/users/${user.photo}`, alt='User photo')
                            a.btn-text(href='') Choose new photo
                        .form__group.right
                            button.btn.btn--small.btn--green Save settings
                .line &nbsp;
                .user-view__form-container
                    h2.heading-secondary.ma-bt-md Password change
                    form.form.form-user-settings
                        .form__group
                            label.form__label(for='password-current') Current password
                            input#password-current.form__input(type='password', placeholder='••••••••', required, minlength='8')
                        .form__group
                            label.form__label(for='password') New password
                            input#password.form__input(type='password', placeholder='••••••••', required, minlength='8')
                        .form__group.ma-bt-lg
                            label.form__label(for='password-confirm') Confirm password
                            input#password-confirm.form__input(type='password', placeholder='••••••••', required, minlength='8')
                        .form__group.right
                            button.btn.btn--small.btn--green Save password
```

The first step is to create the `updateData()` function in "updateSettings.js". This function will receive as an input the name and email. We are going to use Axios to create the API call itself (so we will need to import the Axios library).

The API call must be inside of a "try/catch" block so that in case there are any errors we can handle them. In case there is an error, we want to display an alert as we did in the Login form (we need to import the `showAlert()` function for that):

```javascript
/* eslint-disable */
import axios from 'axios';
import { showAlert } from './alerts';

// UPDATE USER DATA (NAME, EMAIL):
export const updateUserData = (name, email) => {
  try {
  } catch (err) {
    // Display an alert with the error message:
    showAlert('error', err.response.data.message);
  }
};
```

Let's now do the HTTP request. For that, we need to await the promise coming from the Axios request, so we will need to mark the function as asynchronous:

```javascript
/* eslint-disable */
import axios from 'axios';
import { showAlert } from './alerts';

// UPDATE USER DATA (NAME, EMAIL):
export const updateUserData = async (name, email) => {
  // Make the request to the "/updateMe" API endpoint:
  try {
    // API request:
    const res = await axios();
    }
  } catch (err) {
    // Display an alert with the error message:
    showAlert('error', err.response.data.message);
  }
};
```

Now we can continue with the options:

- The `method` must be "PATCH".
- The `url` is "http://127.0.0.1:3000/api/v1/users/updateMe". For this route we do not have to specify the user ID, as we had to do in "Update User". Of course, we will change this "localhost" URL when we deploy the application to production.
- In `data`, we specify the body that we will send along with the request, that will include the "name" and "email" that come in as arguments.

```javascript
/* eslint-disable */
import axios from 'axios';
import { showAlert } from './alerts';

// UPDATE USER DATA (NAME, EMAIL):
export const updateUserData = async (name, email) => {
  // Make the request to the "/updateMe" API endpoint:
  try {
    // API request:
    const res = await axios({
      method: 'PATCH',
      url: 'http://127.0.0.1:3000/api/v1/users/updateMe',
      data: {
        email,
        name,
      },
    });
  } catch (err) {
    // Display an alert with the error message:
    showAlert('error', err.response.data.message);
  }
};
```

After this we can define the action in case of success. If we get a "success" message back, we want to display an alert saying "Data updated successfully!":

```javascript
/* eslint-disable */
import axios from 'axios';
import { showAlert } from './alerts';

// UPDATE USER DATA (NAME, EMAIL):
export const updateUserData = async (name, email) => {
  // Make the request to the "/updateMe" API endpoint:
  try {
    // API request:
    const res = await axios({
      method: 'PATCH',
      url: 'http://127.0.0.1:3000/api/v1/users/updateMe',
      data: {
        email,
        name,
      },
    });

    // Display an alert:
    if (res.data.status === 'success') {
      showAlert('success', 'User data updated successfully!');
    }
  } catch (err) {
    // Display an alert with the error message:
    showAlert('error', err.response.data.message);
  }
};
```

> [!NOTE]  
> `res.data.status` is the status we define in each of our responses.

Now we have to use it in "index.js". For that, first we have to import the function:

```javascript
// IMPORTS FROM OTHER MODULES:
import '@babel/polyfill';
import { displayMap } from './mapbox';
import { login, logout } from './login';
import { updateUserData } from './updateSettings';
```

Next up we have to select the form from the page, using the class defined for the form un the Pug template: `.form-user-data`:

```javascript
// DOM ELEMENTS:
const mapBox = document.getElementById('map');
const loginForm = document.querySelector('.form--login');
const logoutBtn = document.querySelector('.nav__el--logout');
const userDataForm = document.querySelector('.form-user-data');
```

And finally we can do something similar to what we did for the Login form, lsitening to the user data form submission:

- First, we prevent the default behaviour in order to avoid reloading the page after the submission.
- Then we get the "name" and "email" from the form inputs.
- Finally, we call the `updateUserData()` function, passing in the "name" and "email".

```javascript
// LISTEN TO USER DATA FORM SUBMISSION:
if (userDataForm) {
  userDataForm.addEventListener('submit', (e) => {
    // Prevent form default behaviour:
    e.preventDefault();

    // Get the email and password from the form:
    const name = document.getElementById('name').value;
    const email = document.getElementById('email').value;

    // Call the "updateUserData" function:
    updateUserData(name, email);
  });
}
```

> [!NOTE]  
> Behind the scenes, Parcel should be bundling these files together, building the "build.js" file.

# Lesson 197: Updating User Password with Our API

We are going to use our API to update the user's password. For that, we could create the `updatePassword()` function in "updateSettings.js". That function would look exactly the same as `updateData()`. So, instead of doing that, we can change a little bit `updateData()` so that it allows us to change both the user data and password.

First we are going th change its name to `updateSettings()`. And instead of paassing in the "name" and "email", we will pass in an object with all the data we want to change, and also a string for the type of data we want to change, that will be either "data" or "password".

Then, in the current function, the data to be changed in the `/updateMe` API call will be "data", instead of "email" and "name":

```javascript
/* eslint-disable */
import axios from 'axios';
import { showAlert } from './alerts';

// UPDATE USER DATA (NAME, EMAIL) OR PASSWORD:
// - "data" is an object containing the data we want to change
// - "type" is either "data" or "password"
export const updateSettings = async (data, type) => {
  // Make the request to the "/updateMe" API endpoint:
  try {
    // API request:
    const res = await axios({
      method: 'PATCH',
      url: 'http://127.0.0.1:3000/api/v1/users/updateMe',
      data,
    });

    // Display an alert and reload the page if success:
    if (res.data.status === 'success') {
      showAlert('success', 'User data updated successfully!');
    }
  } catch (err) {
    // Display an alert with the error message:
    showAlert('error', err.response.data.message);
  }
};
```

When we are updating the password we will need to call a different URL (`/updateMyPassword`). We can use a ternary operator in order to determine which URL we want to call depending on the "type" string:

```javascript
/* eslint-disable */
import axios from 'axios';
import { showAlert } from './alerts';

// UPDATE USER DATA (NAME, EMAIL) OR PASSWORD:
// - "data" is an object containing the data we want to change
// - "type" is either "data" or "password"
export const updateSettings = async (data, type) => {
  // Make the request to the "/updateMe" API endpoint:
  try {
    // Determine the URL based on the "type":
    const url = `http://127.0.0.1:3000/api/v1/users/${
      type === 'password' ? 'updateMyPassword' : 'updateMe'
    }`;

    // API request:
    const res = await axios({
      method: 'PATCH',
      url,
      data,
    });

    // Display an alert and reload the page if success:
    if (res.data.status === 'success') {
      showAlert('success', 'User data updated successfully!');
    }
  } catch (err) {
    // Display an alert with the error message:
    showAlert('error', err.response.data.message);
  }
};
```

We need to do the same for the "success" message, so that we clearly show whether the password or the data has been sucessfully updated:

```javascript
/* eslint-disable */
import axios from 'axios';
import { showAlert } from './alerts';

// UPDATE USER DATA (NAME, EMAIL) OR PASSWORD:
// - "data" is an object containing the data we want to change
// - "type" is either "data" or "password"
export const updateSettings = async (data, type) => {
  // Make the request to the "/updateMe" API endpoint:
  try {
    // Determine the URL based on the "type":
    const url = `http://127.0.0.1:3000/api/v1/users/${
      type === 'password' ? 'updateMyPassword' : 'updateMe'
    }`;

    // API request:
    const res = await axios({
      method: 'PATCH',
      url,
      data,
    });

    // Display an alert and reload the page if success:
    if (res.data.status === 'success') {
      showAlert('success', `${type.toUpperCase()} updated successfully!`);
    }
  } catch (err) {
    // Display an alert with the error message:
    showAlert('error', err.response.data.message);
  }
};
```

We now need to change how we call this `updateSettings()` function in "index.js", and we will be able to see if it works for the user data update.

First we need to import `updateSetings()` instead of `updateData()`:

```javascript
// IMPORTS FROM OTHER MODULES:
import '@babel/polyfill';
import { displayMap } from './mapbox';
import { login, logout } from './login';
import { updateSettings } from './updateSettings';
```

And then we need to change how we call the function from the user data form:

```javascript
// LISTEN TO USER DATA FORM SUBMISSION:
if (userDataForm) {
  userDataForm.addEventListener('submit', (e) => {
    // Prevent form default behaviour:
    e.preventDefault();

    // Get the email and password from the form:
    const name = document.getElementById('name').value;
    const email = document.getElementById('email').value;

    // Call the "updateUserData" function:
    updateSettings({ name, email }, 'data');
  });
}
```

Now all we have left to do is to read the "password" fields from the "Password change" form and use them to call the `updateSettings()` function, specifying "password" as the type.

For that first we will need to select the "Password change" form (identified by the `form-user-settings` class):

```javascript
// DOM ELEMENTS:
const mapBox = document.getElementById('map');
const loginForm = document.querySelector('.form--login');
const logoutBtn = document.querySelector('.nav__el--logout');
const userDataForm = document.querySelector('.form-user-data');
const userPasswordForm = document.querySelector('.form-user-settings');
```

And then we can build the event listener for the form submission like we did for the user data form:

- First, we prevent the default behaviour in order to avoid reloading the page after the submission.
- Then we get the "passwordCurrent" , "password" and "passwordConfirm" from the form inputs (those are the exact prpoerty names expected by the API endpoint).
- Finally, we call the `updateSettings()` function, passing in the object with "passwordCurrent", "password" and "passwordConfirm" properties and the type "password".

```javascript
// LISTEN TO USER PASSWORD FORM SUBMISSION:
if (userPasswordForm) {
  userPasswordForm.addEventListener('submit', (e) => {
    // Prevent form default behaviour:
    e.preventDefault();

    // Get the password fields from the form:
    const passwordCurrent = document.getElementById('password-current').value;
    const password = document.getElementById('password').value;
    const passwordConfirm = document.getElementById('password-confirm').value;

    // Call the "updateUserData" function:
    updateSettings({ passwordCurrent, password, passwordConfirm }, 'password');
  });
}
```

If we now test this in the browser, it works, but after updating the password the input values are still in the form. We need to delete them after the API call is sucessful. This is something we should do in "index.js" as well, because that file handles everything related to the UI.

`updateSettings()` is and asynchronous function, so it is going to return a promise, so we can await that promise, so that we wait until it finishes before we can do some other stuff (we need to mark the handler function as "async"). Then, we need to select the form fields again and clear them:

```javascript
// LISTEN TO USER PASSWORD FORM SUBMISSION:
if (userPasswordForm) {
  userPasswordForm.addEventListener('submit', async (e) => {
    // Prevent form default behaviour:
    e.preventDefault();

    // Get the password fields from the form:
    const passwordCurrent = document.getElementById('password-current').value;
    const password = document.getElementById('password').value;
    const passwordConfirm = document.getElementById('password-confirm').value;

    // Call the "updateUserData" function:
    await updateSettings(
      { passwordCurrent, password, passwordConfirm },
      'password'
    );

    // Clear the form input fields:
    document.getElementById('password-current').value = '';
    document.getElementById('password').value = '';
    document.getElementById('password-confirm').value = '';
  });
}
```

Now we get our fields cleared after updating the password.

The password update process take some time, because of the encryption. We should give the user some type of feedback that there is something happening in the background. In order to keep it simple, we will just change the text on the button. Then, when the API call is finished, we will put "SAVE PASSWORD" label back.

The first step is to select the button, using one of its classes. None of the existing ones is really unique, so we can add a new one: "btn--save-password":

```pug
extend base

mixin navItem(link, text, icon, active)
    li(class=`${active ? 'side-nav--active' : ''}`)
          a(href=`${link}`)
            svg
              use(xlink:href=`img/icons.svg#icon-${icon}`)
            | #{text}

block content
    main.main
        .user-view
            nav.user-view__menu
                ul.side-nav
                    +navItem('#', 'Settings', 'settings', true)
                    +navItem('#', 'My bookings', 'briefcase')
                    +navItem('#', 'My reviews', 'star')
                    +navItem('#', 'Billing', 'credit-card')
                .admin-nav
                    - if(user.role === 'admin')
                        h5.admin-nav__heading Admin
                        ul.side-nav
                            +navItem('#', 'Manage tours', 'map')
                            +navItem('#', 'Manage users', 'users')
                            +navItem('#', 'Manage reviews', 'star')
                            +navItem('#', 'Manage bookings', 'briefase')

            .user-view__content
                .user-view__form-container
                    h2.heading-secondary.ma-bt-md Your account settings
                    //- WITHOUT API:
                    //- form.form.form-user-data(action='/submit-user-data' method='POST')

                    //- WITH API:
                    form.form.form-user-data
                        .form__group
                            label.form__label(for='name') Name
                            input#name.form__input(type='text', value=`${user.name}`, required, name='name')
                        .form__group.ma-bt-md
                            label.form__label(for='email') Email address
                            input#email.form__input(type='email', value=`${user.email}`, required, name='email')
                        .form__group.form__photo-upload
                            img.form__user-photo(src=`/img/users/${user.photo}`, alt='User photo')
                            a.btn-text(href='') Choose new photo
                        .form__group.right
                            button.btn.btn--small.btn--green Save settings
                .line &nbsp;
                .user-view__form-container
                    h2.heading-secondary.ma-bt-md Password change
                    form.form.form-user-settings
                        .form__group
                            label.form__label(for='password-current') Current password
                            input#password-current.form__input(type='password', placeholder='••••••••', required, minlength='8')
                        .form__group
                            label.form__label(for='password') New password
                            input#password.form__input(type='password', placeholder='••••••••', required, minlength='8')
                        .form__group.ma-bt-lg
                            label.form__label(for='password-confirm') Confirm password
                            input#password-confirm.form__input(type='password', placeholder='••••••••', required, minlength='8')
                        .form__group.right
                            button.btn.btn--small.btn--green.btn--save-password Save password
```

Now we can use it in order to select and change the label of the button in the event listener for the Password form submission. We will change the label to "Updating..." before getting the values from the form and calling the `updateSettings()` function and then change it back to "Save password" before the function has finished:

```javascript
// LISTEN TO USER PASSWORD FORM SUBMISSION:
if (userPasswordForm) {
  userPasswordForm.addEventListener('submit', async (e) => {
    // Prevent form default behaviour:
    e.preventDefault();

    // Change the button label while updating:
    document.querySelector('.btn--save-password').textContent = 'Updating...';

    // Get the password fields from the form:
    const passwordCurrent = document.getElementById('password-current').value;
    const password = document.getElementById('password').value;
    const passwordConfirm = document.getElementById('password-confirm').value;

    // Call the "updateUserData" function:
    await updateSettings(
      { passwordCurrent, password, passwordConfirm },
      'password'
    );

    // Clear the form input fields and restore the button label:
    document.querySelector('.btn--save-password').textContent = 'Save password';
    document.getElementById('password-current').value = '';
    document.getElementById('password').value = '';
    document.getElementById('password-confirm').value = '';
  });
}
```
