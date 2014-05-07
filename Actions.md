Activities are called Actions in the API. Look at ```ITrello.Actions```. For example 
```csharp
var allActionsForABoard = trello.Actions.AutoPaged().ForBoard(aBoard); 
```
To add a comment to a card:
```csharp
trello.Cards.AddComment(aCard, "The comment");
```