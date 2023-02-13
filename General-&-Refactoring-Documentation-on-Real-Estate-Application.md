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
- Note 1: All project components are unstructured.
````

***


Let's move on and take a look at the entry point:

### Program.cs
```csharp
using System;

namespace RealEstateApp {
  internal class Program {
    static void Main(string[] args) {
      Database db = new Database();
      db.Load();
      Console.OutputEncoding = System.Text.Encoding.Unicode; //for cyrillic
      Console.InputEncoding = System.Text.Encoding.Unicode; //for cyrillic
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

What we can see in here:
  1. We create an instance of `Database` class, that is essentially the entire database engine.
  2. Calling the method `Load()` we get all DB state deserialized as a list of tables.
  3. We setup Console encoding so that it supports Cyrillic characters.
  4. Then we output the entry messages using keys to get the text from Resources.resx.
  5. Show all tables in a console.
  6. Listen for the commands in a continuous way performing them until "exit" command that stops the application execution.

As we are yet not aware of what the business logic actually does, but we can still identify one problem in here. The resources file. It seems to be convenient to have all text like exception messages, UI messages, etc in one place. But practically it's just an unnecessary excess. Picture the situation when you need to trace the root of cause of some exception, that was thrown in this app. It's not a big deal once you do it locally, the debugger will navigate you to the place where the problem occurs. But if you have this app deployed, it's gonna be quite difficult to trace the problem, especially for your teammates that might be not aware of all code implementation. Essentially, using .resx files will give another excess step towards problem investigation.
````diff
- Note 2: Excessive resource file.
````

Let's move on.

We see that only Database instance is involved to perform everything in this app. The `Database` class is a partial class that has 3 parts:

![image](https://user-images.githubusercontent.com/47915260/218266577-25fa444b-7aa1-43f0-9147-ec62ed278aaa.png)

So now we're gonna take a look at the only class - `Database`. But keeping in mind that it's the partial class we're still need to consider that its code is separated into the different files. So each file we'll be viewing separately.

### Database.cs

<details>
  <summary>Expand to see the code </summary>

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Runtime.Serialization.Formatters.Binary;

namespace RealEstateApp {
  [Serializable]
  public partial class Database {
    List<Table> tables;

    public void Save(string filename = "base.dat")
    {
      BinaryFormatter formatter = new BinaryFormatter();
      using (FileStream fs = new FileStream(filename, FileMode.OpenOrCreate))
      {
        formatter.Serialize(fs, tables);
      }
    }

    public void Load(string filename = "base.dat")
    {
      BinaryFormatter formatter = new BinaryFormatter();
      using FileStream fs = new FileStream(filename, FileMode.OpenOrCreate);
      if (fs.Length > 0)
                tables = (List<Table>)formatter.Deserialize(fs);
    }

    public Database()
    {
      tables = new List<Table>();
    }

    private void ShowTables()
    {
      Console.WriteLine(new string ('=', 20));
      foreach (Table t in tables)
        Console.WriteLine(t.TableName);
      Console.WriteLine(new string('=', 20));
    }

    private void CreateTable(
      string tableName,
      List<string> columnNames,
      List<string> columnTypes)
    {
      tables.Add(new Table(tableName, columnNames, columnTypes));
    }

    private Table FindTable(string tableName)
    {
      foreach (Table t in tables)
        if (t.TableName == tableName)
          return t;
      return null;
    }

    private void DeleteTable(string tableName)
    {
      Table t = FindTable(tableName);
      tables.Remove(t);
    }

  }
}
```
</details>


The first method 
`Save(string filename = "base.dat")`
is used to save the state of all tables to .dat file. Basically it serializes all tables data. We can state that _Database class has a static context that holds all information about what a user does to the database_. Let's for now keep it in mind and go further.

The method 
`Load(string filename = "base.dat")`
does the opposite - it deserializes the database state into `tables` field. Also we have other private methods in this file that are gonna be used for "SQL commands" performing.

For the scope of this file, there's nothing to refactor yet globally, as the scope is quite thin.

But let's for now concentrate on what is coming to attention that we could refactor painlessly.

````diff
- Note 3: using statement can be simplified.
````

````diff
- Note 4: Some code blocks omit the curly brackets(take a look at "foreach" and "if" statements in this file).
````

### DisplayTable.cs

<details>
  <summary>Expand to see the code </summary>

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

namespace RealEstateApp {
  public partial class Database {
    Table displayedTable;
    List<(int width, bool multiline)> displayedTableColumnWidth;
    
    const int minDisplayedColumnWidth = 5;
    const int maxDisplayedColumnWidth = 25;
    int maxDisplayedTableWidth = 200;

