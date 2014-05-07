### Change board permission
```csharp
    var board = trello.Boards.WithId("x");
    trello.Boards.ChangePermissionLevel(board, PermissionLevel.Public);