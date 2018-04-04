This is a tutorial showing how to use the nice things that **simple.js** provides.

### 1. First Steps
A **p5js** program always has two sections, like the following:

```
function setup() {

}


function draw() {

}
```

The **setup()** section is where we put instructions to set up our working environment. For example, we might choose a canvas size and set its background colour.

The **draw()** section is where we put instructions to actually make our drawing. For example, we might choose to draw a circle or a square on the canvas.

Let's create a canvas of size 800 wide, and 600 high. To do that we use **createCanvas()** and put the canvas **width** and **height** inside the brackets, like this:

```
function setup()
  createCanvas()
```