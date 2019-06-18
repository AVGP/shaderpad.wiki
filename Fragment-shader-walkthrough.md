Let's walk through some fun with fragment shaders. Enter the following into the fragment shader box.

## Let's start with a color

Let's start by making all pixels turn into a single color. The following code will turn the canvas red.

```glsl
precision highp float;
varying highp vec2 vTextureCoord;

uniform sampler2D uSampler;

void main(void) {
  gl_FragColor = vec4(1.0, 0.0, 0.0, 1.0); // turns the canvas red
}
```

## Making it into a gradient

How about we turn that into a gradient that gets more red to the right and more green to the bottom?
The code below uses a shorthand to use the x and y coordinates for the red and green values in the color data.

```glsl
precision highp float;
varying highp vec2 imgCoord;

uniform sampler2D img;

void main(void) {
  gl_FragColor = vec4(imgCoord.xy, 0.0, 1.0);
}
```

## Moving it to the middle

Right now, our origin (0, 0) is at the top left. For a bunch of neat tricks it's nicer to have (0, 0) be at the middle of our canvas. We can get to that in two steps: 

1. Multiply the coordinates by 2.0 (which scales our values from 0-1 up to 0-2. Then we subtract 1, scaling them to -1 to +1.
2. Using the absolute value to get values between 0 - 1, with 0 being in the middle and 1 being at all outer edges.

```glsl
precision highp float;
varying highp vec2 imgCoord;

uniform sampler2D img;

void main(void) {
  vec2 p = abs(imgCoord.xy * 2.0 - 1.0);
  gl_FragColor = vec4(p, 0.0, 1.0);
}
```
