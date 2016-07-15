The controller module creates a master controller that uses events attached to the window.
The master controller publishes these events (using the jas.Event module) to various controller subscribers.

Besides the master controller (created by jas.init), all other controllers are injected into entities, and exploit
a closure to allow access to that entities private variables.

```js
// define the player
jas.Entity.newClass("player", function (mutator) {
  var instance = this.sprite(mutator);

  var spd = 2;  
  // note that the controller is made inside the newClass definition
  jas.Controller.inst({
    UP_DOWN: function() {
      instance.y -= spd; // doing so allows the controller to access 'private' variables
    },
    RIGHT_DOWN: function() {
      instance.x += spd;
    },
    DOWN_DOWN: function () {
      instance.y += spd;
    },
    LEFT_DOWN: function () {
      instance.x -= spd;
    }
  });
 
});
```

Controller instances are made with the 'inst' function like entities. The inst function takes a 'mutator' object just
like Entity.inst does to choose the kind of entity.

The caveat of this, is that the key needs to be watched in your game states update loop

```js
function update (time, Controller) {
  Controller.isKeyDown("UP"); // these fire the callback inside the 'player' constructor
  Controller.isKeyDown("RIGHT");
  Controller.isKeyDown("DOWN");
  Controller.isKeyDown("LEFT");
  
  // alternatively could use:
  Controller.areKeysDown(["UP", "RIGHT", "DOWN", "LEFT"]);

}
```

If the key is down, then all callbacks registered to that key are fired. To summarize what is happening:

* jas.init() uses the Controller module to create a 'master' controller. This controller creates various publications for each key event using the Event module. The master controller is 'Controller' being passed into the update function.
* In the entity's class declaration, an entity controller is created. The controller is actually creating subscriptions to the master controllers publications.
* Controller.isKeyDown checks if the key is down in the game state's update loop. If the key is down, the master controller publishes the event which fires the functions placed in the entity constructor.
