```csharp
var card = trello.Cards.WithId("a card id");

var cardMoves = trello.Actions
	.ForCard(card)
	.OfType<UpdateCardMoveAction>();

foreach (var cardMove in cardMoves)
{
	Console.WriteLine("Card moved from {0} to {1}.",
		cardMove.Data.ListBefore,
		cardMove.Data.ListAfter);
}
```

I would probably write the second statement like this though:
```csharp
var cardMoves = trello.Actions
	.AutoPaged() // Use this extension method and Trello.NET handles paging
	.ForCard(card, new [] { ActionType.UpdateCard }) // Reduces response size
	.OfType<UpdateCardMoveAction>();
```