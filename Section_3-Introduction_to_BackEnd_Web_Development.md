# Table of Contents

1. [Lesson 25: An Overview on How the Web Works](#lesson-25-an-overview-on-how-the-web-works)
2. [Lesson 27: Front-End vs. Back-End Web Development](#lesson-27-front-end-vs-back-end-web-development)
3. [Lesson 28: Static vs. Dynamic vs. API](#lesson-28-static-vs-dynamic-vs-api)

# Lesson 25: An Overview on How the Web Works

In order to know how the Web works, let's see what happens each time we type an URL into a browser in order to open a webpage or each time we request data from an API (which is actually the same): the most simple answer is that the browser (client) sends a **request** to the server where the webpage is hosted. The server sends back a **response** which will contain the webpage that we just requested. This process is called the **request-response model**, or **client-server architecture**.

Let's imagine we want to access Google Maps by typing `https://www.google.com/maps` in the browser. This URL contains the following elements:

- Protocol used in the connection (`https` or `http`).
- Domain name (`www.google.com`).
- Resource: (`/maps`).

The domain name is not actually the real address of the server we are trying to access, but just a nice name that is easy for us to memorise. So we need a way of converting the domain name to the real address of the server and that happens through a DNS (Domain Name Server). DNS are special servers that are like the "phone books" of the Internet.

So **the first step that happens when we request a webpage is that the browser makes a request to a DNS**. The DNS will match the URL to the server's real IP address (e.g. `https://216.58.211.206:443`) and send it back to the browser. This happens through our ISP (Internet Services Provider).

The IP address contains the following elements:

- Protocol (`https` or `http`).
- IP address (`216.58.211.206`).
- Port number (default `443` for https and `80` for http). The port identifies a specific service running on a server. We can think of it as a sub-address. The port has nothing to do with the resource (the resource will be sent afterwards in the HTTP request).

Once we have the real web address **a TCP/IP socket connection is established between the browser and the server**, which are now finally connected. This connection is kept alive for the entire time it takes to transfer all the files from the website.

TCP is the "Transmission Control Protocol" and IP is the "Internet Protocol", and together they are communication protocols that define exactly how the data travels accross the internet.

> [!NOTE] A communication protocol is a system of rules that allow two or more parties to communicate.

Now it is the time to make our **HTTP request**, where HTTP stands for "Hypertext Transfer Protocol". HTTP is yet another communication protocol that allows clients to communicate with servers based on requests-responses. A request message will look something like this:

```
GET /maps HTTP/1.1

Host: www.google.com
User-Agent: Mozilla/5.0
Accept-Language: en-US

<BODY>
```

The beginning of the message is the most important part, called the **start line**. It contains:

- The HTTP method used in the request. The most important ones are:
  - "GET" for requesting data.
  - "POST" for sending data.
  - "PUT" and "PATCH" to modify data.
- The request target (resource). If it is empty (a "/"), then we will be accessing the website root.
- The HTTP version.

The next part of the request are the **request headers**, which is just some information we send about the request itself. There are tons of headers available, like the browser we are using, the time of the request, the user language and meny others.

Then, in the case we are sending data to the server, there will be a **request body**, containing the data for example coming from an HTML form.

> [!NOTE] The main difference between HTTP and HTTPS requests are that HTTPS requests are encrypted, using TLS or SSL (which are yet more protocols).

Our request now hit the server, which will be working on it until it has the website ready to be sent back. And it will send it back using an **HTTP response**, which will look quite similar to the request, containing a start line, headers and body:

```
HTTP/1.1 200 OK

Date: Fri, 18 Jan 2021
Content-Type: text/html
Transfer-Encoding: chunked

<BODY>
```

The **start line**, includes:

- The HTTP version
- The status code
- The status message

Status code and message let the client know whether the request has been successful or not.

The **response headers** add information about the response itself. There are also a ton of different headers and we can even make up our own. What is different about the response headers is that are backend developers who create them and send them back in the response.

The last part is the **response body**, which is present in most of the responses. And it is also the developer who specifically sends back the body in the response. We have already done this by using `response.end()`. The body should typically include the HTML code of the webpage, or JSON data coming from an API.

When we request a webpage there will be many more requests and responses, because when we do the first request all we get back is the initial HTML file. That file will then be scanned for all the assets it needs to build the entire website such as JS files, CSS files, images or other. For each of these files the client will make a different HTTP request to the server, so this back and forth between client and server happens for every single file that is included in the website.

There can, however be several requests happening at the same time but the amount is limited because otherwise the connection would start to slow down.

Finally, **when all the files have arrived the website is rendered in the browser** according to the HTML, CSS and JS specifications.

As the final piece of this puzzle, we will analyse how TCP/IP works:

- First, the job of TCP break down the requests and responses in multiple chunks called "packets" before they are set. Then, once they get to their destination it will re-assemble all the packets into the original request or response so that the message arrives at its destination as quick as possible (this process is more efficient than sending the entire website in one big chunk).
- Second, the job of the IP protocol is to send and route all these packets through the internet ensuring all of them arrive to the destination they should go, using IP addresses on each packet.

# Lesson 27: Front-End vs. Back-End Web Development

In order to distinguish between the front-end and the back-end of a webpage and web development in general we still can consider the client-server architecture we talked about before.

**Front-end development** is about everything that happens in the web browser: defining and building the final website that is going to be visible to the user. A front-end developer uses the basic technologies HTTP, CSS and JS which together form the **Front-end technology stack**. Many modern front-end developers add more stuff to this tech stack, like React, Angular, Redux or GraphQL in order to make their life easier.

**Back-end development** is about all that happens in the web server (and that is invisible to the final user). A simple server is a computer which is connected to the Internet and that:

- Stores the website files, like HTML, CSS and images.
- Runs an HTTP server, which is capable of understanding URLs, requests and also delivering responses. This is the piece which communicates with the browser using requests and responses (it is like the bridge between the server and the webpage).

A simple server like the one described above is called a **static server** because the only thing it can do is serve static files to a client via HTTP.

If we need a webpage which delivers dynamic content or needs to interact with data, we will need a **dynamic server**, where we will have our app running, the static files and the HTTP server all talking to each other. There will be times when we will also need to access databases from our application. We can use databases to store our users, application data or text to fill in our templates.

Usual stuff we can do in our back-end is to create user profiles, perform logins, send emails, handle payments, retrieve and send data requests from the webpage, manupilate data in the database, fill in templates, etc.

Our **Back-end stack** will be Node.JS as our dynamic web server and MongoDB as database.

**Full-stack** refers to web developers who can work on both the front and the back-end. But these developers are becoming rare lately because front-end development is becoming more and more complex these days.

# Lesson 28: Static vs. Dynamic vs. API

In a **static website**, the develper uploads the final files to the web server. These files usually include HTML, CSS, JS and images, and are the exact same files that the server will later send to the browser when the website is requested. The browser will then take these files and render them as they are. This means there is no work done in the backend (there is no backend code). There is also no application whatsoever running.

**Dynamic websites** usually contain a database. There is also an application running (like a Node.JS app) which fetches data from the database and then together with a predefined template builds each page that the user requests dynamically based on data coming from the database. Each time the browser requests a page, that page is built using HTML, CSS and JS files which will then send back to the browser. This whole process is sometimes called **server-side rendering**. We call them "dynamic" because the content can change anytime based on the data or user actions.

**Web applications** are dynamic websites with some functionality such as logging in, creating user profiles, searching for stuff, etc. Websites, like Wordpress sites, can be generated dynamically as well, but they are just for "reading".

Traditionally, there were only static and dynamic websites. But in recent years, thanks to how powerful browsers have become on the client side, we are seeing more and more websites which are basically based on APIs.

In **API-powered webpages** we also have a database and an app which fetches data from the database each time the browser requests a page. The difference with a dynamic website is that in API-powered webpages we only send the data to the browser, usually in the JSON data format, and not the entire website. The website will then be assembled in the client, by pluging the data into some sort of template, usually using some sort of fancy framework like React, Angular or Vue. API-powered webpages are often called **client-side rendered**.

> [!NOTE] API stands for "Application Programming Interface". And high-level speaking it is a piece of software which can be used by another piece of software to allow applications to talk to each other.

The APIs we build with Node.JS can be consumed from other applications, not only browsers, which is a huge advantage of building APIs instead of server-side rendered webpages (the data could be consumed from IOS, android, Mac or Windows native apps using the same source of data, for instance).
