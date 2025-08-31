# Virtual Environment

|command|explanation|
|---|---|
|`python3 -m venv .venv`|create virtual environment named `.venv`|
|`source .venv/bin/activate`|activate virtual environment|
|`deactivate`|deactivate virtual environment in Linux and Windows|

# Django
Remember to activate the virtual environment!  

|command|explanation|
|---|---|
|`python3 -m pip install django~=5.0.0`|'~=' install the latest of Django 5.0.x|
|`django-admin startproject django_project .`|create a Django "**project**" in the current `.` directory named "django_project", without subdirectory|
|`python3 manage.py runserver `|run local dev server, "`CTRL` + `C`" to stop|
|`python3 manage.py migrate`|applies the changes from the migration to the DB|
|`python3 manage.py startapp my_app`|create an "**app**" named "my_app"|