    void MakeDisplayedTable(SQLCommand sql)
    {
      Table fromTable = FindTable(sql.TableName);
      List<string> types = new List<string>();
      if (!sql.ColumnNames.Any())
        sql.ColumnNames = fromTable.GetColumnNames();

      foreach (string columnname in sql.ColumnNames)
      {
        if (columnname == sql.SingleColumnName)
          types.Add("Text");
        else
          types.Add(fromTable.FindColumn(columnname).Type.ToString());
      }

      displayedTable = new Table("", sql.ColumnNames, types);
      for (int i = 0; i < fromTable.RowsCount; i++)
      {

        List<string> values = new List<string>();
        foreach (string columnname in sql.ColumnNames)
          values.Add(fromTable.GetRecord(columnname, i).ToString());
        displayedTable.AddRow(sql.ColumnNames, values);
      }

      if (!string.IsNullOrEmpty(sql.TableNameJoin))
      {
        Table joinTable = FindTable(sql.TableNameJoin);
        for (int i = 0; i < joinTable.RowsCount; i++)
        {
          var row = joinTable.GetRow(i);
          displayedTable.SetValueWithCondition(sql.SingleColumnName, row.Records[1].ToString(), sql.SingleColumnName, "=", row.Records[0].ToString());
        }
      }

      //remove columns with wrong WHERE conditions
      if (sql.ColumnConditionWhere != null)
      {
        List<Row> deletedRows = new List<Row>();
        for (int i = 0; i < displayedTable.RowsCount; i++)
        {
          Row row = displayedTable.GetRow(i);
          int actual = 0;
          for (int c = 0; c < sql.ColumnNamesWhere.Count; c++)
          {
            if (displayedTable.CheckRowCondition(row, sql.ColumnNamesWhere[c], sql.ColumnConditionWhere[c], sql.ColumnValuesWhere[c]))
              actual++;
          }
          if (actual < sql.ColumnNamesWhere.Count)
            deletedRows.Add(row);
        }
        foreach (Row row in deletedRows)
        {
          displayedTable.DeleteRow(row);
        }
      }

      //change rows order
      if (sql.ColumnNamesOrderBy != null)
        for (int i = sql.ColumnNamesOrderBy.Count - 1; i >= 0; i--)
        {
          bool changed = true;
          while (changed)
          {
            changed = false;
            for (int r = 0; r < displayedTable.RowsCount - 1; r++)
            {
              var row1 = displayedTable.GetRow(r);
              var row2 = displayedTable.GetRow(r + 1);

              if ((sql.OrderByTypes[i] == "ASC" && displayedTable.CheckRowCondition(row1, sql.ColumnNamesOrderBy[i], ">", row2))
                || (sql.OrderByTypes[i] == "DESC" && displayedTable.CheckRowCondition(row1, sql.ColumnNamesOrderBy[i], "<", row2))
                )
              {
                displayedTable.SwapRows(row1, row2);
                changed = true;
              }
            }
          }
        }

      //rename columns
      for (int i = 0; i < sql.ColumnValues.Count; i++)
      {
        displayedTable.RenameColumn(sql.ColumnNames[i], sql.ColumnValues[i]);
      }

    }

    void ShowDisplayedTable(int startFromColumn = 0, int starTFromRow = 0)
    {
      CalculateColumnsWidth(); //calculate columns width
      int visibleTableWidth = 1;
      for (int i = startFromColumn; i < displayedTable.ColumnsCount; i++) // calculate visibleTableWidth
      {
        if (displayedTableColumnWidth[i].width + visibleTableWidth <= maxDisplayedTableWidth)
          visibleTableWidth += displayedTableColumnWidth[i].width + 1;
        else
        {
          //visibleTableWidth += i;
          break;
        }
      }

      //print table header
      Console.WriteLine("  " + new string('=', visibleTableWidth));
      var header = displayedTable.GetColumnNames();
      Console.Write("  |");
      for (int i = startFromColumn; i < header.Count; i++)
      {
        Console.Write(header[i] + new string(' ', displayedTableColumnWidth[i].width - header[i].Length) + "|");
      }
      Console.WriteLine();
      Console.WriteLine("  " + new string('=', visibleTableWidth));



      //print table content
      for (int r = starTFromRow; r < displayedTable.RowsCount; r++)
      {
        Row row = displayedTable.GetRow(r);
        Console.Write($"{r+1,3}|");
        for (int c = 0; c < displayedTable.ColumnsCount; c++)
        {
          string text = row.Records[c].ToString();
          Console.Write(text + new string(' ', displayedTableColumnWidth[c].width - text.Length) + "|");
        }
        Console.WriteLine();
      }
      Console.WriteLine("  " + new string('=', visibleTableWidth));
    }

    void CalculateColumnsWidth()
    {
      displayedTableColumnWidth = new List<(int width, bool multiline)>();
      var colNames = displayedTable.GetColumnNames();
      for (int c = 0; c < displayedTable.ColumnsCount; c++)  //initaliase displayedTableColumnWidth
        displayedTableColumnWidth.Add((Math.Max(colNames[c].Length, minDisplayedColumnWidth), false));

      for (int r = 0; r < displayedTable.RowsCount; r++)
      {
        Row row = displayedTable.GetRow(r);
        for (int c = 0; c < displayedTable.ColumnsCount; c++)
        {
          int len = row.Records[c].ToString().Length;
          if (displayedTableColumnWidth[c].width < len)
            displayedTableColumnWidth[c] = (len, false);
        }
      }

      for (int i = 0; i < displayedTableColumnWidth.Count; i++) //mark multiline columns
        if (displayedTableColumnWidth[i].width > maxDisplayedColumnWidth)
          displayedTableColumnWidth[i] = (displayedTableColumnWidth[i].width, true);
    }
  }
}
```
</details>

Huge one, right? What does it do essentially? The answer is simple - it prints out a table into UI. 
E.g.:
![image](https://user-images.githubusercontent.com/47915260/218285258-70479686-07de-4ed6-a2d8-b8c25b8b2225.png)

Why does the `Database` class have so many responsibilities?
It's too early to make conclusions. But let's keep in mind that the `Database` is too "responsible".


````diff
- Note 5: Table UI code.
````

### ExecuteSQL.cs


<details>
  <summary>Expand to see the code </summary>

```csharp
using System;
using System.Linq;

