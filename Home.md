# Brief Introduction

<br>
Bottle is a fast, simple and lightweight WSGI micro web-framework for Python. It is distributed as a single file module and has no dependencies other than the Python Standard Library.<p>
The Bottle framework can be roughly divided into the following parts:<br>

### 1、Routing: <br>
* handle different requests with some designated functions;<br>
* support for clean and dynamic URLs;<br>
* make requests to function-call mapping;<br>

### 2、Templates:
* render the special syntax in the template into a string;<br>
* have a fast and pythonic built-in template engine, and importantly the template engine of Bottle can be arbitrarily specified, including mako, jinja2, cheetah;

### 3、Utilities:
* have some components to provide information related to processing requests, which could help to access data conveniently
* files, cookies, headers and other HTTP-related metadata

### 4、Server:
* support multiple WSGI-based default services by a built-in HTTP development server
<br>

# “Hello World” in a bottle

```
from bottle import route, run
@route('/hello/:name')
def index(name='World'):
    return '<b>Hello %s!</b>' % name
run(host='localhost', port=8080)
```
Run this script, visit http://localhost:8080/hello and you will see “Hello World!” 



## Overview
When a program receives a request, it would look for the corresponding view function according to URL, and the function could generate a  page that should be sent to the client. And besides, each differnet URL corresponds to different view functions, so that a mapping relationship exsits between them. Routing is the function that handles this kind of mapping relationship.<br><br>

In the example "Hello World", we link the /hello path to the hello() function, and the funtion returns the value of text "Hello World!", so when we run the code on localhost port 8080 and serve requests, a page that writes "Hello World" would show up.<br><br>

The implementations of routing include two parts:<br>
1. Generate URL mapping<br>
2. Match the correct view function according to the request

## Request Routing

In the last kind of the routing, we present a very simple web application with a single route. However, it is very unconvenient that an application just links with one route, actually we can bind more than one route to a single callback, and we can access them through keyword argurment by adding wildcards to URLs. <br>
Here is a simple example transformed from "Hello World":<br>

```
from bottle import route, run
@route('/')
@route('/hello/<name>')
def greet(name='Stranger'):
    return template('Hello {{name}}, how are you?', name=name)
```
<br>
Routes that contain wildcards are called dynamic routes (as opposed to static routes) and match more than one URL at the same time. A simple wildcard consists of a name enclosed in angle brackets (e.g. <name>) and accepts one or more characters up to the next slash (/). <br>

Each wildcard passes the covered part of the URL as a keyword argument to the request callback. And filters can be used to define more specific wildcards, and/or transform the covered part of the URL before it is passed to the callback. The syntax for the optional config part depends on the filter used. <br> For example: <br>

```
@route('/<action>/<user>')            
def user_api(action, user):
    ...

@route('/static/<path:path>')
def callback(path):
    return static_file(path, ...)
```

## HTTP REQUEST METHODS

The HTTP protocol defines several request methods for different tasks to indicate the action to be performed on the given resource.

* GET

The GET method is the default for all routes with no other method specified. These routes will match GET requests only. And GET request can only be used to get data.
```
@get('/login') # or @route('/login')
def login():
    return '''
        <form action="/login" method="post">
            Username: <input name="username" type="text" />
            Password: <input name="password" type="password" />
            <input value="Login" type="submit" />
        </form>
    '''
```

* HEAD

The HEAD method is used to ask for the response identical to the one that would correspond to a GET request, but without the response body. This is useful for retrieving meta-information about a resource without having to download the entire document. 

* POST

The POST method is commonly used for HTML form submission, committing an entity to a specified resource, usually resulting in a change of state or side effects on the server. The type of the request body is specified by the content type header.
```
@post('/login') # or @route('/login', method='POST')
def do_login():
    username = request.forms.get('username')
    password = request.forms.get('password')
    if check_login(username, password):
        return "<p>Your login information was correct.</p>"
    else:
        return "<p>Login failed.</p>"
```

* PUT

The PUT method is used to add resources or replace the representation of the target resources with the payload in the request.

* DELETE

The DELETE request method is used to delete the specified resource.

* OPTIONS

The OPTIONS method is used to get the communication options supported by the destination resource.