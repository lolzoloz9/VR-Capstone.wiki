# Giant Stick
An Object attach its position and rotation when a ray cast selects the object. The object then pivots around the hand as it rotates on a giant pole.
## Advantages
- Simple. No one needs to be taught how to point at locations.
## Disadvantages
- The fish-pole problem Range at which you can select and move the object preciously is inversely
  proportional to the distance you are located away form the object. 
  - Although intuitive pointing at a precise location becomes ever increasingly
    difficult to maintain the same hand position for extended periods of time. if
    a user shifts their hand by dome degree we can get the distance offset with
    simple trigonometry. For a 5 m away object 1 degree of hand shift calculates
    to 0.1m away from original position. 10m -> 0.18m 15m-> 0.26m. 60m ->
    1m. The although increasingly difficult to move and object onto a bullseye
    it isn't the largest offset and should only really be considered when you
    want absolute precision at long distances or the shaking of an object becomes noticeable.
  - Possible solution: motion damping

