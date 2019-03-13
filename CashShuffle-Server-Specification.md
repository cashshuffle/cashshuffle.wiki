## General

The server should support TLSv1.2 between the client and server and use the following [protobuf specification](https://github.com/cashshuffle/cashshuffle/blob/master/message/message.pb.go) for messages. It should only receive messages of the `Packets` type.

## Message structure

Message have 3 parts.
1. Magic prefix `0x42bcc32669467873`.
2. 4-bytes specifying the length of the message in bytes in big endian order.
3. The message itself according to protobuf specification.

## Entering a Shuffle

After the SSL connection is established, the client should send the server a message containing only the `verification key` of the player and the desired amount to shuffle in satoshis, the type of shuffle and the protocol version. This message should be unsigned.

```python
packet {
  from_key {
    key: "verification key value"
  }
  registration: {
    amount:  value_in_satoshis,
    type:    shuffle_type,
    version: shuffle_version
  }
} 
```

If all is well with the verification key, the server should send back an simple message with a session value and the player's number in the pool.

```python
packet {
  session: some_UUID
  number:  number_in_pool
} 
```

If something goes wrong with the handshake, the server should send a blame message and close the connection.

```python
packet {
  message {
    blame {
      reason: INVALIDFORMAT
    } 
  }
} 
```

## Forming the pool

The server forms pools of a fixed size `N`. Every player who sends a proper entering message should be added to the current pool and receive a confirmation as above. As long as the pool is not yet full, the server should also broadcast a simple message with the new player's number to all players in the pool,  including the new player.

```python
packet {
  number: new_player_number_in_pool
} 
```

After the pool reaches its limit (`N`), instead of the new player broadcast, the server should broadcast an announcement message to all pool participants.

```python
packet {
  packet {
    phase: ANNOUNCEMENT
    number: number_of_players
  }
}
```

## Player messaging

After the client is registered as a player (it has a session UUID and number in the pool)
it switches to game mode and can send/receive messages. There are two types of messages `broadcast` and 
`unicast`. `broadcast` messages are for everyone in the pool and `unicast` messages are only from one player to another.

Every time the server accepts a message from the client it should check if it has:

- A valid session UUID.
- A valid verification key.
- A valid player number.
- A valid `from_key` field.
- A valid or null `to_key` field where `to_key` must be in the same pool.

If the message has a null value for `to_key` field, it means that it should be broadcast to every pool member
If the message does not have a null value for `to_key` it should be unicast to the specified player.

## Blame messages

In the blame phase, players can exclude unreliable players from the pool.
If server got `N-1` messages from players to exclude a player with verification key `excluded_key` then the player with this verification key should be excluded. The message should be in the following form:

```python
packet {
  packet {
    session: "session"
    from_key {
      key: "from_key"
    }
    phase: BLAME
    message {
      blame {
        reason: LIAR
        accused {
          key: "excluded_key"
        }
      }
    }
  }
}
```

## Losing the connection

If one of the players closes their connection during a round of shuffling, players should begin a new round without the missing player.

The server should wait until it has a message for the dropped user and then broadcast a new round message to remaining participants. 

```python
packet {
  session: "some session UUID"
  number: number_in_the_pool
  message:{
    str: "New round"
  }  
} 
```

## Exiting from the Shuffle

If everything goes well, all the clients will disconnect when shuffling is complete.