namespace RealEstateApp {
  public partial class Database {
    void ExecuteSQL (SQLCommand command)
    {

      Table t;
      switch (command.Type)
      {
        case SQLcommandTypes.SHOW_TABLES:
          ShowTables();
          break;
        case SQLcommandTypes.CREATE_TABLE:
          CreateTable(command.TableName, command.ColumnNames, command.ColumnTypes);
          break;
        case SQLcommandTypes.INSERT_INTO:
          t = FindTable(command.TableName);
          t.AddRow(command.ColumnNames, command.ColumnValues);
          break;
        case SQLcommandTypes.DELETE_FROM:
          t = FindTable(command.TableName);
          if (string.IsNullOrEmpty(command.SingleColumnName))
            t.ClearAllRows();
          else
            t.DeleteRows(command.SingleColumnName, command.SingleValue);
          break;
        case SQLcommandTypes.DROP_TABLE:
          DeleteTable(command.TableName);
          break;
        case SQLcommandTypes.ALTER_TABLE_RENAME_TO:
          t = FindTable(command.TableName);
          t.RenameTable(command.TableNameNew);
          break;
        case SQLcommandTypes.ALTER_TABLE_RENAME_COLUMN:
          t = FindTable(command.TableName);
          t.RenameColumn(command.SingleColumnName, command.SingleColumnNameNew);
          break;
        case SQLcommandTypes.ALTER_TABLE_DELETE_COLUMN:
          t = FindTable(command.TableName);
          t.DeleteColumn(command.SingleColumnName);
          break;
        case SQLcommandTypes.ALTER_TABLE_ADD_COLUMN:
          t = FindTable(command.TableName);
          t.AddColumn(command.ColumnNames[0], command.ColumnTypes[0]);
          break;
        case SQLcommandTypes.UPDATE:
          t = FindTable(command.TableName);
          for (int i = 0; i < command.ColumnNames.Count; i++)
            t.SetValueWithCondition(command.ColumnNames[i], command.ColumnValues[i], command.SingleColumnName, "=", command.SingleValue);
          break;
        case SQLcommandTypes.SELECT:
          MakeDisplayedTable(command);
          ShowDisplayedTable();
          break;
      }
    }

    public bool ValidateSQLCommand(ref SQLCommand SQLcommand)
    {
      SQLcommand.IsValid = true;
      switch (SQLcommand.Type)
      {
        case SQLcommandTypes.SHOW_TABLES:
          return true;
        case SQLcommandTypes.CREATE_TABLE:
          if (FindTable(SQLcommand.TableName) != null) //errorTableWithSameNameExists
          {
            SQLcommand.ErrorText = string.Format(Resource.errorTableWithSameNameExists, SQLcommand.TableName);
            SQLcommand.IsValid = false;
            return false;
          }
          if (SQLcommand.ColumnNames.Distinct().Count() != SQLcommand.ColumnNames.Count()) //errorColumnNamesAreTheSame
          {
            SQLcommand.ErrorText = Resource.errorColumnNamesAreTheSame;
            SQLcommand.IsValid = false;
            return false;
          }
          if ((SQLcommand.ColumnTypes.Where(x => Array.IndexOf(Enum.GetNames(typeof(DataTypes)), x) == -1)).Any()) //errorNoSuchType
          {
            SQLcommand.ErrorText = Resource.errorNoSuchType;
            SQLcommand.IsValid = false;
            return false;
          }
          break;
        case SQLcommandTypes.INSERT_INTO:
          Table t = FindTable(SQLcommand.TableName);
          if (t == null)
          {
            SQLcommand.ErrorText = string.Format(Resource.errorTableNotExists, SQLcommand.TableName);
            SQLcommand.IsValid = false;
            return false;
          }
          if (SQLcommand.ColumnNames.Any() && SQLcommand.ColumnNames.Count() != SQLcommand.ColumnValues.Count())
          {
            SQLcommand.ErrorText = Resource.errorDifferentCountOfColumnsAndValues;
            SQLcommand.IsValid = false;
            return false;
          }
          break;
        case SQLcommandTypes.DROP_TABLE:
          Table t1 = FindTable(SQLcommand.TableName);
          if (t1 == null)
          {
            SQLcommand.ErrorText = string.Format(Resource.errorTableNotExists, SQLcommand.TableName);
            SQLcommand.IsValid = false;
            return false;
          }
          break;

      }
      return SQLcommand.IsValid;
    }

