// TODO: add new commands to cheat sheet  

In this chapter, we create a website with a template (HTML) which uses variables from the context.
We also implement some simple tests to check if the path to the two pages is correct.  

*You can find the code in the [beginners-ch03-template_context_test](https://github.com/Zolske/Django_Tutorial_WVincent/tree/beginners-ch03-template_context_tests) branch.*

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
*Note: `request` is how we named the `HttpRequest` object.*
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

### The `render()` Shortcut Function
In Django, `render()` is a shortcut function that combines:  
1. Loading a template
2. Filling it with context data
3. Returning an `HttpResponse` object  

Instead of writing multiple lines to load a template, pass it context, and return a response, `render()` does all of that in one step.  

**Syntax**:  
`render(request, template_name, context=None, content_type=None, status=None, using=None)`
- **request**:       The HttpRequest object (must be the first argument).
- **template_name**: The path to your template file (string). Example: "app_name/template.html"
- **context      (*optional*)**: A dictionary containing data you want to pass to the template. *e.g.`{"name": "Alice"}`*
- **content_type (*optional*)**: Sets the MIME type (default: "text/html").
- **status       (*optional*)**: Lets you specify an HTTP status code (default: 200).
- **using        (*optional*)**: Specifies which template engine to use (if multiple are configured).  

### The Template Language
Django uses templates to create static content and a special syntax for inserting dynamic content.  
Templates are the presentation layer in Django, providing a convenient way to generate HTML files that can also include CSS, JavaScript, and media such as images.  

**Note**: By default, Django's template loading engine looks for a "templates" subdirectory in each app. Django chooses the first template it finds whose name matches. Place the HTML file in a subdirectory within the app's templates directory, to prevent the wrong file been loaded if two apps use the same name.  

*E.g. directory: ~pages/templates/about.html~ -> pages/templates/pages/about.html = `render(request, "pages/about.html")`*  

#### Comments
Content within `{% comment %}` and `{% endcomment %}` will not be displayed on the page, optional notes can be left in the first tag as shown in the example below:
```html
{% comment "Optional note" %}
    <p>Commented out text with {{ create_date|date:"c" }}</p>
{% endcomment %}
```

## Template Context
Whenever a Django template is rendered, a context is also created. This context is a dictionary-like object with variable names for keys and variable values as values. When you render a template with a given context, every key in the context dictionary becomes a variable in the template that you can access and use.
```python
# pages/views.py
# ... same as code sniped above ...
def about_page_view(request):
    context = {
        "name": "Alice",           # string
        "age" : 42,                # int
    }
    return render(request, "pages/about.html", context) 
```
To display the context in our template, the syntax for variables is to surround the variable name with brackets `{}`, *e.g. `{{ name }}` will be rendered as `Alice`*.  
Create the following HTML file `pages/templates/pages/about.html` and inspect the result after running the dev server:
```html
<!-- pages/templates/pages/about.html -->
<h1>About page</h1>
<p>My name is {{ name }}, and I am  {{ age }} years old.</p>
```

## Tests
- **Unit tests** check a piece of functionality in isolation. They run faster and are easier to maintain.
- **Integration tests** check multiple linked pieces. They run slower and are harder to maintain, because a failure can come from multiple sources.  

The Python standard library contains a built-in testing framework called [unittest](https://docs.python.org/3/library/unittest.html) that uses [TestCase](https://docs.python.org/3/library/unittest.html#unittest.TestCase) instances and a long list of [assert methods](https://docs.python.org/3/library/unittest.html#assert-methods) to check for and report failures.  
Django's testing framework provides several extensions on top of Python. For example, several Django-specific [additional assertions](https://docs.djangoproject.com/en/5.0/topics/testing/tools/#assertions), and four test case classes:
- [SimpleTestCase](https://docs.djangoproject.com/en/5.0/topics/testing/tools/#simpletestcase), *is used when a database is unnecessary*
- [TestCase](https://docs.djangoproject.com/en/5.0/topics/testing/tools/#testcase), *is used when you want to test the database*
- [TransactionTestCase](https://docs.djangoproject.com/en/5.0/topics/testing/tools/#transactiontestcase), *is helpful to test [database transactions](https://docs.djangoproject.com/en/5.0/topics/db/transactions/) directly*
- [LiveServerTestCase](https://docs.djangoproject.com/en/5.0/topics/testing/tools/#django.test.LiveServerTestCase), *launches a live server thread for testing with browser-based tools like Selenium*

**Note**: methods in "unittest" and "django.test" are written in camelCase rather than the more Pythonic snake_case pattern. 

- Save your tests in the apps `tests.py` file.

- The following tests check the two URLs for the websites return the 200 status codes.
```python
# pages/tests.py
from django.test import SimpleTestCase

class HomepageTests(SimpleTestCase):
    def test_url_exists_at_correct_location(self):
        response = self.client.get("/")
        self.assertEqual(response.status_code, 200)

class AboutpageTests(SimpleTestCase):
    def test_url_exists_at_correct_location(self):
        response = self.client.get("/about/")
        self.assertEqual(response.status_code, 200)
```
- Run the tests with the command `python3 manage.py test`
```bash
(.venv) $ python3 manage.py test                 # stop with 'Ctrl + C'
Found 2 test(s).
System check identified no issues (0 silenced).
..
----------------------------------------------------------------------
Ran 2 tests in 0.003s

OK
```
*If you see an error such as AssertionError: 301 != 200, you likely forgot to add the trailing slash to "/about" above. The web browser knows to add a slash if not provided automatically, but that causes a 301 redirect, not a 200 success response!*