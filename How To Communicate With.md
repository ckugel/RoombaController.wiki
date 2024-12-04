# How to communicate with
Communication with the controller application uses a TCP websocket. On the roomba controller side this just looks like using uart with putty. We accept data primarily for the field, and primarily return instructutions for the bot to execute.

## Field Data (App receives)
Field data starts with an F and is followed by pillar objects. A pillar object is formatted as ```o X Y HEADING Radius```.
So sending a field would look like: F {pillar} {pillar} ...

### Example
```
" F o 27.65 -5.89 0.00 4.29 o 21.75 25.25 0.00 6.56 o 56 -11 0.00 3 F "
```
this will send a field where there are 3 pillars (one pillar per o). As these are pillars on the field we can ignore their headings which are all 0 in this case. The first pillar has a radius of 4.29, the second of 6.56, and the last of 3 (all meters).

### Code to accomplish this
[Graph.c](https://github.com/ckugel/Waste-Cleanup/blob/master/EmbeddedApp/Waste_Management/Graph.c) has a function called **send_pillars_through_putty(Pillar\* pillars, uint8_t size)** which esentially sends a field. It starts and ends the send with F to denote a field.

## Desired position (App receives)
The cybot sends a desired Pose2D for the bot to travel to and heading for it to end with. The App will respond in turn with a routine to execute.

Data Format:
```
" d X Y Theta "
```
Data should be in meters and radians.

## Bot position (App receives)
The bot position should be received by the app and that will inform path planning decisions. This should be updated as frequently as possible. 

Data format:
```
" b o X Y Radius Theta "
```
The nice part about this is that you can use the send_pillar_over putty function and just give it the bot position

## Field edge (App receives)
We only need to receive two field edges and we should never run into more than that afterwards. Format:
```
" E $L $C "
```
Where:
- E is a constant to denote the type of data being sent.
- $L is the raw X or Y value that the edge is at relative to the starting position.
- $C is the direction that the edge is in. This should be a valuable of {N, E, S, W} for the direction is it in. for North, East, South, Or West. The reason we cannot just pass north or east is in case we start on the far West and there is an object blocking us to the east.

## Holes (App receives)
There are two ways in which we can receive holes or hole measurements. We can receive Full Calclated holes, where two vertexes of the square are known. The other way we can consume a hole is simply the estimated position of the hole (should be robot position + vector to sensor that read it). From there we can handle the path generation.

### Known hole
Send the app two coordinates, one for each corner of the square found. Data can be sent as: 
```
" H X1 Y1 X2 Y2 "
``` 
where X1, Y1, X2, and Y2 are all 0.3f floats.

### Hole measurement
Send the app a coordinate and a heading. The heading denotes the heading at which the bot was facing when it discovered the hole + an angle offset for which sensor read it. This does not need to be that strictly accurate as it will just be used to approximate a quicker way out of the current location without hitting more of the hole.
```
" h X Y Theta "
```

## Routines (App sends to bot)
The application will send back instructions to the bot in the form of turn to angle and drive magnitude instructions. In order for this to occur y'all should send a character over putty telling us you are ready for a new set of instructions. predating this ready signal the bot position, and any new field estimates should be sent. 

### Receive format
```
" Rp Quantity Type pp Quantity type pp ... pR "
```

## End
Send an "End" signal so that we know we are at our destination

```
x
```