    public void SendSQL(string SQLcommand)
    {
      string[] subCommands = SQLcommand.Split(";", StringSplitOptions.RemoveEmptyEntries);
      for (int i = 0; i < subCommands.Length; i++)
        subCommands[i] = subCommands[i].Replace(System.Environment.NewLine, "").Trim();
      foreach (string _subCommand in subCommands)
      {
        SQLCommand command = new SQLCommand(_subCommand);
        if (command.Type == SQLcommandTypes.UNKNOWN)
          Console.WriteLine();
        ValidateSQLCommand(ref command);
        if (!command.IsValid)
          Console.WriteLine(command.ErrorText);
        else
          ExecuteSQL(command);
      }
    }
  }
}
```
</details> 

  1. `ExecuteSQL(SQLCommand command)` - the method that actually performs SQL command execution.
  2. `ValidateSQLCommand(ref SQLCommand SQLcommand)` - the method that validates SQL commands depending on what command was requested.
  3. `SendSQL(string SQLcommand)` - central entry point for performing SQL commands, splits commands and validates each before performing them. If flow is successful, the method calls `ExecuteSQL(SQLCommand command)` that performs a command.

At this point we have reviewed entire `Database` class functionality.
Let's see what this class is responsible for:
 - **Database read/write** - the class cares about loading and saving tables state.
 - **Entire business logic** - the class contains all business logic for the application.
 - **Validation** - the class is responsible for the business logic validation overall.
 - **UI** - the class cares about the enhanced UI representation.

There's no concrete answer of what this class does or responsible for - _the class `Database` does everything and is responsible for everything_.

This class has bunch of problems:
 - It's hard to tell the purpose of this class. Therefore it's difficult to investigate and maintain the code.
 - The `Database` class has a monolith structure. It means that the code of this class is extremely difficult to reuse.
 - The `Database` class is partial, which does not segregate the responsibilities, but on the contrary confuses even more. It's hard to get to know what this class actually contains and what is allowed to use and what is not. This class has a low cohesion.
 - The KISS principle is destroyed in this app. Really hard to read the code.
 - The `Database` class eliminates the Open-Closed principle: think of the Stored Procedure functionality that needs to be added to this application. It would be impossible to extend this class not leaving/creating existing/new problems. The only option is modification which contradicts the principle. The consequence of modification will lead to all problems above this one.
 - For each command sent by a user all necessary code that is involved to execute the command will go through `if/else` or `switch` just to identify what a user did. It's bad that this identification loops several times, not only at the first time the command was sent.
 - The next problem is not only about the `Database` class, but about the entire project - no comments. It goes against the code quality.

Let's memorize these problems and go on.

### Table.cs

<details>
  <summary>Expand to see the code </summary>

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

namespace RealEstateApp {
  [Serializable]
  public class Table {
        public string TableName { get; private set; }
    private List<Column> columns;
    private List<Row> rows;
    public int MaxColumnIndex { get; private set; }
    public int MaxRowIndex { get; private set; }

    public Table (string Name, List<string> columnNames, List<string> columnTypes)
    {
      TableName = Name;
      this.columns = new List<Column>();
      rows = new List<Row>();
      MaxColumnIndex = -1;
      MaxRowIndex = -1;

      for (int i = 0; i < columnNames.Count; i++)
        AddColumn(columnNames[i], columnTypes[i]);
    }

    public int ColumnsCount => columns.Count;
    public int RowsCount => rows.Count;

    public void RenameTable(string newTableName)
    {
      TableName = newTableName;
    }

    private Column FindColumn(int index)
    {
      foreach (Column c in columns)
        if (c.Index == index)
          return c;
      return null;
    }
    public Column FindColumn(string columnName)
    {
      foreach (Column c in columns)
        if (c.Name == columnName)
          return c;
      return null;
    }
    public void AddColumn (string columnName, string type)
    {
      Column c = new Column(columnName, type, ++MaxColumnIndex);
      columns.Add(c);

      for (int i = 0; i < rows.Count; i++)
      {
        switch (c.Type)
        {
          case DataTypes.Int:
            rows[i].Records.Add(new Record<int>(MaxColumnIndex, 0));
            break;
          case DataTypes.Text:
            rows[i].Records.Add(new Record<string>(MaxColumnIndex, ""));
            break;
          case DataTypes.Bool:
            rows[i].Records.Add(new Record<bool>(MaxColumnIndex, false));
            break;
          case DataTypes.Double:
            rows[i].Records.Add(new Record<double>(MaxColumnIndex, 0));
            break;
          case DataTypes.Decimal:
            rows[i].Records.Add(new Record<decimal>(MaxColumnIndex, 0));
            break;
        }
      }
    }
    public void RenameColumn(string oldColumnName, string newColumnName)
    {
      Column c = FindColumn(oldColumnName);
      c.Name = newColumnName;
    }

    public void DeleteColumn(string columnName)
    {
      Column c = FindColumn(columnName);
      columns.Remove(c);
    }

    public void AddRow(List<string> columnsNames, List<string> values)
    {
      Row newRow = new Row(++MaxRowIndex);
      for (int i = 0; i < values.Count; i++)
      {
        int columnIndex;
        if (columnsNames.Count > 0)
          columnIndex = FindColumn(columnsNames[i]).Index;
        else
          columnIndex = i;
        Column c = FindColumn(columnIndex);
        switch (c.Type)
        {
          case DataTypes.Int:
            newRow.Records.Add(new Record<int>(columnIndex, values[i]));
            break;
          case DataTypes.Text:
            newRow.Records.Add(new Record<string>(columnIndex, values[i]));
            break;
          case DataTypes.Bool:
            newRow.Records.Add(new Record<bool>(columnIndex, values[i]));
            break;
          case DataTypes.Double:
            newRow.Records.Add(new Record<double>(columnIndex, values[i]));
            break;
          case DataTypes.Decimal:
            newRow.Records.Add(new Record<decimal>(columnIndex, values[i]));
            break;
        }
      }
      rows.Add(newRow);
    }

    public void DeleteRow(Row row)
    {
      rows.Remove(row);
    }

    public bool CheckRowCondition(Row row, string conditionColumnName, string columnCondition, string conditionValue)
    {
      Column _conditionColumn = FindColumn(conditionColumnName);
      bool conditionIsActual = false;

      UniversalRecord comparableRecord = null;
      switch (_conditionColumn.Type)
      {
        case DataTypes.Int:
          comparableRecord = new Record<int>(0, conditionValue);
          break;
        case DataTypes.Text:
          comparableRecord = new Record<string>(0, conditionValue);
          break;
        case DataTypes.Bool:
          comparableRecord = new Record<bool>(0, conditionValue);
          break;
        case DataTypes.Double:
          comparableRecord = new Record<double>(0, conditionValue);
          break;
        case DataTypes.Decimal:
          comparableRecord = new Record<decimal>(0, conditionValue);
          break;
      }

      //check condition actuality
      switch (columnCondition)
      {
        case "=":
          if (row.Records[_conditionColumn.Index].Equals(comparableRecord))
            conditionIsActual = true;
          break;
        case ">=":
          if (row.Records[_conditionColumn.Index].CompareTo(comparableRecord) >= 0)
            conditionIsActual = true;
          break;
        case "<=":
          if (row.Records[_conditionColumn.Index].CompareTo(comparableRecord) <= 0)
            conditionIsActual = true;
          break;
        case "<":
          if (row.Records[_conditionColumn.Index].CompareTo(comparableRecord) < 0)
            conditionIsActual = true;
          break;
        case ">":
          if (row.Records[_conditionColumn.Index].CompareTo(comparableRecord) > 0)
            conditionIsActual = true;
          break;
      }

      return conditionIsActual;
    }

    public bool CheckRowCondition(Row row1, string conditionColumnName, string columnCondition, Row row2)
    {
      Column _conditionColumn = FindColumn(conditionColumnName);
      bool conditionIsActual = false;

      UniversalRecord comparableRecord = row2.Records[_conditionColumn.Index];
 
      //check condition actuality
      switch (columnCondition)
      {
        case "=":
          if (row1.Records[_conditionColumn.Index].Equals(comparableRecord))
            conditionIsActual = true;
          break;
        case ">=":
          if (row1.Records[_conditionColumn.Index].CompareTo(comparableRecord) >= 0)
            conditionIsActual = true;
          break;
        case "<=":
          if (row1.Records[_conditionColumn.Index].CompareTo(comparableRecord) <= 0)
            conditionIsActual = true;
          break;
        case "<":
          if (row1.Records[_conditionColumn.Index].CompareTo(comparableRecord) < 0)
            conditionIsActual = true;
          break;
        case ">":
          if (row1.Records[_conditionColumn.Index].CompareTo(comparableRecord) > 0)
            conditionIsActual = true;
          break;
      }

      return conditionIsActual;
    }

    public void DeleteRows(string SingleColumnName, string SingleValue)
    {
      int columnIndex = FindColumn(SingleColumnName).Index;
      for (int i = 0; i < MaxRowIndex; i++)
      {
        Row row = GetRow(i);
        if (row!= null && row.Records[columnIndex].ToString() == SingleValue)
          DeleteRow(row);
      }
    }

    private void SetValue(ref Row r, string columnName, string value)
    {
      Column c = FindColumn(columnName);
      r.Records[c.Index].SetValue(value);
    }

    public void SetValueWithCondition(string columnName, string columnValue, string conditionColumnName, string columnCondition, string conditionValue)
    {
      Column _conditionColumn = FindColumn(conditionColumnName);
      Column _column = FindColumn(columnName);
      for (int i = 0; i < rows.Count; i++)
      {
        Row row = rows[i];
        bool conditionIsActual = false;

        UniversalRecord comparableRecord = null;
        switch (_conditionColumn.Type)
        {
          case DataTypes.Int:
            comparableRecord = new Record<int>(0, conditionValue);
            break;
          case DataTypes.Text:
            comparableRecord = new Record<string>(0, conditionValue);
            break;
          case DataTypes.Bool:
            comparableRecord = new Record<bool>(0, conditionValue);
            break;
          case DataTypes.Double:
            comparableRecord = new Record<double>(0, conditionValue);
            break;
          case DataTypes.Decimal:
            comparableRecord = new Record<decimal>(0, conditionValue);
            break;
        }

        //check condition actuality
        switch (columnCondition)
        {
          case "=":
            if (row.Records[_conditionColumn.Index].Equals(comparableRecord))
            conditionIsActual = true;
            break;
          case ">=":
            if (row.Records[_conditionColumn.Index].CompareTo(comparableRecord) >= 0)
              conditionIsActual = true;
            break;
          case "<=":
            if (row.Records[_conditionColumn.Index].CompareTo(comparableRecord) <= 0)
              conditionIsActual = true;
            break;
          case "<":
            if (row.Records[_conditionColumn.Index].CompareTo(comparableRecord) < 0)
              conditionIsActual = true;
            break;
          case ">":
            if (row.Records[_conditionColumn.Index].CompareTo(comparableRecord) > 0)
              conditionIsActual = true;
            break;
        }  

        if (conditionIsActual)
          SetValue(ref row, columnName, columnValue);
      }
    }
    public UniversalRecord GetRecord(string columnName, int rowIndex)
    {
      Column _column = FindColumn(columnName);
      return rows[rowIndex].Records[_column.Index];
    }
    public List<string> GetColumnNames()
    {
      return columns.Select(c => c.Name).ToList();
    }

    public Row GetRow(int index)
    {
      if (rows.Count > index)
        return rows[index];
      else
        return null;
    }

    public void SwapRows(Row row1, Row row2)
    {
      int newIndex = rows.IndexOf(row2);
      rows.Remove(row1);
      rows.Insert(newIndex, row1);
    }

    public void ClearAllRows()
    {
      rows.Clear();
    }

  }
}
```

