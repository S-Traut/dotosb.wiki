# Storyboard
The storyboard object contains all sprites of your storyboard in their distinct layer array, his main purpose is to to create an interface with your sprites. Here is how the scruture of a storyboard object looks like:

```js
Storyboard {
  layers: Map(5) {
    'Background' => [ [Sprite], [Sprite], [Sprite] ],
    'Fail' => [],
    'Pass' => [],
    'Foreground' => [ [Sprite] ],
    'Overlay' => []
  }
}
```

## createSprite
Create a sprite object and link it directly to the storyboard object

**parameters**:

- Path: Relative path to your sprite, use the path starting from your beatmap folder, e.g "sb/myImage.png"
- Options: Configuration object of the sprite

**return**: [Sprite](https://github.com/foreseek/dotosb/wiki/API-Reference#sprite)

**example usage**:
```js
// Basic sprite creation, without options
const sprite = storyboard.createSprite('bg.jpg');

// Advanced sprite creation, with options
const sprite_advanced = storyboard.createSprite('bg.jpg', {
  layer: "Foreground",
  origin: "Centre",
  x: 320,
  y: 200
});
```

## write
Output the storyboard content into a file

**parameters**

- file_path: The file path that should be written

**return**: void

**example usage**:
```js
const storyboard = new Storyboard();
storyboard.write('out.osb');

/* OUTPUT FILE
[Events]
//Background and Video events
//Storyboard Layer 0 (Background)
//Storyboard Layer 1 (Fail)
//Storyboard Layer 2 (Pass)
//Storyboard Layer 3 (Foreground)
//Storyboard Layer 4 (Overlay)
*/
```

## toString
Converts a storyboard object to a string output, this is the function used to write.

**parameters**: none

**return**: String

**example usage**:

```js
const storyboard = new Storyboard();
const stringified_storyboard = storyboard.toString();
console.log(stringified_storyboard);
```

# Sprite
## add
## param
## createLoop
## toString

# Other functions
## newEvent
## newParam
## fromFile

# Constant
## EVENT_TYPES
