# Tournament

This object represents the entire tournament and makes up the entire document (along with an xml header at the top). It contains various subclasses, which are described in their respective pages.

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

* **Name**: The name of the tournament
* **ID**: The ID of the tournament. When uploading to COSSY, this is provided by Konami and must be changed to match.
* **TournamentStyleCode**: The format used (advanced, traditional, sealed, etc.). Will provide a full list later.
* **StructureCode**: Swiss or single elimination
* **EventTypeCode**: The type of event (local, regional, etc.). Will provide a full list later.
* **PlayerStructure**: unknown
* **ReferenceDateTime**: Unknown, I have never seen anything other than the date 2003-01-02.
* **Date**: The date of the tournament (YYYY-MM-DD)
* **Time**: The starting time of the tournament (HH:MM)
* **CurrentRound**: The current round of the tournament
* **TableOffset**: The offset to start table numbering at, for theoretically running multiple events in the same space.
* **PlayoffRound**: The round playoffs begin. A zero means there is no playoff round.
* **SoftwareVersion**: Version of KTS used.
* **Finalized**: If the results have been finalised or not
* **Staff**: List of staff working at the event, such as judges. See [Staff](https://github.com/kirbyUK/challonge2kts/wiki/Staff/).
* **PenaltyList**: A list of penalties given at the event. No penalties is represented with an empty tag. Currently unknown how penalties are represented.
* **Location**: Location of the event. See [Location](https://github.com/kirbyUK/challonge2kts/wiki/Location/).
* **TournamentPlayers**: List of players within the tournament, including things such as ranks and drops. See [TournamentPlayers](https://github.com/kirbyUK/challonge2kts/wiki/TournamentPlayers/).
* **Matches**: The list of matches played. See [Matches](https://github.com/kirbyUK/challonge2kts/wiki/Matches/).
