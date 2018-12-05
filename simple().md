### Why?
Some of the p5js defaults are not helpful for very new beginners. 

Examples include:
* the draw() loop which can confuse new coders when they want to draw patterns/shapes that make use of randomness
* strokes (outlines) which are so thin they are difficult to see
* an invisible canvas, meaning there is no visual feedback on the creation of a canvas, nor a comprehension of where objects are on an invisible canvas
* first shapes - eg circle or rectangle - are transparent, which is less familiar than filled shapes

This function aims to set better beginner-friendly defaults.


***


### Details
It would be nice to transparently change these defaults without the need for user intervention or any additional code in user sketches. Sadly this doesn't seem possible. A compromise is to create a function `simple()` to be called from the main sketch's `setup()` function.

```
function setup() {
  simple()
}
```

Currently this does the following:
* creates a default canvas `createCanvas(800,600)`
* sets `noLoop()`
* sets `strokeWeight(2)`
* sets `background('lightgrey')`
* sets `fill('yellow')`
* sets `angleMode(DEGREES)`


***


### Example and Test
A test sketch demonstrates these defaults: [https://github.com/makeyourownalgorithmicart/simple.js/blob/master/examples/sketch_defaults.js](https://github.com/makeyourownalgorithmicart/simple.js/blob/master/examples/sketch_defaults.js)