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
Routes that contain wildcards are called dynamic routes (as opposed to static routes) and match more than one URL at the same time. A simple wildcard consists of a name enclosed in angle brackets (e.g. <name>) and accepts one or more characters up to the next slash (/). 

## HTTP REQUEST METHODS