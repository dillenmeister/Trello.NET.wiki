Some examples of what you can do:
```csharp
	// Get a member
	var memberTrello = trello.Members.WithId("trello");

	// Get the authenticated member
	var me = trello.Members.Me();

	// Get a board
	var theTrelloDevBoard = trello.Boards.WithId("4d5ea62fd76aa1136000000c");

	// Get an organization
	var trelloApps = trello.Organizations.WithId("trelloapps");

	// Get all members of a board
	var membersOfTrelloDevBoard = trello.Members.ForBoard(theTrelloDevBoard);
	
	// Get all owners of a board
	var ownersOfTrelloDevBoard = trello.Members.ForBoard(theTrelloDevBoard, MemberFilter.Owners);

	// Get all members of an organization
	var membersInTrelloAppsOrg = trello.Members.ForOrganization(trelloApps);

	// Get all boards of a member
	var allMyBoards = trello.Boards.ForMember(me);

	//Get all boards of an organization
	var allBoardsOfTrelloAppsOrg = trello.Boards.ForOrganization(trelloApps);

	// Get all closed boards of an organization
	var closedBoardsOfTrelloAppsOrg = trello.Boards.ForOrganization(trelloApps, BoardFilter.Closed);

	// Get all lists on a board
	var allListsInTheTrelloDevBoard = trello.Lists.ForBoard(theTrelloDevBoard);

	// Get all cards on a board
	var allCardsOnTheTrelloDevBoard = trello.Cards.ForBoard(theTrelloDevBoard);

	// Get all cards assigned to a member
	var allCardsAssignedToMe = trello.Cards.ForMember(me);

	// Get all organizations that a member belongs to
	var allMyOrganizations = trello.Organizations.ForMember(me);

	// Get unread notifications
	var notifications = trello.Notifications.ForMe(readFilter: ReadFilter.Unread);

	// Get a token
	var token = trello.Tokens.WithToken("[a token]");

	// Get all actions since last view
	foreach (Action action in trello.Actions.ForMe(since: Since.LastView))
		Console.WriteLine(action.Date);

	// Create a new board
	var aNewBoard = trello.Boards.Add(new NewBoard("A new board"));

	// Close a board
	trello.Boards.Close(aNewBoard);

	// Create a new list
	var aNewList = trello.Lists.Add(new NewList("A new list", aNewBoard));

	// Archive a list
	trello.Lists.Archive(aNewList);

	// Create a card
	var aNewCard = trello.Cards.Add(new NewCard("A new card", aNewList));

	// Label card
	trello.Cards.AddLabel(aNewCard, Color.Green);

	// Assign member to card
	trello.Cards.AddMember(aNewCard, me);

	// Delete a card
	trello.Cards.Delete(aNewCard);

	// Comment on a card
	trello.Cards.AddComment(aNewCard, "My comment");

	// Update entire card (also works for list, board and checklist)
	aNewCard.Name = "an updated name";
	aNewCard.Desc = "an updated description";
	trello.Cards.Update(aNewCard);

	// Create a checklist
	var aNewChecklist = trello.Checklists.Add("My checklist", aNewBoard);

	// Add the checklist to a card
	trello.Cards.AddChecklist(aNewCard, aNewChecklist);

	// Add check items
	trello.Checklists.AddCheckItem(aNewChecklist, "My check item");

	// Search in Boards, Cards, Members, Organizations and Actions
	var results = trello.Search("some search query");
	Console.WriteLine("Found {0} boards", results.Boards.Count);
	Console.WriteLine("Found {0} cards", results.Cards.Count);
	Console.WriteLine("Found {0} members", results.Members.Count);
	// etc...

	// Or search per model individually
	IEnumerable<Card> cards = trello.Cards.Search("some search query", limit: 10);
	foreach (var card in cards)
		Console.WriteLine(card.Name);

	// Do things asynchronously! Same API as the sync one, except the methods returns Task.
	Task<IEnumerable<Card>> cardsTask = trello.Async.Cards.ForMe();
	cardsTask.Wait();	

	// Fetch actions and notifications without having to deal with paging (use namespace TrelloNet.Extensions)
	IEnumerable<Action> allActionsForABoard = trello.Actions.AutoPaged().ForBoard(aNewBoard);
	IEnumerable<Notification> allMyNotifications = trello.Notifications.AutoPaged().ForMe();
```