# How to communicate with
Communication with the controller application uses a TCP websocket. On the roomba controller side this just looks like using uart with putty. We accept data primarily for the field, and primarily return instructutions for the bot to execute.

## Field Data (App receives)
Field data starts with an F and is followed by pillar objects. A pillar object is formatted as ```o X Y HEADING Radius```.
So sending a field would look like: F {pillar} {pillar} ...

### Example
```F o 27.65 -5.89 0.00 4.29 o 21.75 25.25 0.00 6.56 o 56 -11 0.00 3 F```\
this will send a field where there are 3 pillars (one pillar per o). As these are pillars on the field we can ignore their headings which are all 0 in this case. The first pillar has a radius of 4.29, the second of 6.56, and the last of 3 (all meters).

### Code to accomplish this
[Graph.c](https://github.com/ckugel/Waste-Cleanup/blob/master/EmbeddedApp/Waste_Management/Graph.c) has a function called **send_pillars_through_putty(Pillar\* pillars, uint8_t size)** which esentially sends a field. I starts and ends the send with F to denote a field.

## Bot position (App receives)
**TODO: IMPLEMENT**

## Field edge (App receives)
**TODO: IMPLEMENT**

## Hole (App receives)
**TODO: IMPLEMENT**

## Routines (App returns)
The application will send back instructions to the bot in the form of turn to angle and drive magnitude instructions.

