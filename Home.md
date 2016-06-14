# Welcome to the challonge2kts wiki!

I'm keeping this as a place to try and document everything I learn about KTS and the .Tournament 'file format'. My main source of information is this [manual](http://deviramericas.com/wp-content/uploads/2013/09/KTS-User-Guide-Version-2.0.5.2-2011-EN.pdf) and personal investigation.

## The Tournament files

The .Tournament files are simply XML, and can be opened in any text editor. The root node is 'Tournament', with further object being encapsulated within. I will describe them all in as much detail as I can find now:

### Tournament

```xml
<Tournament>
	<Name>Sample</Name>
	<ID>X99-000001</ID>
	<TournamentStyleCode>01</TournamentStyleCode>
	<StructureCode>01</StructureCode>
	<EventTypeCode>01</EventTypeCode>
	<PlayerStructure>01</PlayerStructure>
	<ReferenceDateTime>2003-01-02</ReferenceDateTime>
	<Date>2016-01-01</Date>
	<Time>00:00</Time>
	<CurrentRound>4</CurrentRound>
	<TableOffset>0</TableOffset>
	<PlayoffRound>0</PlayoffRound>
	<SoftwareVersion>3.0.0.0</SoftwareVersion>
	<Finalized>False</Finalized>
	<Staff>
		...
	</Staff>
	<PenaltyList />
	<Location>
		...
	</Location>
	<TournamentPlayers>
		...
	</TournamentPlayers>
	<Matches>
		...
	</Matches>
</Tournament>
```

### TournamentPlayers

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

### Matches

```xml
<Matches>
    <TournMatch>
        <Player>9999000000</Player>
        <Player>9999000002</Player>
        <Round>1</Round>
        <Status>Winner</Status>
        <Table>1</Table>
        <Winner>9999000000</Winner>
        <PlayoffMatch>False</PlayoffMatch>
    </TournMatch>
    ...
</Matches>
```