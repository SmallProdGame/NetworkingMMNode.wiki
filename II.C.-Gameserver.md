Now that you understand better how the works the match and player part, we can look at the game servers.

Actually game servers work the same as players so game servers can send and receive message (ie. events). Let's list them!

# Events
## From Game server
### match_created
#### Description

Call as response of event *create_match*.

#### Data
```json
{
  "matchId": "number"
}
```

### match_deleted
#### Description

Call as response of the event *delete_match*.

#### Data
```json
{
  "matchId": "number"
}
```

### user_removed
#### Description

Call as response of the event *remove_user*.

#### Data
```json
{
  "matchId": "number",
  "key": "string"
}
```

### player_leaved
#### Description

Call when a player leaved the match.

#### Data
```json
{
  "matchId": "number",
  "key": "string"
}
```

### match_end
#### Description

Call when a match end. You can override this event to add more information in the data like some points to give to each players.

#### Data
```json
{
  "matchId": "number"
}
```

### disconnection
#### Description

Call when the game server disconnect.
This event has no data.

## To Game server
### create_match
#### Description

Sent to create a new match with the users specified by their key.

#### Data
```json
{
  "keys": "string[]",
  "matchId": "number",
  "map": "string",
  "type": "string"
}
```

### remove_user
#### Description

Sent to remove a user from a match if he disconnect for example.

#### Data
```json
{
  "matchId": "number",
  "userKey": "string"
}
```

### delete_match
#### Description

Sent to delete a match if no more players are in it for example.

#### Data
```json
{
  "matchId": "number"
}
```