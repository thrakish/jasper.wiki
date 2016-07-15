Assets are the data that makes your game. If an entity is analogous to a shirt, the entities assets are the fabric and buttons``.
Assets are retrieved using the Asset module. Currently, jasper supports:

* Images
* Audio (still in progress)
* Tiled Map files (currently only uncompressed)

Creating an asset is simple. The preferred place to create one is in your game states init function.
```js
// the game states init function
function init () {
  jas.Asset.newImage("playerImage", "path/to/player.png", function (image) {
    console.log(image);
  });
}
```
