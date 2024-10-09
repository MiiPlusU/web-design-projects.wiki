# Setup Django Backend
Make the directory
`mkdir django-todo-react`

navigate into it
`cd django-todo-react`

install virtual env
`python3 -m venv myenv`

activate virtual env
`source myenv/bin/activate`

install django in venv
`pip install django`

verify installation version
`django-admin --version`

create a new django project called backend
`django-admin startproject backend`

navigate to backend project
`cd backend`

start your new django app
`python manage.py startapp todo`

update your database models with current changes
`python manage.py migrate`

start your server #runs on localhost://8000
'python manage.py runserver'
ctr c to cancel

## Register App
In settings.py, add todo app
## Application definition

`INSTALLED_APPS = [`
    `'django.contrib.admin',`
    `'django.contrib.auth',`
    `'django.contrib.contenttypes',`
    `'django.contrib.sessions',`
    `'django.contrib.messages',`
    `'django.contrib.staticfiles',`
    `'todo',`
`]`

`define your db model`
`from django.db import models`

`Create your models here.`

`class Todo(models.Model):`
    `title = models.CharField(max_length=120)`
    `description = models.TextField()`
    `completed = models.BooleanField(default=False)`

    `def _str_(self):`
        `return self.title`

Generate migration files based on your new model
`python manage.py makemigrations todo`

apply changes to migration files
`python manage.py migrate todo`

Register model to django admin interface, you'll also be registering the admin list view
`from django.contrib import admin`
`from .models import Todo`

`class TodoAdmin(admin.ModelAdmin):`
    `list_display = ('title', 'description', 'completed')`

`# Register your models here.`

`admin.site.register(Todo, TodoAdmin)`

Create the User account to access your admin interface, it'll prompt you to create a username, password, and email, don't forget it
`python manage.py createsuperuser`

Run the server again
`python manage.py runserver`

Navigate to http://localhost:8000/admin in your web browser. And log in with the username and password that was created earlier:
![image](https://github.com/user-attachments/assets/218c5ac0-b95c-4b7f-8e9e-96102d4324df)

You can create, edit, and, delete Todo items using this interface:
![image](https://github.com/user-attachments/assets/890f5b84-bdf8-41db-80c0-6095e3318ff6)

## Setting up the APIs
create an API using the Django REST framework.
`pip install djangorestframework`
**Django REST Framework (DRF) is a powerful toolkit for building Web APIs in Django. It simplifies the creation of RESTful APIs, which allow communication between a client (like a web frontend, mobile app, or other system) and the backend.**

`pip install django-cors-headers`
**If you're building a frontend application (React, Vue, Angular, etc.) that communicates with a Django backend via API, and they are hosted on different domains (or ports), you'll need CORS to allow the frontend to access the backend.
Ex: If your frontend is hosted on http://localhost:3000 and your Django backend API is hosted on http://localhost:8000, browsers will block requests due to security policies unless you explicitly allow it using CORS headers.**

You need to add rest_framework and corsheaders to the list of installed applications. Open the backend/settings.py file in your code editor and update the INSTALLED_APPS and MIDDLEWARE sections:

`# Application definition

INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'corsheaders',
    'rest_framework',
    'todo',
]

MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
    'corsheaders.middleware.CorsMiddleware',
]`

Add this to bottom of backend/settings.py file
CORS_ORIGIN_WHITELIST = [
     'http://localhost:3000'
]

## Creating serializers
You will need serializers to convert model instances to JSON so that the frontend can work with the received data.

create todo/serializers.py file and update it with the below
**Serialization: Converts complex data types (like model instances) into Python data types that can then be easily rendered into JSON, XML, or other formats for APIs**:
`from rest_framework import serializers`
`from .models import Todo`

`class TodoSerializer(serializers.ModelSerializer):`
    `class Meta:`
        `model = Todo`
        `fields = ('id', 'title', 'description', 'completed')`

## Creating the View
in todo/view.py:
`from django.shortcuts import render
from rest_framework import viewsets
from .serializers import TodoSerializer
from .models import Todo

## Create your views here.
class TodoView(viewsets.ModelViewSet):
    serializer_class = TodoSerializer
    queryset = Todo.objects.all()`

Restart the Server
`python manage.py runserver`

navigate to `http://localhost:8000/api/todos`
![image](https://github.com/user-attachments/assets/3efe9f47-241d-42bd-a127-4f9a95fa4578)

You can CREATE a new Todo item using the interface:
![image](https://github.com/user-attachments/assets/3a5af2b2-61cb-4aed-8292-423ef72768de)

Play around with it, you can also perform DELETE and UPDATE operations on specific Todo items using the id primary keys. Use the address structure /api/todos/{id} and provide an id. ex Add 1 to the URL to examine the Todo item with the id of “1”. Navigate to http://localhost:8000/api/todos/1 in your web browser:
![image](https://github.com/user-attachments/assets/33bb733d-1046-4521-8bc6-d0f8dcbb8ff5)






# Setting Up the Frontend
`npx create-react-app frontend` : creates the project
`cd frontend`
`npm start` : starts the app on **http://localhost:3000**

`npm install bootstrap@4.6.0 reactstrap@8.9.0 --legacy-peer-deps`
installs bootstrap and reactstrap to provide user interface tools.

Open index.js in your code editor and add bootstrap.min.css:
`import React from 'react';
import ReactDOM from 'react-dom';
import 'bootstrap/dist/css/bootstrap.css';
import './index.css';
import App from './App';
import reportWebVitals from './reportWebVitals';

ReactDOM.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>,
  document.getElementById('root')
);

// If you want to start measuring performance in your app, pass a function
// to log results (for example: reportWebVitals(console.log))
// or send to an analytics endpoint. Learn more: https://bit.ly/CRA-vitals
reportWebVitals();`

open App.js
add component code and ui code
this is where component code lives and some ui stuff

create a components folder in src dir
`mkdir src/components`

create a Modal.js file 
**This code creates a CustomModal class and it nests the Modal component that is derived from the reactstrap library.**

**This code also defined three fields in the form:**

**title**
**description**
**completed**
**These are the same fields that we defined as properties on the Todo model in the backend.**

**The CustomModal receives activeItem, toggle, and onSave as props:**

**activeItem represents the Todo item to be edited.**
**toggle is a function used to control the Modal’s state (i.e., open or close the modal).**
**onSave is a function that is called to save the edited values of the Todo item.**

Next, you will import the CustomModal component into the App.js file.

Revisit the src/App.js file with your code editor and replace the entire contents with code

make react server now talk to django api server
Revisit the first terminal window and ensure the server is running. If it is not running, use the following command:
`python manage.py runserver` in the backend folder

**To make requests to the API endpoints on the backend server, you will install a JavaScript library called axios.**
`npm install axios@0.21.1` or `npm install axios` in the frontend folder

then add "proxy": "http://localhost:8000" to package.json in the frontend folder
**The proxy will help in tunneling API requests to http://localhost:8000 where the Django application will handle them. Without this proxy, you would need to specify full paths:**

revisit app.js, import axios and use it in the code
In this step, you will remove the hardcoded todoItems and use data from requests to the backend server. handleSubmit and handleDelete

Open the App.js file and replace it with the final version


**The refreshList() function is reusable that is called each time an API request is completed. It updates the Todo list to display the most recent list of added items.**

**The handleSubmit() function takes care of both the create and update operations. If the item passed as the parameter doesn’t have an id, then it has probably not been created, so the function creates it.**


Dependencies:
python3
pip