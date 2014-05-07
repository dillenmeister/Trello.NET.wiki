Activities are called Actions in the API. Look at ```ITrello.Actions```. For example 
```csharp
var allActionsForABoard = trello.Actions.AutoPaged().ForBoard(aBoard); 
```

This part of Trello.NET is not complete (there are action types missing), but it might be enough for your needs.

If with "write activities" you mean adding comments you do that with: 
```csharp
trello.Cards.AddComment(aCard, "The comment");
```