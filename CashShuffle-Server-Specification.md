# CashShuffle Server Specification

## General

The server should support TLSv1.2 between the client and server and use the following protobuf [specification](https://github.com/cashshuffle/cashshuffle/blob/master/message/message.pb.go) for messages. It should only receive messages of the `Packets` type. 

## Message structure

Message have 3 parts.
1. Magic prefix `0x42bcc32669467873`
2. 4-bytes specifying the length of the message in bytes in big endian order 
3. The message itself according to protobuf specification 

## Entering a Shuffle

After the SSL connection is established, the client should send the server a message containing only the `verification key` of the player and the and desired amount to shuffle in satoshis. This message should be unsigned.

```python
packet {
  from_key {
    key: "verification key value"
  }
  registration: {
   amount: value_in_satoshis
  }
} 
```

If all is well with the verification key, the server should send back an empty message with a session value and the player's number in the pool.

```python
packet {
  session: "some session NUID"
  number: number_in_the_pool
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

The server should be able to form the pools of a players of fixed size `N`. Every player who sends a proper entering message should be added to the current pool. After the pool reaches its limit (`N`) it should broadcast the announcement message to all pool participants.

```python
packet {
  packet {
    phase: ANNOUNCEMENT
    number: number_of_players
  }
}
```

## Player messaging

After the client is registered as a player (it has a session nuid and number in the pool)
it switches to game mode and can send/receive messages. There are two types of messages `broadcast` and 
`unicast`. `broadcast` messages are for everyone in the pool and `unicast` messages are only from one player to another.

Every time the server accepts a message from the client it should check:

- if the message has a valid session nuid
- if the message has a valid verification key
- if the message has a valid number
- if the message has a valid 'from_key' field
- if the message has a valid or null 'to_key' field

If the message has a null value for 'to_key' field, it means that it should be broadcast to every pool member
If the message does not have a null value for 'to_key' is should be unicast to the specified player.

## Blame messages

In the blame phase, players can exclude unreliable players from the pool.
If server got N-1 messages from players to exclude a player with verification key `excluded_key` then the player with this verification key should be excluded. The message should be in the following form:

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

If one of the players closes their connection during a round of cash shuffling, players should begin a new round without the missing player.

The server should send the new round message to remaining participants. 

```python
packet {
  session: "some session NUID"
  number: number_in_the_pool
  message:{
    str: "New round"
  }  
} 
```

## Exiting from the Shuffle

If everything goes well, all the clients will disconnect when shuffling is complete.