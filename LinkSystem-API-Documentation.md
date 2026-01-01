# LinkSystem API Documentation

The LinkSystem module was designed to parallel other network engines, built for Butano for GBA, and using API inspired from Massplayer System (MPS).

Usage images will be added in the future, as well as a tutorial on how to do the actual message passing with the handlers, and reads/writes. 


## Setting up LinkSystem
To use LinkSystem, place the .h & .cpp source files into their respective folders and ensure the `/src/link` folder is being compiled.

Next, in your `main.cpp` add:  
`#include "link/LinkSystem.h"`

After `bn::core::init();` call:  
`LinkSystem::initialize();`

Finally, before every `bn::core::update();` call:  
`LinkSystem::update();`

After these steps are complete your project will be all ready to go!

> Note: Remember to include `link/LinkSystem.h` and call `LinkSystem::update();` every random place in the code you have Butano updating!

## Registering a Handler
Handlers define which object (or static function) receives incoming messages for a given Message Top ID (the upper byte).

Each handler ID may only be registered once at any given time. Only 63 different handlers may be defined by the game programmer.

Include:
`#include "link/LinkHandler.h"`

### Class-bound Handlers
1. Declare a global instance pointer specialization:  
 `template<> Example* LinkHandler<Example>::instance = nullptr;`

2. Register the handler after the object is instantiated:  
 `LinkHandler<Example> example_handler(0x0500, example_instance);`  
 In this example, Message Top ID 0x05 is being registered to the Example class.

To register a handler in class `Example` with instance name `example_instance`, series 0x05xx,
- Include LinkHandler:  
 `#include "link/LinkHandler.h"`

The handler class _must_ define:  
 `void handle_link_msg(const LinkMessage& msg);`  
 Incoming messages are dispatched automatically and sent to this function.

### Static / Standalone Handlers
Handlers may also be registered without a class instance.  
Todo

### Handler Lifetime and Scope
Handlers are not global by default.
* Constructing a LinkHandler<T> registers it
* Destroying it unregisters it

**Example reference** (GBAGrandPrix):
{
    gp::TrackSelect trackselect;
    LinkHandler<gp::TrackSelect> trackselect_reg(0x0100, trackselect);
    trackselect.execute();
} 

> Note: Only one class instance per class can currently have a registered handler. This might be changed in the future.

## Message ID Layout
Each LinkMessage has a 16-bit ID:  
`0xHHMM`

* HH – Handler ID (0–63 / 0x00-0x3F)
* MM – Message ID (0–31 / 0x00-0x1F)

Handler ID `0x3F` is reserved for internal system use and must not be used.

**Example reference** (GBAGrandPrix):

LinkHandler<gp::TrackSelect> trackselect_reg(0x0100, trackselect);


Messages sent by this handler include:
`LinkHandler<gp::TrackSelect> trackselect_reg(0x0100, trackselect);`

Messages sent by this handler include:
0x0100  // request start
0x0102  // cursor left
0x0103  // cursor right
0x0104  // send kart id

0x0100  // request start
0x0102  // cursor left
0x0103  // cursor right
0x0104  // send kart id

### LinkMessage Basics
#### Creating and Sending
LinkMessage msg((uint16_t)0x0103);
msg.send();

Messages may optionally contain payload data.

#### Payload Writing
msg.write_int(current_car);
msg.send();

#### Payload Reading
int car = msg.read_int();

Reads must occur in the same order as writes.
The internal read index advances automatically.

## Tech Specs
Each LinkMessage has:
* 2-byte message ID
* Up to 16 bytes of payload data

Payload bandwidth is shared across all players.  
It is limited to approximately 168 bytes per frame of payload data if only using maximum payload sizes.  
It is limited to approximately 120 events per frame if only using empty payloads.

Recommendations:
* Prefer empty messages when possible
* Prefer few large messages instead of many small messages when possible
* Use bytes instead of ints when appropriate
* Avoid continuous state streaming; send events instead

### Reserved System Messages
Handler ID 0x3F is reserved for LinkSystem internal traffic, including:
* Getting player IDs

User code must not register handlers or send messages using this ID.  
If attempting to register a handler with this ID a Butano runtime error will display.

