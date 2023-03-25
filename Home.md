Welcome to the nx_gamepad wiki!

Specifications of input events sent from the *FlutterClient* to a *GameServer* can be seen in the following table:

|      Bitmask|    Event Data| Data Type|Sent from|Information|
|------------:|:------------:|---------:|--------:|:----------|
|`0b0000_xxx1`|         touch|     `n/a`|  Flutter|Touch events are used in order to establish a connection and update the client's state. See the other two tables for a breakdown of the recommended touch event packet protocol.|
|`0b0000_0010`|          gyro|`3x Float`| Platform|Gyroscope events are constantly sent as x, y, z, 100 times per second, if available, turned on, and if a connection has already been established.|
|`0b0000_0100`|        button| `1x Char`| Platform|Both key down and up events are sent whenever a digital button is pressed or released. For further information look at the list for the different character key button bindings.|
|`0b0000_1000`|          dpad| `1x Byte`| Platform|Dpad events are broken down into four bits in the order of north, south, east, west, and only two can be activated at a time.|
|`0b0001_0000`| left joystick|`2x Float`| Platform|Joystick events are only sent when one is moved, and an event is broken down into x and y.|
|`0b0010_0000`|right joystick|`2x Float`| Platform|Joystick events are only sent when one is moved, and an event is broken down into x and y.|
|`0b0100_0000`|  left trigger|`1x Float`| Platform|Trigger events are only sent as z when one gets moved.|
|`0b1000_0000`| right trigger|`1x Float`| Platform|Trigger events are only sent as z when one gets moved.|

Touch events on the *FlutterClient* can vary widely and should issue action requests in order to update the state whenever it is needed. The following tables show how the first three bits are reserved in order to allow for proper synchronizations between a client and server:

### Client

|Bitmask Byte [0]|Byte [1]|  Message|Description|
|---------------:|-------:|:-------:|-----------|
|        `0b0001`|     `x`|   action|Sends individual data to a server in order to get a new state. The `x` marks what action needs to be performed on the server, so that each one can have different amounts of additional bytes.|
|        `0b0011`|   `n/a`|broadcast|The client should send a unique code after the bitmask as a broadcast, which should only be recognised by one specific game, and then wait for the answers from different compatible servers in the local network.|
|        `0b0101`|     `x`|    state|This bit sequence tells the server to send all necessary information for the requested state and signals it to be changed. Each value for `x` stands for an individual state and could be interpreted as a specific user interface.|
|        `0b1001`|     `x`|   update|The last bit sequence from a client toggles a frequent update stream for single purpose widgets on or off. The `x` tells which update is meant and should be used, if updating the whole state of a user interface is too expensive.|

### Server

|Bitmask Byte [0]|Byte [1]|Message|Information|
|---------------:|-------:|:-----:|-----------|
|        `0b0001`|   `n/a`|   info|After receiving a broadcast, the server can send some information more relatable than just the address to the client in order to tell that it is available.|
|        `0b0010`|   `n/a`|   quit|The server can quit the connection to a client and add additional information for its reason.|
|        `0b0100`|     `x`|  state|Answer to a specific state change request with the same `x` value as a response and all other necessary additional bytes to build a new user interface from scratch.|
|        `0b1000`|     `x`| update|Frequent stream of data to a specific widget, with `x` as a label to the specific update, and the latest bytes required to change it.|
|        `0b1100`|     `x`| effect|There is an effect to be performed on the gamepad. The byte `x` stands for a single action like rumble or sound effect.|

The *HomePage* of the *FlutterClient* deals with all incoming UDP messages from a server with streams, and redirects state changes to a separate stream onto the *GamePage*. In order to have a better separation between business logic and views, streams should probably be in their own class, as individual updates need to be funneled through the *HomePage* to the specific part of *GamePage* layout.

Furthermore, it is recommended to have a new layout for each state to easily update everything at once. Specific actions, states, and updates have to be implemented on the server side to only send a response, if the current active state on the server allows for it. This should easily be achievable with the state pattern.

Input events from the dpad, joysticks, and triggers are put together into a single packet, as on the Android platform they are all processed at once. This might not be the case for iOS and Linux but it means that the server has to check for all of these events in one cycle, so that a packet consisting of both left and right joystick events for example, would have `0b_0011_0000` as the first byte and 16 additional bytes for the 4 floating point values. Lastly, the following list shows all key button events mapped to their specific character which can be received on a server:

|     Button| down|   up|
|:---------:|:---:|:---:|
|          A|`'a'`|`'A'`|
|          B|`'b'`|`'B'`|
|          X|`'x'`|`'X'`|
|          Y|`'y'`|`'Y'`|
|          L|`'l'`|`'L'`|
|          R|`'r'`|`'R'`|
| Left Thumb|`'t'`|`'T'`|
|Right Thumb|`'z'`|`'Z'`|
|     Select|`'c'`|`'C'`|
|      Start|`'s'`|`'S'`|
