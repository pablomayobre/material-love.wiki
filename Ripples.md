# Ripples

Ripples are the haptic feedback provided by almost all the elements that expect user interactions, in Material-Design.

![Ripples animation](https://github.com/Positive07/material-love/blob/master/images/ripples.gif)

The ripple effect is also called [Surface Reaction](http://www.google.com/design/spec/animation/responsive-interaction.html#responsive-interaction-surface-reaction) in the Material-Design spec.

## Require `ripples.lua`

The first step for you to use this amazing effect is to require the `ripples.lua` file inside your project.

```lua
local ripple = require "material-love.libs.ripples"
```

## Ripples containers

There are a total of four BASIC types of ripples containers.

### Box
The `ripple.box` is the most basic type of ripple container, it's just a rectangle where ripples can propagate

In order to create a new ripple box just call `ripple.box` as following:
```lua
local box = ripple.box(x, y, w, h, time)
```
* `x`, `y`: The x and y coordinates of the box
* `w`, `h`: The width and height of the box
* `time`: The time it takes for a ripple to fill the container (defaults to `1`)

### Circle
Since using a box is not suitable for buttons such as the FAB button `ripple.circle` exists. It is the same as `ripple.box` but the container is a circle instead.

In order to create a new ripple circle just call `ripple.circle` as following:
```lua
local circle = ripple.circle(x, y, r, time)
```
* `x`, `y`: The x and y coordinates of the center of the circle
* `r`: The radius of the circle
* `time`: The time it takes for a ripple to fill the container (defaults to `1`)

### Custom

Since this two don't fit all the needs there is a third one which can be used to generate all types of containers (Actually the first two are based on this third one).

Create a custom container as follows:
```lua
local custom = ripple.custom(fn, fr, time)
```

* `fn`: A stencil function to use when drawing the ripples, this contains them and doesnt let them overflow
* `fr`: The final radius at which ripples will grow (for boxes is the diagonal, for circles the radius multiplied by two).
* `time`: The time it takes for a ripple to the final radius (defaults to `1`)

### The fourth type

This is COMPLETELY different so will be described in the Stencil section.

## Starting Ripples

To start a ripple on a container there are two ways, the first one is using the `ripple.start` function

```lua
ripple.start(container, x,y, r,g,b,a)
```

The second is using the `start` method of a `container` (`box`, `circle`, `custom`,...)
```lua
container:start(x,y, r,g,b,a)
```

Both this functions expect the following arguments
* `x`,`y`: The x and y coordinates where the ripple originates
* `r`,`g`,`b`,`a`: The RGBA values for the color of the ripple

## Fading ripples

After a ripple has begun 