> "I want to chronicle the development of the game for posterity."
   \- Person who is thinking about future career prospects and learning.

_This is all for an initial alpha encapsulating the core mechanics, online in a basic sense, presented via a friendly interface. Every feature should be if not fully realised then hinted and alluded to._

### Programming & Algorithms
The game stage will be a hexagonal grid. This is awkward compared to a typical square grid - existing functions and algorithms have to be polyfilled. Data structures will have to be made to compound and represent this grid, and functions provided for the most common operations.

Furthermore, methods of displaying this grid will have to exist as a separate piece of work (praise be to MVC).

***

1) R is the set of all tiles owned by player "Red". Select a random point, P1, in R, expand out checking whether neighbours are also contained in R. Repeat this until reaching all boundaries and have all these points become a set R1. 

2) Check the intersection of R and R1, if this is equal to R then the game continues otherwise choose a point, P2, such that P2 is contained in R but not in R1.

3) Repeat step 1 with P2 to get another set R2. Check the intersection of R and the union of R1 and R2, if this is equal to R player "Red" loses either R1 or R2, whichever is smaller.

4) Otherwise repeat step 3 until intersection of R and union of R1, R2, ... , Rn is equal to R. Then player "Red" loses all tiles except those within the largest subset of R.

***

Map editing:
It will be useful to have a map editor. Requirements are:
- Generate grid x columns by y rows on a canvas.
    - Canvas is draggable and zoomable.
- Clicking a tile cycles it through the different tile-types, which are:
    - Human
    - Spawn
    - Free
- On save, clamp map by tiles at furthermost points, output to JSON file.
- Map design should be done such that human tiles encompass the play area. In the future we could have the map tool check that this is the case.
- On display in the game, the map should zoom and centre itself appropriately.

### Server
The intention is to host a node application which uses Express to serve the game, and Sockets to manage/maintain connection. Within itself, it will handle game sessions and logic validation.

Eventually aspects of these files may have to interpolate with an RTDB for scaling.

### UI/UX Design
Flat-style, vector graphics for animals. Each animal will have a primary, secondary, and accent colour, and these will be used to style the overall page.

Asset list:
- Characters
    - Bear
    - Lion
    - Snake 
- Tutorial Graphics
    - Smoggy City
- Icons
    - Turn Timer
    - Finished Turn
    - Action Point
    - Tile progressions
- Timeline
- Overall Mockup of main play
- Logo
- Share Image

### Promotion (yes, this is still work...)
Once the initial demo is done, using some contacts below, send copy with invitation for endorsement and feedback.

###### White-hat:
- [United for Wildlife](https://www.unitedforwildlife.org/#!/join-us)
- Tab Newcastle

A Surveymonkey survey will be essential for feedback, and useful to include on the breakdown page.