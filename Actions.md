Activities are called Actions in the API. Look at ```ITrello.Actions```. For example 
```csharp
var allActionsForABoard = trello.Actions.AutoPaged().ForBoard(aBoard); 
```
To add a comment to a card:
```csharp
trello.Cards.AddComment(aCard, "The comment");
```

Get all comments from a card:
```csharp
var comments = trello.Actions
    .AutoPaged(Paging.MaxLimit) // This will make sure that you get all comments
    .ForCard(thisCard, new[] { ActionType.CommentCard }) // This will have trello.com return only comments
    .OfType<CommentCardAction>()
    .Select(a => a.Data.Text);

var strMgs = "Activities:<br/>" + string.Join("<br/>", comments);
```