</details>

````diff
- Note 6: Formatting. Formatting must always be correct.
````

````diff
- Note 7: Private fields naming must always follow the convention. E.g. "private List<Column> columns" must be "_columns"
````

````diff
- Note 8: From/to enum mapping, default type values, compare operators are better to move to helper classes.
````

Also take a look at what this class is actually about: it contains database table related data, some auto calculated props, and also business logic methods. Again we should move all business logic to related places (later on more details). We'll create the Models directory to fully understand what entities we work with. For auto calculated props and mapping methods it's no problem that they remain in models.

### Column.cs

The `Column` class represents the column of a table.

```csharp
using System;
using System.ComponentModel.DataAnnotations;

namespace RealEstateApp {
  [Serializable]
  public class Column {
    public string Name { get; set; }
    public DataTypes Type { get; set; }
    public int Index { get; }

    public Column (string name, string type, int index)
    {
      Name = name;
      Type = (DataTypes)Enum.Parse(typeof(DataTypes), type);
      Index = index;
    }

  }
}
```

````diff
- Note 8: Get rid of constructor. Will be better for testing other places where all props are not necessary.
````

````diff
- Note 9: All classes and public members should be explained (by using comments or XML comments).
````

### Row.cs

The table row that contains actual data

```csharp
using System.Collections.Generic;
using System;

namespace RealEstateApp {
[Serializable]
  public class Row
  {
    public int Index { get; }
    public List<UniversalRecord> Records { get; set; }
    public Row(int index)
    {
      Index = index;
      Records = new List<UniversalRecord>();
    }
  }

}
```
Note that this class contains Records that are essentially the values of this row.

### Record.cs

<details>
  <summary>Expand to see the code </summary>

