# MongoUnitOfWOrk
This is a step-by-step walkthrough on how to use MongoUnitOfWOrk.
You will need to have visual studio 2010 or above installed.
1. Create the Application
We will create a new Console Application as follows:
Open Visual Studio
File -> New -> Project
Select Console Application
Enter MongoUOWSample as the name
Select OK

2. Create the Entities
We will create a simple model for two classes: Library and Book.
Go to Project >> Add Item... 
Select Class and name it Entities.cs; 
Click Add and add the following two classes:

using System.Collections.Generic;
using Mongo.Data.Entity;

