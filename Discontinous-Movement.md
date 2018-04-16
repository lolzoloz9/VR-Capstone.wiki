# Giant Stick
An Object attach its position and rotation when a ray cast selects the object. The object then pivots around the hand as it rotates on a giant pole.
## Advantages
- Simple. No one needs to be taught how to point at locations.
## Disadvantages
- The fish-pole problem Range at which you can select and move the object preciously is inversely
  proportional to the distance you are located away form the object. 
  - Although intuitive pointing at a precise location becomes ever increasingly
    difficult to maintain the same hand position for extended periods of time. If
    a user shifts their hand by dome degree we can get the distance offset with
    simple trigonometry. For a 5 m away object 1 degree of hand shift calculates
    to 0.1m away from original position. 10m -> 0.18m 15m-> 0.26m. 60m ->
    1m. The although increasingly difficult to move and object onto a bullseye
    it isn't the largest offset and should only really be considered when you
    want absolute precision at long distances or the shaking of an object becomes noticeable.
  - Solution: motion damping. Disregard small twitches in the players hands. 

# Vehicle Controls
move an object as if it where a vehicle. Gamification of movement is critical for game design. Many non-VR games use vehicles.
## Available Test scenes
- Car: gives a basic car controller. 
- Plane: gives a basic plane controller.
## Advantages
- Gamification. Movement systems are critical to games so critical that even the default oculus avatar controller is a tank controller.

## Disadvantages
- perspective: For a fixed camera object when a object moves in a scene the player is responsible for tracking it. Large objects are easy but diminish over a greater distance.
- objects removed from line of sight. Its difficult to use a vehicle while sitting in a fixed position. It harder to navigate properly when you don't know the information of an object.
   - Fixed camera. Fix the perspective on the object. Moving the players camera with the object. This induces motion sickness if not done correctly.
   - View screen and Camera. Add a fake screen with a camera on it. 
   - x-ray vision highlighting.
- controller take some getting used to for a player.
## Interesting Findings 
To quickly induce motion sickness just have a world's sky box rotate around a player without any objects to anchor the players view.

# Force Powers
use motion controllers position and velocity and acceleration to move an object.

## Available Tests
Scripts VRPositionMirror.cs and VRRigidBodyMirror modify the position transform of unity or the rigid body.
Modifying dampening value and motion type to set or add values based on player movements.
### Scenes Assets\Scenes\movement
All scenes have a cubes with movement scripts and prefab objects set up.
To move an object use the grip on either your right or left controller.
- Table test.
- Table test with gravity.
- giant block of cubes. 

## Variations
- Adding Force based on changes in velocity or acceleration. 
- Modifying Velocity based on velocity or acceleration.
## Advantages
- 
- Movement is predictable. Movement is tied into gestures from the player.
- Precise movement of objects can be made so long as there is sufficient motion damping. 
## disadvantages
- Gravity and other forces conflict with desired motion.
  - Solution: remove gravity and other forces
  - Solution: Snap to desired positions.

## Interesting Findings 
Although you can set arbitrary movements of a players hands to the movement of a object the mind quickly picks up on how to move it. 
