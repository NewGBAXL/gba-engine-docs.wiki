# LinkSystem API Documentation

The LinkSystem module was designed to parallel other network engines, built for Butano for GBA, and using API inspired from Massplayer System (MPS).

Usage images will be added in the future, as well as a tutorial on how to do the actual message passing with the handlers, and reads/writes. 


## Setting up LinkSystem
To use LinkSystem, place the .h & .cpp source files into their respective folders and ensure the `/src/link` folder is being compiled.

Next, in your `main.cpp` add `#include "link/LinkSystem.h"`, and paste `LinkSystem::initialize();` after `bn::core::init();`.

Finally, before every `bn::core::update();` should be a `LinkSystem::update();`.

After these steps are complete your project will be all ready to go!

## Registering a Handler
To register a handler in class `Example` with instance name `example_instance`, series 0x05xx,
- Include LinkHandler: `#include "link/LinkHandler.h"`

If using a handler that's part of a class:
- Create a global pointer: `template<> gp::Example* LinkHandler<gp::Example>::instance = nullptr;`
- Register the class instance after instantiating it: `LinkHandler<gp::Example> example_handler(0x0500, example_instance);`

If using a standalone static handler, simply:
- Call `LinkHandler::register_static_handler(0x0500, &example_static_handler);`

## Tech Specs
Each LinkMessage has a Type ID, 2 bytes in size. Each byte in the 2-byte pair has a logical meaning.
- The first byte corresponds to the handler, 64 different types: 0-63 (0x00-0x3F). 0x3F is reserved for system messages, DO NOT USE. One handler per class max. Handlers can be fully static and not tied to classes.
- The second byte is the message itself, 32 different types per handler: 0-31 (0x00-0x1F).

Message payload is where you send actual variables. Each message can handle up to 16 bytes, but do not pass unnecessary data back-and-forth since only 168bytes can be shared across all players per frame! Use bytes when possible instead of ints, as they only use 1/4 of the size. Messages without payloads (empty messages) are very efficient and should be preferred.