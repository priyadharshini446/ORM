
# Ex02 Django ORM Web Application
## Date:2/12/2026

## AIM
To develop a Django application to manage an online food delivery platform like Zomato/Swiggy using Object Relational Mapping (ORM).

### STEP 1:
Clone the problem from GitHub

### STEP 2:
Create a new app in Django project

### STEP 3:
Enter the code for admin.py and models.py

### STEP 4:
Execute Django admin and create details for 10 books

## PROGRAM
'''
models.py
from django.db import models
from django.contrib import admin

class Restaurant(models.Model):
    rid = models.IntegerField()
    rname = models.CharField(max_length=100)
    location = models.CharField(max_length=100)
    cuisine = models.CharField(max_length=100)
    rating = models.FloatField()

class RestaurantAdmin(admin.ModelAdmin):
    list_display = ('rid', 'rname', 'location', 'cuisine', 'rating')

admin.py

from django.contrib import admin
from .models import Restaurant, RestaurantAdmin

admin.site.register(Restaurant, RestaurantAdmin)
'''        

## OUTPUT

<img width="1815" height="867" alt="Django Restaurant Administration Dashboard" src="https://github.com/user-attachments/assets/7c880c0f-9c21-4b11-a633-fe10e9f3c2e4" />


## RESULT
Thus the program for creating E-commerce website database using ORM hass been executed successfully
