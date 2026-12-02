<img width="1815" height="867" alt="Django Restaurant Administration Dashboard" src="https://github.com/user-attachments/assets/7c880c0f-9c21-4b11-a633-fe10e9f3c2e4" />

# Ex02 Django ORM Web Application
## Date: 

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

class FoodItem(models.Model):
    food_id = models.AutoField(primary_key=True)
    food_name = models.CharField(max_length=100)
    restaurant_name = models.CharField(max_length=100)
    category = models.CharField(max_length=50)
    price = models.IntegerField()
    rating = models.FloatField()
    is_available = models.BooleanField(default=True)

    def __str__(self):
        return self.food_name

admin.py

from django.db import models


# FOOD ITEM MODEL
class FoodItem(models.Model):
    food_id = models.AutoField(primary_key=True)
    food_name = models.CharField(max_length=100)
    restaurant_name = models.CharField(max_length=100)
    category = models.CharField(max_length=50)
    price = models.IntegerField()
    rating = models.FloatField()
    is_available = models.BooleanField(default=True)

    def __str__(self):
        return self.food_name
'''        

## OUTPUT

<img width="1815" height="867" alt="Django Restaurant Administration Dashboard" src="https://github.com/user-attachments/assets/7c880c0f-9c21-4b11-a633-fe10e9f3c2e4" />


## RESULT
Thus the program for creating E-commerce website database using ORM hass been executed successfully
