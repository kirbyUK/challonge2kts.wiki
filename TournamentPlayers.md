# TournamentPlayers

The list of players in the tournament, their COSSY IDs, and various tournament-specific information, such as wins and drops.

```xml
<TournamentPlayers>
    <TournPlayer>
        <Player>
            <ID>9999000000</ID>
            <FirstName>Sample</FirstName>
            <LastName>Name</LastName>
            <TeamPosition>0</TeamPosition>
        </Player>
        <DropRound>0</DropRound>
        <Rank>1</Rank>
        <PlayoffPoints>0</PlayoffPoints>
        <Wins>9</Wins>
        <Points>0</Points>
        <OpenDueling>0</OpenDueling>
        <DropReason>Active</DropReason>
        <AssignedSeat>-1</AssignedSeat>
        <Notes />
    </TournPlayer>
    ...
</TournamentPlayers>
```

**TournamentPlayers** consists of a list of **TournPlayer** objects, which are described below. The TournPlayer objects are sorted by the ID field.

* **Player**: A Player object, also used in the [Staff](https://github.com/kirbyUK/challonge2kts/wiki/Staff) objects. It contains the following fields:
    - **ID**: The player's COSSY ID
    - **FirstName**: The player's first name
    - **LastName**: The player's last name
    - **TeamPosition**: unknown
* **DropRound**: The round the player dropped in. Zero if the player has not dropped.
* **Rank**: The rank of the player (with 1 being 1st, 2 is 2nd and so on).
* **PlayoffPoints**: unknown
* **Wins**: The number of *points* a player has won. A win is 3 points, a draw is 1, a loss is 0.
* **Points**: unknown. It tends to be quite a 7-digit number.
* **OpenDueling**: unknown
* **DropReason**: Seems to simply be "Active" if the player has not dropped, and "Drop" if they have.
* **AssignedSeat**: Presumably the seat a player has been assigned, if any. -1 if none has been assigned.
* **Notes**: Any notes. An empty tag if there are none.