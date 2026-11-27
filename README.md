# CS-340-Project-One

#  An explanation of the purpose of the CRUD Python module

The purpose of this project is to develop a reusable Python module(CRUD_Python_Module.py) to Create, Read, Update and Delete functionality for the Austin Animal Center(AAC) dataset in MongoDB.
# An explanation of how the module should be used

This module uses PyMongo, It provides integration with Python dictionaries and lists which fully support MongoDB's BSO data types and query operators("$set'),built-in connection authentication('authSource=admin') and clean error via 'PyMongoError'.

# Class Attributes ad CRUD Operations
The AnimalShelter class initializes a MongoClient connection using user provided credentials(username and password) to authenticate agaist MongoDB(localhost:27017) and connect to the aac databases and self.client, self.database, and self.collection):

_init_(self, username, password):
Authenticates the user(aacuser) and initializes the connection to aac.animals.

create(self, data):
Inserts into the animal colection using insert_one(), and returns True if acknowledge or False if error occurs.

read(self, data):
Search pairs, queries the animals collection using find() or empty list [].

update(self, query, update_data):
It runs update_many() and returns the integer count of modified documents.

delete(self, query):
Removes matching documents using delete_many() and returns the integer count of deleted documents.
