// TODO

## Initial set up
[*see previous chapter for "how to"*](https://github.com/Zolske/Django_Tutorial_WVincent/wiki/Beginners-%E2%80%90-Ch02-%E2%80%90-%22Hello-World%22)
1. create a project `django_project` with an app `pages`
2. register the app in `django_project/settings.py`
3. update the "app-urls" `pages/urls`:
```python
# pages/urls.py
from django.urls import path
from .views import home_page_view, about_page_view  # import views

urlpatterns = [
    path("about/", about_page_view),                # define paths with view functions
    path("", home_page_view), 
]
```
4. redirect the root-path from "projects-`django_project/urls.py`" to the "app-`pages/urls.py`":
```python
# django_project/urls.py
from django.contrib import admin
from django.urls import path, include  # import 'include'

urlpatterns = [
    path("admin/", admin.site.urls),
    path("", include("pages.urls")),   # redirect to 'pages/urls.py'
]
```
5. update the "app-view" `pages/views.py`:
```python
# pages/views.py
from django.http import HttpResponse
from django.shortcuts import render


def home_page_view(request):           # view function return string
    return HttpResponse("Homepage")


def about_page_view(request):          # view function return html page
    return render(request, "pages/about.html")
```
## Django Templates

### The Template Language
Django uses templates to create static content and a special syntax for inserting dynamic content.