```csharp
using System.Diagnostics.CodeAnalysis;
using System;

namespace RealEstateApp {
  public enum DataTypes
  {
    Int,
    Text,
    Bool,
    Double,
    Decimal
  }

  [Serializable]
  public abstract class UniversalRecord : IComparable, IComparable<UniversalRecord>
  {
    public int ColumnIndex { get; protected set; }
    public DataTypes Type { get; protected set; }
    public override string ToString() => throw new InvalidOperationException();
    public abstract void SetValue(int Value);
    public abstract void SetValue(string Value);
    public abstract void SetValue(bool Value);
    public abstract void SetValue(double Value);
    public abstract void SetValue(decimal Value);
    public abstract void GetValue(out string Value);
    public abstract void GetValue(out int Value);
    public abstract void GetValue(out bool Value);
    public abstract void GetValue(out double Value);
    public abstract void GetValue(out decimal Value);
    public abstract int CompareTo(object obj);
    public abstract int CompareTo([AllowNull] UniversalRecord other);
    public override bool Equals(object obj) => base.Equals(obj);
    public override int GetHashCode() => base.GetHashCode();
  }

[Serializable]
  public class Record<T> : UniversalRecord where T :IComparable, IEquatable<T>
  {
    private T value;

    public override void SetValue(int Value)
    {
      if (!(value is int))
        throw new InvalidOperationException();
      else
        value = (T)Convert.ChangeType(Value,typeof(T));
    }

    public override void SetValue(string Value)
    {
      var t = GetType().GetGenericArguments()[0];
      if (t == typeof(string))
        value = (T)Convert.ChangeType(Value, typeof(T));
      else if (t == typeof(int) && int.TryParse(Value, out int intValue))
        value = (T)Convert.ChangeType(intValue, typeof(T));
      else if (t == typeof(bool) && bool.TryParse(Value, out bool boolValue))
        value = (T)Convert.ChangeType(boolValue, typeof(T));
      else if (t == typeof(double) && double.TryParse(Value, out double doubleValue))
        value = (T)Convert.ChangeType(doubleValue, typeof(T));
      else if (t == typeof(decimal) && decimal.TryParse(Value, out decimal decimalValue))
        value = (T)Convert.ChangeType(decimalValue, typeof(T));
    }

    public override void SetValue(bool Value)
    {
      if (!(value is bool))
        throw new InvalidOperationException();
      else
        value = (T)Convert.ChangeType(Value, typeof(T));
    }

    public override void SetValue(double Value)
    {
      if (!(value is double))
        throw new InvalidOperationException();
      else
        value = (T)Convert.ChangeType(Value, typeof(T));
    }

    public override void SetValue(decimal Value)
    {
      if (!(value is decimal))
        throw new InvalidOperationException();
      else
        value = (T)Convert.ChangeType(Value, typeof(T));
    }


    public override void GetValue(out string Value)
    {
      Value = value.ToString();
    }

    public override void GetValue(out int Value)
    {
      int? v = value as int?;
      if (v == null)
        throw new InvalidOperationException();
      else
      Value = (int)v;
    }
    public override void GetValue(out bool Value)
    {
      bool? v = value as bool?;
      if (v == null)
        throw new InvalidOperationException();
      else
        Value = (bool)v;
    }
    public override void GetValue(out double Value)
    {
      double? v = value as double?;
      if (v == null)
        throw new InvalidOperationException();
      else
        Value = (double)v;
    }
    public override void GetValue(out decimal Value)
    {
      decimal? v = value as decimal?;
      if (v == null)
        throw new InvalidOperationException();
      else
        Value = (decimal)v;
    }

    public override int CompareTo(object obj)
    {
      return obj is Record<T> r ? value.CompareTo(r.value) : 0;
    }
    public override int CompareTo([AllowNull] UniversalRecord other)
    {
      return other is Record<T> r ? value.CompareTo(r.value) : 0;
    }

    public override bool Equals(Object obj)
    {
      //Check for null and compare run-time types.
      if ((obj == null) || !this.GetType().Equals(obj.GetType()))
      {
        return false;
      }
      else
      {
        Record<T> r = (Record<T>)obj;
        return value.CompareTo(r.value) == 0;
      }
    }

    public override int GetHashCode()
    {
      return value.GetHashCode();
    }


    public override string ToString() => value.ToString();

    public Record(int column, T Value)
    {
      ColumnIndex = column;
      value = Value;
    }

    public Record(int column, string Value)
    {
      ColumnIndex = column;
      SetValue(Value);
    }
  }
}

```
</details>

````diff
- Note 10: It's a bad practice to contain multiple classes or enum/s in one file. They must be in separate files.
````

This application does not have concrete entities. This application has lots of code, that just involves some data. Which makes this application bad to read and bad to maintain or extend. If you're new to this application you won't be able to answer what information you operate without the whole digging into the entire functionality. But as you managed to identify the entities, abstracting from the functional code, you'd picture that these models have the following relationship:

