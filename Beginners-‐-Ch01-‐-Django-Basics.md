This chapter covers the very basics of Django and how to set up a project.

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

### Model-View-Template *(+URL)* vs Model-View-Controller

||M-V-T *+U*|M-V-C|
|---|---|---|
|**Model**|Manages data and core business logic|Manages data and core business logic|
|**View**|Describes *which* data is sent to the user, but not its presentation|Renders data from the model in a particular format|
|**Template**|Presents the data as HTML with optional CSS, JavaScript, and static assets|**NO**: *is analogous to the "Template" in Django*|
|**URL Configuration**|Regular expression components configured to a View|---|
|**Controller**|**NO**: *is divided into a Django "View" and "URL dispatcher"*|Accepts user input and performs application-specific logic|

## Virtual Environments
Creates an independent environment in which app packages and libraries are isolated from the rest of the OS!  
**Always install and upgrade from within your project's virtual environment!**  
Depending on your terminal setup, you may see the name you gave to your virtual environment prefixed to your prompt, *e.g. `(.venv)` which is the conventional name*.

```bash
# Linux
$ python3 -m venv .venv                   # create virtual environment named .venv
$ source .venv/bin/activate               # activate virtual environment

# Windows
$ python -m venv .venv                    # create virtual environment named .venv
$ Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
$ .venv\Scripts\Activate.ps1              # activate virtual environment

$ pip -V                                  # check if not sure, should be on the path of your project

(.venv) $ deactivate                      # deactivate virtual environment in Linux and Windows
```

## PyPI (Python Package Index)
PyPI is the central location for all Python projects, including Django itself.

```bash
$ sudo apt-get install python3-pip        # install latest pip version
$ sudo apt update && sudo apt upgrade     # update/upgrade all packages on Linux
```
## Django

### Install Django
1. Activate your project's virtual environment!
```bash
(.venv) $ python3 -m pip install django~=5.0.0    # '~=' install the latest of Django 5.0.x
```

### Create A Django Project
Create a "**project**" with the name `django_project` in the current `.` directory, without creating the unnecessary subdirectory of `django_project`.
```bash
(.venv) $ django-admin startproject django_project .
```

### The Development Server
Django includes a built-in, lightweight local development web server.  
The server runs on port 8000 on the IP address 127.0.0.1, which is known as the "loop back address" because no data is sent from our computer (host) to the local network or internet; instead, it is "looped back" on itself so the computer sending the data becomes the recipient.
```bash
(.venv) $ python3 manage.py runserver             # press "CTRL + C" to stops the server
```
After running the server for the first time, a local SQLite database is created.

### Django's Project structure
```bash
$ tree -a -L 2         # '-a' all, '-L 2' two levels deep
├── db.sqlite3         # created after the local development server is run for the first time
├── django_project     # django "project" named 'django_project'
│   ├── __init__.py    # indicates to Pythan that the folder contains packages
|   ├── asgi.py        # configures an optional "Asynchronous Server Gateway Interface" application
│   ├── settings.py    # controls our Django project's overall settings
│   ├── urls.py        # tells Django which pages to build in response to a browser or URL request
│   └── wsgi.py        # configures a "Web Server Gateway Interface" application, Django's default setting
├── manage.py          # not part of Django project, execute various Django management commands,
│                      # such as running the local web server or creating a new app
├── .venv              # hidden folder containing the 'virtual environment'
│   ├── ...
```

### Migrations
Migrations are special scripts Django creates automatically to track changes to the database.  
As a project grows over time, there are often many changes to the Django database models that define the structure of a database and all its tables. The Django migrations framework allows developers to track changes over time and change the database to match the configurations within a specific migrations file.

Django includes several "**built-in apps**" (*admin, auth, ...*) that make changes to the database after creating the project for the first time.  
To apply the changes to the DB from the migration files, user the `migrate` command.
```bash
(.venv) $ python3 manage.py migrate   # applies the changes from the migration to the DB
```

### Apps
The "**Project**" is the base of the application, which itself contains "**built-in apps**" (*admin, auth,...*).  
The "**App**" functions as a module which extends the functionality of the project, its root directory can be placed into any other project. Separate any functionality of the Website into Apps.  

#### Creating an App
Run the following command **above** your "Django project" directory.
```bash
(.venv) $ python3 manage.py startapp my_app   # create app with the name 'my_app'
(.venv) $ tree
├── db.sqlite3
├── django_project        # django "project" named 'django_project'
│   ├── ...
├── manage.py
├── my_app                # django "app" named 'my_app'
    ├── migrations        # keeps track of any changes 'models.py' to stays in sync with our DB
    │   └── __init__.py
    ├── __init__.py
    ├── admin.py          # is a configuration file for the built-in Django Admin app
    ├── apps.py           # is a configuration file for the app itself
    ├── models.py         # is where we define our database models, which Django automatically
    │                     # translates into database tables
    ├── tests.py          # is for app-specific tests
    ├── urls.py           # need to be created manually, connect url requests to the View
    └── views.py          # is where we handle the request/response logic for our web app
```
#### Connecting the "App" to the "Project"
Django does not know by default about the app, you need to add it to the settings.
```bash
# django_project/settings.py
INSTALLED_APPS = [
    "django.contrib.admin",
    "django.contrib.auth",
    # ... some more "built-in apps" ...
    "my_app",             # add name of the app at the bottom of the list, remember ',' at the end!
]
```

### URL Dispatcher `urls.py`
All request to Django land in the "**project's**-`urls.py`" file.  
The request can then be matched with the "view-function" which is imported from the project's `view.py` file.  
Or redirected to an "**app**-`urls.py`" file, from where it then is matched with the app's "view-function" (*remember to manually create the app's `urls.py` file*).

### View `view.py`
A view is a Python function that accepts a Web request and returns a Web response.  
The response can be the HTML contents of a Web page, a redirect, a 404 error, an image, or almost anything.  
When a web page is requested, Django automatically creates a `HttpRequest` object that contains metadata about the request. Then Django loads the appropriate view, passing `HttpRequest` as the first parameter to the view function. The view is ultimately responsible for returning an `HttpResponse` object.

### Git, `.gitignore` and `requirements.txt`
It is best practice NOT to include certain files/directories:  
- the virtual environment (*e.g. `.venv`*) to keep the repo size small  
   - Create a `requirements.txt` file, which can be used to install dependencies manually after downloading the repo. 
- the `__pycache__` directory contains compiled byte code to speed up execution, but is recreated if missing
- the `db.sqlite3` database directory, which can contain confidential information and would be difficult to roll back with git 
 
1. Create or add to the `.gitignore` file, and list all files that you want to exclude from version control:
```bash
$ echo ".venv/\n__pycache__/\ndp.sqlite3" >> .gitignore     # '\n' new line
```
*Note: `/` at the end of a directory name in `.gitignore` means that all directories, no matter where they are, are ignored, e.g. `no/` ignores -> `no/more/`, `before/no` (not `before` but `no`)*   
2. Create the `requirements.txt` file, while the virtual environment is active:  
```bash
(.venv) $ pip freeze > requirements.txt      # remember to activate .venv
```
3. To install dependencies from a `requirements.txt` file after downloading repo:
```bash
(.venv) $  pip install -r requirements.txt   # remember to activate .venv
```

