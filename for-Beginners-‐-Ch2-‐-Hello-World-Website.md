# for Beginners - Ch2 - Hello World Website

## How a website request works 
1. you enter the domain name into the browser's search bar, *e.g. www.google.com*
2. the browser looks up the unique "**I**nternet **P**rotocol" address for the domain name via the "**D**omain **N**anme **S**ystem",  
*e.g. `ping www.google.com`, which was for me `142.250.187.196`*
3. the browser establishes a network connection to the web server
4. the browser sends an HTTP request for the desired resource, *e.g. the homepage*
5. the website processes the request and returns an HTTP response with the content
6. the browser renders the webpage

## Djangos main task
- map URLs to view logic for rendering pages
- provide an abstraction layer for interacting with a database
- display HTML-like code via a templating system

## Django Architecture
![django_architecture](https://github.com/user-attachments/assets/d34343f4-7463-4067-8990-9f1d1f61f321)
1. **URL Dispatcher** (*`urls.py`*) searches through the "configured URL patterns" and stops at the first matching View.
2. **View** (*`views.py`*) assembles the requested data and styling before generating an HTTP Response back to the browser.
3. **Model** (*`model.py`*) defines database tables, behaviours, and supports queries from the Database, this data is then sent back to the View, which in most cases then sends it to a Template for rendering.
4. **Template** is primarily an HTML file but can be in any text-based format (XML, JSON)

## Model-View-Template *(+URL)* vs Model-View-Controller

||M-V-T *+U*|M-V-C|
|---|---|---|
|**Model**|Manages data and core business logic|Manages data and core business logic|
|**View**|Describes *which* data is sent to the user, but not its presentation|Renders data from the model in a particular format|
|**Template**|Presents the data as HTML with optional CSS, JavaScript, and static assets|**NO**: *is analogous to the "Template" in Django*|
|**URL Configuration**|Regular expression components configured to a View|---|
|**Controller**|**NO**: *is divided into a Django "View" and "URL dispatcher"*|Accepts user input and performs application-specific logic|
