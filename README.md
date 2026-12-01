# EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## Date:
## AIM

To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

## ALGORITHM

1. Create a Django project and an application.
2. Define the `Student` model with the required fields (Name and Email).
3. Run migrations to create the database table.
4. Configure URL routing for Home, Add, Update, and Delete operations.
5. Create the `home()` view to retrieve and display all student records.
6. Create the `add()` view to insert a new student record into the database.
7. Create the `update()` view to modify an existing student record using its ID.
8. Create the `delete()` view to remove a student record using its ID.
9. Design the HTML page with separate forms/buttons for Add, View, Update, and Delete operations.
10. Run the Django development server and perform all CRUD operations through the web browser.

## PROGRAM
```
views:
from django.shortcuts import render, redirect
from .models import Student


def home(request):
    res = Student.objects.all()
    return render(request, 'mano.html', {'result': res})


def create(request):
    if request.method == "POST":
        na = request.POST.get("nam")
        em = request.POST.get("emai")

        Student.objects.create(
            Name=na,
            Email=em
        )

    return redirect("home")


def update(request):
    if request.method == "POST":
        di = request.POST.get("id")

        stud = Student.objects.get(Idno=di)

        stud.Name = request.POST.get("nam")
        stud.Email = request.POST.get("emai")

        stud.save()

    return redirect("home")


def delete(request):
    if request.method == "POST":
        di = request.POST.get("id")

        Student.objects.get(Idno=di).delete()

    return redirect("home")

mano.html:

<html>
<head>
    <title>Student CRUD</title>
</head>

<body>

    <h1>Student CRUD</h1>

    <h3>Add Student</h3>

    <form action="{% url 'crea' %}" method="POST">
        {% csrf_token %}

        <label>Name:</label>
        <input type="text" name="nam" placeholder="Enter Name" required>

        <br>

        <label>Email:</label>
        <input type="email" name="emai" placeholder="Enter Email" required>

        <br>

        <button type="submit">Add</button>
    </form>

    <hr>

   <h3>View Students</h3>

<table border="1">
    <tr>
        <th>ID</th>
        <th>Name</th>
        <th>Email</th>
    </tr>

    <tr>
        <td>{{ i.Idno }}</td>
        <td>{{ i.Name }}</td>
        <td>{{ i.Email }}</td>
    </tr>
</table>

<br>

<form action="{% url 'home' %}" method="GET">
    <button type="submit">View</button>
</form>

    <h3>Update Student</h3>

    <form action="{% url 'up' %}" method="POST">
        {% csrf_token %}

        <label>ID:</label>
        <input type="text" name="id" placeholder="Enter ID" required>

        <br>

        <label>Name:</label>
        <input type="text" name="nam" placeholder="Enter New Name" required>

        <br>

        <label>Email:</label>
        <input type="email" name="emai" placeholder="Enter New Email" required>

        <br>

        <button type="submit">Update</button>
    </form>

    <hr>

    <h3>Delete Student</h3>

    <form action="{% url 'del' %}" method="POST">
        {% csrf_token %}

        <label>ID:</label>
        <input type="text" name="id" placeholder="Enter ID" required>

        <br>

        <button type="submit">Delete</button>
    </form>

</body>
</html>

models.py:

from django.db import models

class Student(models.Model):
    Idno = models.AutoField(primary_key=True)
    Name = models.CharField(max_length=100)
    Email = models.EmailField()

    def __str__(self):
        return self.Name

urls.py:

from django.contrib import admin
from django.urls import path
from app import views

urlpatterns = [
    path('admin/', admin.site.urls),

    path('', views.home, name='home'),
    path('create/', views.create, name='crea'),
    path('update/', views.update, name='up'),
    path('delete/', views.delete, name='del'),
]
```
## OUTPUT
<img width="1817" height="847" alt="Screenshot 2026-12-01 190718" src="https://github.com/user-attachments/assets/30002025-6c72-4a28-b034-bb744699ffcf" />



## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


