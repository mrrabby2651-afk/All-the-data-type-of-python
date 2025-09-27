# All-the-data-type-of-python
# All the data type in python like Int, float, complex, string, Boolean, list, tuple, set, dictionary, Covertion.
# Numerical data type
# integer data type

age = 21
print(type(age))
print(age)

# class float data type
price = 20.50
print(type(price))
print(price)

# complex data type

a = 2 + 3j
print(type(a))
print(a)

# string data type

name = "rabby"
print(type(name))
print(name)

# boolean data type

x = 4>3
print(type(x))
print(x)

# list data type

fruits = ["banana","mango","orange","jackfruit"]
print(type(fruits))
print(fruits)

# added new item in list
fruits.append("strawberry")
print(fruits)
fruits[0]

# tuple Data type(oredered and mutable)
coordinates = (10, 20, 30)
print(type(coordinates))
print(coordinates)
Name = ("rabby", "sabbir", "likhon")
print(type(Name))
print(Name)

# set data type (unordered and unindexed)
myset = {"mouse", "keyboard", "monitor"}
print(myset)
print(type(myset))

# Dictionary data type (unordered and mutable)
user = {"name": "rabby", "age": 21, "address": "goloundo"}
print(user)
print(type(user))
print(f"{user['name']} is a {user['age']} years old and lives in {user['address']}")

# Data type convertion 
age = "21"
age = int(age)
print(type(age))
print(age + 2)

user_data = {
    "name": "rabby",
    "age": 21,
    "hobbies": ["football", "books", "coding"],
    "is_student": True
    }
    
print(f"{user_data['name']} is {user_data['age']} years old and his hoobies are {user_data ['hobbies']}   ")

