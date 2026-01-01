Largely written by the friend in green, designed to help people who have never networked a game before with general concepts as well as how those concepts apply to the LinkSystem API.

# How Message Passing Works (Conceptual Overview)

LinkSystem communication is **event-based**, not state-based.

You do **not** share memory or variables between players.
Instead, you send **small messages** that represent _events_ (button presses, selections, confirmations), and each player updates their own local state when they receive them.

> Note: You are allowed to abstract LinkSystem to semi-automatically update variables with high-level generic game objects. This is advanced and unnecessary for most GBA games.

> Note: This guide uses "magic numbers" for the message IDs, but they can also be made into enums if preferred.

## High-Level Flow

1. A game event occurs locally (button press, action, state change)
2. A `LinkMessage` is constructed with a Message ID
3. Optional payload data is written
4. The message is sent
 Each message includes:
 * The sender’s player ID (originPlayer)
 * The message ID
 * Optional payload data  
 The receiving side does not need to track who sent a message manually; this information is always present.
5. On the receiving side, `handle_link_msg()` is called automatically
6. The receiver updates its own local variables

There is no polling for messages — delivery happens during `LinkSystem::update()`.

## Sending a Message

Sending is explicit and always initiated by game code.

Example (GBAGrandPrix, TrackSelect):
```
LinkMessage msg((uint16_t)0x0103); // cursor right
msg.send();
```


What this means:
* 0x01 selects the `TrackSelect` handler
* 0x03 identifies the “cursor right” event
* No payload → all players infer behavior from the message ID alone

If data is required:
```
LinkMessage msg((uint16_t)0x0104); // send kart id
msg.write_int(current_car);
msg.send();
```

The payload is attached to the message and delivered atomically.

### Player Identity
todo

## Receiving a Message

Messages are received only through a registered handler.

When a message arrives:
* The handler ID (upper byte) is used to find the active handler
* `handle_link_msg(const LinkMessage&)` is called
* Payload data is read in the same order it was written

Example:
```
void TrackSelect::handle_link_msg(const LinkMessage& msg)
{
    switch(msg.msgId & 0xFF)
    {
        case 0x04: // receive kart id
            current_cars[msg.originPlayer] = msg.read_int();
            break;
    }
}
```

Important notes:
* `msg.originPlayer` identifies who sent the message
* `LinkSystem::selfId` is your own constant ID
* Reads advance an internal cursor; order matters
* The message object is read-only aside from the read cursor

Design your logic so that:
* Local state can be reconstructed from events
* Missed frames do not break the game
* Gameplay does not depend on constant data streaming
* Data sent every frame frees up complex calculations and is size-optimized

## Authority Model (Distributed, Role-Based)
Due to GBA calculations, bandwidth, and hardware, it might make the most sense to design your game around a distributed, role-based model.
* All players run the same game code
* Any player may send messages
* Expensive or high-frequency logic should be executed by one designated player per task, with results shared via messages

Which player performs a task is a **design decision**, not a system requirement.

Generally speaking, the player with the lowest ID (most often selfId == 0) should be used as a coordinator by convention.
This is a small example of design taken from the classic server-client model.

Common patterns:  
* GBA0 coordinates menus, important game state, game results
* A specific player is responsible for their own position and collision
* Animation frames and effects are not networked, rather just events on when to begin/end, and other parameters

Pattern used throughout the examples:
```
if (LinkSystem::selfId == 0)
{
    LinkMessage msg((uint16_t)0x0103);
    msg.send();
}
```

This pattern demonstrates centralized responsibility, not a mandatory authority rule.
