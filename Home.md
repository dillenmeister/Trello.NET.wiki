Getting started with Trello.NET is simple!

### ~~1) Install Trello.NET from NuGet~~

    Download this Project instead and add it to your solution. 
    Add a reference to the .dll in your Project References.

### 2) Get your application key
Visit [https://trello.com/app-key](https://trello.com/app-key) to get your application key.

### 3) Create an instance of `Trello`
Pass the application key to the constructor when creating the Trello object.
```csharp
    ITrello trello = new Trello("[your application key]");
```
### 4) Read private data (optional)
To read private data, the user must authorize your application. Have the user browse to this url to authenticate your application:
```csharp
    var url = trello.GetAuthorizationUrl("Name of your app (No Spaces)", Scope.ReadWrite);
```
The user will receive a token, call Authorize with it:
```csharp
    trello.Authorize("[the token the user got]");
```
### 5) Start doing stuff!
```csharp
    var myBoard = trello.Boards.Add("My Board");

    var todoList = trello.Lists.Add("To Do", myBoard);
    trello.Lists.Add("Doing", myBoard);
    trello.Lists.Add("Done", myBoard);

    trello.Cards.Add("My card", todoList);

    foreach(var list in trello.Lists.ForBoard(myBoard))
        Console.WriteLine(list.Name);
```
[Look at some more examples](https://github.com/dillenmeister/Trello.NET/wiki/Examples)