
In This chapter, we create a simple "Hello World" project with an app to demonstrate how a Django project is set up and the "Urls" are connected to the "View".  
*See [`beginners-ch02-hello_world`](https://github.com/Zolske/Django_Tutorial_WVincent/tree/beginners-ch02-hello_world) branch for full code example.*

## Setup
### Create Virtual Environment and activate it
```bash
$ python3 -m venv .venv
$ source .venv/bin/activate
```
### Install Django
```bash
(.venv) $ python3 -m pip install django~=5.0.0    # '~=' install the latest of Django 5.0.x
```

## Create and set up a "Django Project"
### Create the Django "hello_world" project
From the root of "your project", run the following command:
```bash
(.venv) $ django-admin startproject hello_world .   # create "Django project" 'hello_world'
```
### Create a "View" for the "Django Project"
1. Create a `views.py` file and add the following code:
```python
# hello_world/views.py
from django.http import HttpResponse

def home_page_view(request):
	return HttpResponse("Hello, World, from 'Django Project'!")
```

### Connect the "Django Project" "Urls" to the "View"
1. Add the following code to `urls.py` so that Django knows which View should be returned when the root-url is requested:
```python
# hello_world/urls.py
from django.contrib import admin
from django.urls import path
from hello_world.views import home_page_view  # import the view, omit extension '.py'

urlpatterns = [
    path('admin/', admin.site.urls),
    # add the path "" (is root) and the View function which will be called when requested
    path("", home_page_view),
]
```

## Add an App to the "Django Project"
Alle requests land in `hello_world/urls.py`, they need to be redirected to the app `hello_world_app/urls.py`
1. Create the app `hello_world_app` in the root of your project (*above `hello_world`*):
```bash
(.venv) $ python3 manage.py startapp hello_world_app
(.venv) $ tree -L 1
├── hello_world
├── hello_world_app
└── manage.py
```
2. Register the app with Django:
```python
# hello_world/settings.py
INSTALLED_APPS = [
    # ... some more "built-in apps" ...
    "hello_world_app",               # add name of the app at the bottom of the list
]
```
3. Add the function to the "App View", which will be called when a request is made:
```python
# hello_world_app/views.py
from django.shortcuts import render
from django.http import HttpResponse

def app_page_view(request):
	return HttpResponse("Hello, World, from 'Hello World App'!")
```
4. Create the `hello_world_app/urls.py` file and add the "App View" to it:
```python
# hello_world_app/urls.py
from django.urls import path
from .views import app_page_view

urlpatterns = [
    path("", app_page_view),       # add the path to the app_page_view
]
```
5. Update the "Django Project Urls" to redirect the request to the app.
```python
# hello_world/urls.py
from django.contrib import admin
from django.urls import path, include         # 'add include'
from hello_world.views import home_page_view  # import the view, omit extension '.py'

urlpatterns = [
    path('admin/', admin.site.urls),
    # add the path "" (root) with the View function,
    # which will be called when path is used for requested
    path("", home_page_view),
    # redirect requests starting with "app/" to the app's urls.py
    path("app/", include("hello_world_app.urls")),
]
```
## Run the development server to test paths
```python
(.venv) $ python3 manage.py runserver
```
- when you call [127.0.0.1:8000](http://127.0.0.1:8000/) you should get:  
`Hello, World, from 'Django Project'!`
- when you call [127.0.0.1:8000/app](http://127.0.0.1:8000/app/) you should get:  
`Hello, World, from 'Hello World App'!`

## Git and Requirements file 
1. Initialize a Git repository:
```bash
(.venv) $ init git
```
2. Ignore the virtual environment from your repository:
```bash
(.venv) $ echo ".venv" >> .gitignore
```
3. Create the requirements.txt file, while the virtual environment is active:  
```bash
(.venv) $ pip freeze > requirements.txt
```
- If you need to install dependencies from a repo after downloading which has a `requirements` file:  
```bash
(.venv) $  pip install -r requirements.txt   # remember to activate .venv
```
