# Entity
Jasper makes use of several modules. One of the most important ones is the Entity module.
An entity could be the player in your game, platforms, walls, a GUI component, and much more; entities are game objects.
Entities are created by the Entitiy.inst method, and added to the game's entities with Entity.addEntity like so:

```js
var rect = jas.Entity.inst("rect", {x: 32, y: 32, w: 32, h: 32, color: "red"}); // declare an entity
jas.Entity.addEntity(rect); // add it to the games list of entities
jas.Entity.addToGroup(rect, "player-group"); // add it to a group

// Or all on one 'line'
jas.Entity.addEntity(jas.Entity.inst("rect", {
  x: 128,
  y: 128,
  w: 32,
  y: 32,
  color: "blue"})
, "wall-group");

```
## Entity Groups
Entities are interfaced through groups (even if they are alone in a group). A single entity can be added to several groups, though only one will exist in your game. I will repeat: an entity group represents a common interface between entities. Jasper offers various entity classes. Different entities of various classes can occupy the same group (It's recommended though that they share an interface i.e. the same commands)

## Built in Classes
There are many existing entity classes in Jasper. They can be extended, and configured to any specification. The built
in classes include:
* **entity** <-- contains basic x, y, w, h common to all entities
* **rect** <-- contains drawing instructions for a rectangle. a type of entity
* **circ** <-- contains drawing instructions for a circle. a type of entity
* **shape** <-- relays the constructor to make a rect or a circ
* **composite** <-- An entity made of other entities (layered sprite, a map, a gui)
* **component** <-- A GUI component. a composite entity. 
* **widget** <-- A component that nests other components. A GUI Container.
* **text** <-- An entity that is text on the screen.
* **label** <-- A component with two layers, a shape entity and text entity. 
* **sprite** <-- an image based entity. supports animations. a type of solid
* **tile** <-- a type of sprite that makes up a map. a type of sprite
* **map** <-- a map that uses data from a tmx file. an composite entity.

## Extending a Class
Classes can be extended using the Entity.newClass method. Jaspers Entity.inst method uses the factory pattern to create entities. That factory is extensible. This is how you could extend the solid class:
```js
// This is how jasper works 'under the hood'. constructors rely on mutator objects
jas.Entity.newClass("wall", function (mutator) {
  mutator = mutator || {}; // not required, but I do this
  var instance = this.rect(mutator); // here we are extending Jaspers 'rect' class. 'this' is 'jas.Entity'
  // we can include private variables
  var isSecretDoor = mutator.isSecretDoor;

  // provide it with methods
  instance.tellSecret = function () {
    if (isSecretDoor) {
      console.log("I'm a secret door");
    }
  }
  
  return instance; // don't forget to return it!
});
```
In the above example, we are supplying jas.Entity with the name of the new class and a 'mutator function'. This mutator function will be the first of several called in a chain. A mutator object is supplied along the way and returns an entity with all the qualities of a rectangle, plus whatever we want.

Next, it's called just like our first example.
```js
jas.Entity.addEntity(jas.Entity.inst("wall", { // use the new class!
  x: 32,
  y: 32, // set values in mutator object
  w: 32, 
  h: 32, 
  color: "#ff0", // you can use hex
  isSecretDoor: true),
"secretDoors"); // add to secretDoors group

```
All of the above examples are encouraged to be placed in your init function for your game state. In your update and render functions, you'd access the entities by group and use the groups interface.

## sprites
One of the most commonly used Entity classes will be a sprite. A sprite is an entity that is rendered as an image, or part of an image. Sprites support animations as well. Here's how you'd create a sprite
```js
var sprite = jas.Entity.inst("sprite", {
    x: 96,
    y: 64,
    w: 32,
    h: 32,
    imageId: "spriteSheet", // THIS HAS NOT BEEN INITIALIZED. See example below.
    animations: [
      {name:"still", start: 0, stop: 1, def: true} // This will be a single frame.
    ]
  },
```
sprites will use images to draw themselves. Images are loaded with [jas.Asset](https://github.com/thrakish/jasper/wiki/Asset). It's recommended you wrap your sprite creation with jas.Asset.newImage:

```js
jas.Asset.newImage("player", "js/test/res/images/player.png", function () {
      // define a new class based on sprite
      jas.Entity.newClass("player", function (mutator) {
        var instance = this.sprite(mutator); // 'this' is Entity with capital E
        var mutator = mutator? mutator: {};
        instance.spd = mutator.spd? mutator.spd: 2;
        var lastHit = Date.now();
        
        return instance;
      });
      
      // add a new entity of type 'player'
      jas.Entity.addEntity(jas.Entity.inst("player", {
        x: 32,
        y: 32,
        w: 32,
        h: 32,
        imageId: "player",
        animations: [
          { name: "sd", start: 0, stop: 1, def: true}, 
          { name: "wd", start: 0, stop : 8, looping: true},
          { name: "wu", start: 8, stop : 16, looping: true},
          { name: "su", start: 8, stop : 9, looping: true},
          { name: "wr", start: 16, stop : 24, looping: true},
          { name: "sr", start: 16, stop : 17, looping: true},
          { name: "wl", start: 24, stop : 32, looping: true},
          { name: "sl", start: 24, stop : 25, looping: true}
        ]
      }), 'player');
      
    });
```
Sprites, rectangles, maps and other entities can be drawn using the shared getDraw interface. getDraw is used to send drawing instructions to Jaspers [graphics](https://github.com/thrakish/jasper/wiki/Graphics) module, which is made available through every game states render function.