![image](https://user-images.githubusercontent.com/47915260/218513693-19639409-989d-4bca-b4da-819a7b49036c.png)

The Table contains both Columns and related data - Records, that is stored in Rows. Each Record that is essentially the value unit of your Row refers the Column that it belongs to.

 ### SQLCommand.cs

<details>
  <summary>Expand to see the code </summary>

```csharp
using System.Collections.Generic;
using System.Linq;
using System.Text.RegularExpressions;

namespace RealEstateApp {
  public enum SQLcommandTypes
  {
    UNKNOWN,
    SHOW_TABLES,
    CREATE_TABLE,
    INSERT_INTO,
    DELETE_FROM,
    DROP_TABLE,
    ALTER_TABLE_RENAME_TO,
    ALTER_TABLE_RENAME_COLUMN,
    ALTER_TABLE_DELETE_COLUMN,
    ALTER_TABLE_ADD_COLUMN,
    UPDATE,
    SELECT
  }

  public class SQLCommand {

    public bool IsValid = false;
    public string ErrorText;

    public SQLcommandTypes Type;
    public string TableName;
    public string TableNameNew;
    public string TableNameJoin;

    public List<string> ColumnNames;
    public List<string> ColumnTypes;
    public List<string> ColumnValues;

    public List<string> ColumnNamesWhere;
    public List<string> ColumnConditionWhere;
    public List<string> ColumnValuesWhere;

    public List<string> ColumnNamesOrderBy;
    public List<string> OrderByTypes;

    public string SingleColumnName;
    public string SingleColumnNameNew;
    public string SingleColumnNameJoin;

    public string SingleValue;

    public SQLCommand(string command)
    {
      if (command == null)
        command = "";

      if (command == "SHOW TABLES")
      {
        Type = SQLcommandTypes.SHOW_TABLES;
      }
      else if (new Regex(@"^CREATE TABLE [a-zA-Z0-9_-]+ \(([a-zA-Z0-9_-]+ [a-zA-Z]+,? ?)*\)$").IsMatch(command))
      {
        Type = SQLcommandTypes.CREATE_TABLE;
        Regex regex = new Regex(@"^CREATE TABLE ([a-zA-Z0-9_-]+) ?\((?:([a-zA-Z0-9_-]+) ([a-zA-Z]+),? ?)*\)$");
        Match match = regex.Match(command);
        TableName = match.Groups[1].Value;
        ColumnNames = new List<string>();
        ColumnNames.AddRange(match.Groups[2].Captures.Select(x => x.Value));
        ColumnTypes = new List<string>();
        ColumnTypes.AddRange(match.Groups[3].Captures.Select(x => x.Value));
      }
      else if (new Regex(@"^INSERT INTO [a-zA-Z0-9_-]+ ?(\(([a-zA-Z0-9_-]+,? ?)*\))? VALUES ?\(('[^']+',? ?)*\)$").IsMatch(command))
      {
        Type = SQLcommandTypes.INSERT_INTO;
        Regex regex = new Regex(@"^INSERT INTO ([a-zA-Z0-9_-]+) ?(?:\((?:([a-zA-Z0-9_-]+),? ?)*\))? VALUES ?\((?:'([^']+)',? ?)*\)$");
        Match match = regex.Match(command);
        TableName = match.Groups[1].Value;
        ColumnNames = new List<string>();
        ColumnNames.AddRange(match.Groups[2].Captures.Select(x => x.Value));
        ColumnValues = new List<string>();
        ColumnValues.AddRange(match.Groups[3].Captures.Select(x => x.Value));
      }
      else if (new Regex(@"^DELETE FROM ([a-zA-Z0-9_-]+)( WHERE ([a-zA-Z0-9_-]+) = '([^']+)')?$").IsMatch(command))
      {
        Type = SQLcommandTypes.DELETE_FROM;
        Regex regex = new Regex(@"^DELETE FROM ([a-zA-Z0-9_-]+)(?: WHERE ([a-zA-Z0-9_-]+) = '([^']+)')?$");
        Match match = regex.Match(command);
        TableName = match.Groups[1].Value;
        SingleColumnName = match.Groups[2].Value;
        SingleValue = match.Groups[3].Value;
      }
      else if (new Regex(@"^DROP TABLE [a-zA-Z0-9_-]+$").IsMatch(command))
      {
        Type = SQLcommandTypes.DROP_TABLE;
        TableName = command.Substring(10).Trim();
      }
      else if (new Regex(@"^ALTER TABLE [a-zA-Z0-9_-]+ RENAME TO [a-zA-Z0-9_-]+$").IsMatch(command))
      {
        Type = SQLcommandTypes.ALTER_TABLE_RENAME_TO;
        Regex regex = new Regex(@"^ALTER TABLE ([a-zA-Z0-9_-]+) RENAME TO ([a-zA-Z0-9_-]+)$");
        Match match = regex.Match(command);
        TableName = match.Groups[1].Value;
        TableNameNew = match.Groups[2].Value;
      }
      else if (new Regex(@"^ALTER TABLE [a-zA-Z0-9_-]+ RENAME COLUMN [a-zA-Z0-9_-]+ TO [a-zA-Z0-9_-]+$").IsMatch(command))
      {
        Type = SQLcommandTypes.ALTER_TABLE_RENAME_COLUMN;
        Regex regex = new Regex(@"^ALTER TABLE ([a-zA-Z0-9_-]+) RENAME COLUMN ([a-zA-Z0-9_-]+) TO ([a-zA-Z0-9_-]+)$");
        Match match = regex.Match(command);
        TableName = match.Groups[1].Value;
        SingleColumnName = match.Groups[2].Value;
        SingleColumnNameNew = match.Groups[3].Value;
      }
      else if (new Regex(@"^ALTER TABLE [a-zA-Z0-9_-]+ DELETE COLUMN [a-zA-Z0-9_-]+$").IsMatch(command))
      {
        Type = SQLcommandTypes.ALTER_TABLE_DELETE_COLUMN;
        Regex regex = new Regex(@"^ALTER TABLE ([a-zA-Z0-9_-]+) DELETE COLUMN ([a-zA-Z0-9_-]+)$");
        Match match = regex.Match(command);
        TableName = match.Groups[1].Value;
        SingleColumnName = match.Groups[2].Value;
      }
      else if (new Regex(@"^ALTER TABLE [a-zA-Z0-9_-]+ ADD COLUMN [a-zA-Z0-9_-]+ [a-zA-Z]+$").IsMatch(command))
      {
        Type = SQLcommandTypes.ALTER_TABLE_ADD_COLUMN;
        Regex regex = new Regex(@"^ALTER TABLE ([a-zA-Z0-9_-]+) ADD COLUMN ([a-zA-Z0-9_-]+) ([a-zA-Z]+)$");
        Match match = regex.Match(command);
        TableName = match.Groups[1].Value;
        ColumnNames = new List<string>();
        ColumnNames.Add(match.Groups[2].Value);
        ColumnTypes = new List<string>();
        ColumnTypes.Add(match.Groups[3].Value);
      }
      else if (new Regex(@"^UPDATE [a-zA-Z0-9_-]+ SET ([a-zA-Z0-9_-]+ ?= ?'[^']+',? ?)+ WHERE [a-zA-Z0-9_-]+ ?= ?'[^']+'$").IsMatch(command))
      {
        Type = SQLcommandTypes.UPDATE;
        Regex regex = new Regex(@"^UPDATE ([a-zA-Z0-9_-]+) SET (?:([a-zA-Z0-9_-]+) ?= ?'([^']+)',? ?)+ WHERE ([a-zA-Z0-9_-]+) = '([^']+)'$");
        Match match = regex.Match(command);
        TableName = match.Groups[1].Value;
        ColumnNames = new List<string>();
        ColumnNames.AddRange(match.Groups[2].Captures.Select(x => x.Value));
        ColumnValues = new List<string>();
        ColumnValues.AddRange(match.Groups[3].Captures.Select(x => x.Value));
        SingleColumnName = match.Groups[4].Value;
        SingleValue = match.Groups[5].Value;
      }
      else if (command.StartsWith("SELECT "))
      {
        #region split select command parts
        int joinPosition = command.IndexOf(" JOIN ");
        int wherePosition = command.IndexOf(" WHERE ");
        int orderbyPosition = command.IndexOf(" ORDER BY ");
        string commandPartSelect = command;
        if (joinPosition > 0 || wherePosition > 0 || orderbyPosition > 0)
        {
          commandPartSelect = command.Remove(new List<int>() { joinPosition, wherePosition, orderbyPosition }.Where(x => x > 0).Min()).Trim();
          command = command.Substring(commandPartSelect.Length).Trim();
        }
        else
          command = "";

        wherePosition = command.IndexOf("WHERE ");
        orderbyPosition = command.IndexOf("ORDER BY ");
        string commandPartJoin = "";
        if (joinPosition >= 0)
        {
          commandPartJoin = command;
          if (wherePosition > 0 || orderbyPosition > 0)
          {
            commandPartJoin = command.Remove(new List<int>() { wherePosition, orderbyPosition }.Where(x => x > 0).Min()).Trim();
            command = command.Substring(commandPartJoin.Length).Trim();
          }
          else
            command = "";
        }
        string commandPartWhere = "";
        orderbyPosition = command.IndexOf("ORDER BY ");
        if (wherePosition >= 0)
        {
          commandPartWhere = command;
          if (orderbyPosition > 0)
          {
            commandPartWhere = command.Remove(orderbyPosition).Trim();
            command = command.Substring(commandPartWhere.Length).Trim();
          }
          else
            command = "";
        }
        string commandPartOrderBy = command;
        #endregion

        Regex regexSelect = new Regex(@"^SELECT \((?:(?:(?:([a-zA-Z0-9_-]+)(?: ?= ?'([^']+)')?,? ?)+)|[\*])\) FROM ([a-zA-Z0-9_-]+)$");
        Regex regexJoin = new Regex(@"^JOIN ([a-zA-Z0-9_-]+) ON ([a-zA-Z0-9_-]+) = ([a-zA-Z0-9_-]+)$");
        Regex regexWhere = new Regex(@"^WHERE (?:([a-zA-Z0-9_-]+) ?([=<>]{1,2}) ?'([^']+)',? ?)+$");
        Regex regexOrderBy = new Regex(@"^ORDER BY (?:([a-zA-Z0-9_-]+) (ASC|DESC),? ?)+$");

        #region match parts
        if (regexSelect.IsMatch(commandPartSelect))
        {
          Type = SQLcommandTypes.SELECT;
          Match match = regexSelect.Match(commandPartSelect);
          ColumnNames = new List<string>();
          ColumnNames.AddRange(match.Groups[1].Captures.Select(x => x.Value));
          ColumnValues = new List<string>();
          ColumnValues.AddRange(match.Groups[2].Captures.Select(x => x.Value));
          TableName = match.Groups[3].Value;
        }

        if (regexJoin.IsMatch(commandPartJoin))
        {
          Match match = regexJoin.Match(commandPartJoin);
          TableNameJoin = match.Groups[1].Value;
          SingleColumnName = match.Groups[2].Value;
          SingleColumnNameJoin = match.Groups[3].Value;
        }

        if (regexWhere.IsMatch(commandPartWhere))
        {
          Match match = regexWhere.Match(commandPartWhere);
          ColumnNamesWhere = new List<string>();
          ColumnNamesWhere.AddRange(match.Groups[1].Captures.Select(x => x.Value));
          ColumnConditionWhere = new List<string>();
          ColumnConditionWhere.AddRange(match.Groups[2].Captures.Select(x => x.Value));
          ColumnValuesWhere = new List<string>();
          ColumnValuesWhere.AddRange(match.Groups[3].Captures.Select(x => x.Value));
        }
        if (regexOrderBy.IsMatch(commandPartOrderBy))
        {
          Match match = regexOrderBy.Match(commandPartOrderBy);
          ColumnNamesOrderBy = new List<string>();
          ColumnNamesOrderBy.AddRange(match.Groups[1].Captures.Select(x => x.Value));
          OrderByTypes = new List<string>();
          OrderByTypes.AddRange(match.Groups[2].Captures.Select(x => x.Value));
        }
        #endregion
      }
    }
  }
}
```
</details>

Basically when a user sends a command to be executed, they send it as string. To get more structured info, the class SQLCommand is used to transform the raw string into a "model". Again this file has the problems mentioned 

````diff
- Note 11: Make this class as a part of business logic, so it can be clearly considered a business logic.
````

## Part 2. Refactoring Involvement & Overview