# Entities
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
* entity <-- contains basic x, y, w, h common to all entities
* rect <-- contains drawing instructions for a rectangle. a type of entity
* solid <-- contains basic collision. a type of rectangle
* sprite <-- an image based entity. supports animations. a type of solid
* tile <-- a type of sprite that makes up a map. a type of sprite
* map <-- a map that uses data from a tmx file. an entity made of entities.

## Extending a Class
Classes can be extended using the Entity.newClass method.

