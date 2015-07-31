Much of the data transmitted is via `Socket.io`.

## Socket.io Channels

### position-update-others
_A data update sent from the server to the client whenever the server has new position info_
```json
{
    "user": "username",
    "position": [0, 1, 2]
}
```

_A data update sent from the server to the client whenever the server is aware of an item being removed_
### new-collection
```json
{
    "id": "SomeJunkId"
}
```

### position-update-user
_The client send this every 'tick', when it wants to tell the others about its position_
```json
{
    "position": [1, 2, 3]
}
```

### objectcollected
_this should be sent by the client with any data related to the collection of an object. This will be sent back to all other clients in the game as **otheruserobjectcollected**, with the same collection of data. This must include the property "active", as true or false, which is used to calculate score changes

### scoreupdate user
_this is the user's score, which is simply an integer re-sent every time a user collects an object

##scoreupdate all
_this is the game scores, formatted as "(user's team score) - (other team score)", sent as a string every time an object is collected as a string