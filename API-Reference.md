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
## write
## toString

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
