Some things you can do with boards.

### Create a board with a description and add it to an organization

    var newBoard = new NewBoard("Name of the new board");
    newBoard.Desc = "This is the description of the new board";

    var organization = trello.Organizations.WithName("organization123");
    newBoard.IdOrganization = organization.Id;

    trello.Boards.Add(newBoard);

### Find all open boards for the user and print some information
    var me = trello.Members.Me();
	var myOpenBoards = trello.Boards.ForMember(me, BoardFilter.Open);
	foreach (var board in myOpenBoards)
	{
		Console.WriteLine(board.Name);
		Console.WriteLine(board.Desc);
		Console.WriteLine(board.Url);
	}

### Close all boards of an organization
	var organization = trello.Organizations.WithId("myOrg");
	var organizationBoards = trello.Boards.ForOrganization(organization);

	foreach (var board in organizationBoards)
		trello.Boards.Close(board);	