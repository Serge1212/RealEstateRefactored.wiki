You may find this page helpful to get to know everything that was done during this application refactoring.
You are here so that it means that you may be interested in:
* The overall description of the application.
* The before-refactoring code overview.
* The problem statement of Real Estate application development approach.

Before we start it's important to stop at one crucial point and realize that **this app has nothing conceptual with Real Estate subject area**. This project was intended to obtain more OOP & C# experience, but as the university requires to have a product area, the student selected the one suitable for them - Real Estate. _But essentially this project is a representation of RDBMS (Like MySQL, SQL Server, etc) via .Net/C#_.

Let's kick off!

## Part 1. Before-Refactoring Code Overview & Problems Statements.

Let's take a look at the project tree:

![image](https://user-images.githubusercontent.com/47915260/218203553-16a4a675-ca3f-44aa-add2-7fa65fae82a3.png)

The project structure is basically absent. All code like models and actual business logic are all in one place. This causes a scaling and readability problem. It means that as the application grows it will become more hard to work with as the unstructured mater will grow as well.

`Problem 1: All project components are unstructured.`

Let's move on and take a look at the entry point:

### Program.cs
```csharp
using System;

namespace RealEstateApp {
  internal class Program {
    static void Main(string[] args) {
      Database db = new Database();
      db.Load();
      Console.OutputEncoding = System.Text.Encoding.Unicode;
      Console.InputEncoding = System.Text.Encoding.Unicode;
      Console.WriteLine(Resource.textWelcome);
      Console.WriteLine(Resource.textAllTables);
      db.SendSQL("SHOW TABLES;");
      Console.WriteLine(Resource.textEnterCommand);

      string command;
      while ((command = Console.ReadLine()) != null)
      {
        if (command.ToLowerInvariant() == "exit")
          break;
        db.SendSQL(command);
      }
      db.Save();

    }
  }
}
```

