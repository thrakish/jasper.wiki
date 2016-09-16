# Physics

Applying physics to an entity in Jasper is easy! First, define an entity class.

```js
// Inside the game state's init function
jas.Entity.newClass('box', function (mutator) {
  var instance = this.rect(mutator);

  // create a new 'orthogonal' type of physics object. Does simple, old-zelda-like, physics.
  var physics = jas.Physics.inst('orthogonal');

  physics.bind(instance); // this gives the physics object access to the entities x and y.

  var speed = 2;

  var controller = jas.Controller.inst('controller', {
    RIGHT_IS_DOWN: function () {
		  // different kinds of physics objects use different
		  // methods, often accepting a value to change a vector
      physics.up(speed);
    }
  });

  return instance;
});

// create an instance of the entity and add it to the game.
jas.Entity.addEntity('box', {
  color: "#f00",
  x: 32,
  y: 32,
  w: 32,
  h: 32
}, 'player-group');

```

In your update loop, you'd want to check if the key is down. The callback function used in the entity class
definition will be called if the key is down.

```js
// in your game states function.
function update(time, Controller) {
  Controller.isKeyDown('RIGHT'); // all callback functions assigned to this will fire off.
},
// you'll want to draw the player
function render(Graphics) {
  Graphics.fillScreen("#363");
  Graphics.renderGroup("player-group");
}

```

You should see the box moves when you press the right arrow key down. When physics.bind is called, the physics object makes a shallow copy of your entity (just once when bind is called!). Afterwords, the physics object can adjust the entitys x and y by reference.

If you want to extend a physics class, you can do so...

```js
jas.Physics.newClass("myPhysics", function (mutator) {
  var instance = this.platformer(mutator);

	// add extra methods, variables related to the entities physics
  // whatever, you'd like.

	// always return instance
	return instance;
});
```

Currently, various classes are still under development in the Physics module.
