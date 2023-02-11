You may find this page helpful to get to know everything that was done during this application refactoring.
You are here so that it means that you may be interested in:
* The overall description of the application.
* The before-refactoring code overview.
* The problem statement of Real Estate application development approach.

Before we start it's important to stop at one crucial point and realize that **this app has nothing conceptual with Real Estate subject area**. This project was intended to obtain more OOP & C# experience, but as the university requires to have a product area, the student selected the one suitable for them - Real Estate. _But essentially this project is a representation of RDBMS (Like MySQL, SQL Server, etc) via .Net/C#_.

You may find the original code of the application here: https://github.com/Serge1212/RealEstateApp

This project supports database tables only. It means that you can store data in tables and select information from them, it's possible to join multiple tables to have more detailed relational information. Also you can modify tables and their states in many ways:
* Show all current tables in the database.
* Create tables.
* Drop tables.
* Rename tables.
* Rename columns.
* Delete columns.
* Add columns.
* Insert rows.
* Delete rows.
* Update rows.

Let's kick off!

## Part 1. Before-Refactoring Code Overview & Problems Statements.

Let's take a look at the project tree:

![image](https://user-images.githubusercontent.com/47915260/218203553-16a4a675-ca3f-44aa-add2-7fa65fae82a3.png)

The project structure is basically absent. All code like models and actual business logic are all in one place. This causes a scaling and readability problem. It means that as the application grows it will become more hard to work with as the unstructured mater will grow as well.

````diff
- Problem 1: All project components are unstructured.
````

***


Let's move on and take a look at the entry point:

### Program.cs
![image](https://user-images.githubusercontent.com/47915260/218282068-88936476-bf64-4165-a82e-184a1030262f.png)

What we can see in here:
  1. We create an instance of `Database` class, that is essentially the entire database engine.
  2. Calling the method `Load()` we get all DB state deserialized as a list of tables.
  3. We setup Console encoding so that it supports Cyrillic characters.
  4. Then we output the entry messages using keys to get the text from Resources.resx.
  5. Show all tables in a console.
  6. Listen for the commands in a continuous way performing them until "exit" command that stops the application execution.

As we are yet not aware of what the business logic actually does, but we can still identify one problem in here. The resources file. It seems to be convenient to have all text like exception messages, UI messages, etc in one place. But practically it's just an unnecessary excess. Picture the situation when you need to trace the root of cause of some exception, that was thrown in this app. It's not a big deal once you do it locally, the debugger will navigate you to the place where the problem occurs. But if you have this app deployed, it's gonna be quite difficult to trace the problem, especially for your teammates that might be not aware of all code implementation. Essentially, using .resx files will give another excess step towards problem investigation.
````diff
- Problem 2: Excessive resource file.
````

Let's move on.

We see that only Database instance is involved to perform everything in this app. The `Database` class is a partial class that has 3 parts:

![image](https://user-images.githubusercontent.com/47915260/218266577-25fa444b-7aa1-43f0-9147-ec62ed278aaa.png)

So now we're gonna take a look at the only class - `Database`. But keeping in mind that it's the partial class we're still need to consider that its code is separated into the different files. So each file we'll be viewing separately.

### Database.cs

![image](https://user-images.githubusercontent.com/47915260/218282121-d6556027-036a-41e2-9565-84c8c966be01.png)

The first method 
`Save(string filename = "base.dat")`
is used to save the state of all tables to .dat file. Basically it serializes all tables data. We can state that _Database class has a static context that holds all information about what a user does to the database_. Let's for now keep it in mind and go further.

The method 
`Load(string filename = "base.dat")`
does the opposite - it deserializes the database state into `tables` field. Also we have other private methods in this file that are gonna be used for "SQL commands" performing.

For the scope of this file, there's nothing to refactor yet globally, as the scope is quite thin.

But let's for now concentrate on what is coming to attention that we could refactor painlessly.

````diff
- Refactor point 1: using statement can be simplified.
````

````diff
- Refactor point 2: Some code blocks omit the curly brackets(take a look at "foreach" and "if" statements in this file).
````

### DisplayTable.cs

![image](https://user-images.githubusercontent.com/47915260/218283727-3fe9e147-f5aa-45e8-a048-41ee606e5164.png)

Huge one, right? What does it do essentially? The answer is simple - it prints out a table into UI. 
E.g.:
![image](https://user-images.githubusercontent.com/47915260/218285258-70479686-07de-4ed6-a2d8-b8c25b8b2225.png)

There are two points on this one:
 - Why does the `Database` class have so many responsibilities?
 - Why "5th wheel" instead of using some library?

