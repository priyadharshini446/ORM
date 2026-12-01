# Ex02 Django ORM Web Application
## Date: 1-12-2026
## Name:Priyadharshini S
## Ref.no:26001904
-
## AIM
To develop a Django application to manage an online food delivery platform like Zomato/Swiggy using Object Relational Mapping (ORM).



## ENTITY RELATIONSHIP DIAGRAM



## DESIGN STEPS

### STEP 1:
Clone the problem from GitHub

### STEP 2:
Create a new app in Django project

### STEP 3:
Enter the code for admin.py and models.py

### STEP 4:
Execute Django admin and create details for 10 books

## PROGRAM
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


  ```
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
```


## OUTPUT

<img width="1080" height="626" alt="WhatsApp Image 2026-12-01 at 2 28 19 PM" src="https://github.com/user-attachments/assets/69134168-da05-4c2a-9372-443ac7d4b1be" />



## RESULT
Thus the program for creating E-commerce website database using ORM hass been executed successfully
