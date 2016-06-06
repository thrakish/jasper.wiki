The controller module creates a master controller that uses events attached to the window.
The master controller publishes these events (using the jas.Event module) to various controller subscribers.

Besides the master controller (created by jas.init), all other controllers are injected into entities, and exploit
a closure to allow access to that entities private variables.

```js
// define the player
jas.Entity.newClass("player", function (mutator) {
  var instance = this.sprite(mutator);

  var spd = 2;  

  jas.Controller.inst({
    UP_DOWN: function() {
      instance.y -= spd;
    },
    RIGHT_DOWN: function() {
      instance.x += spd;
    },
    DOWN_DOWN; function () {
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
