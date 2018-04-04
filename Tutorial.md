This is a tutorial showing how to use the nice things that **simple.js** provides.


***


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


***


### 2. Create a Canvas
Let's create a canvas of size 800 wide, and 600 high. To do that we use **createCanvas()** and put the canvas **width** and **height** inside the brackets, like this:

```
function setup() {
  // create a canvas
  createCanvas(800, 600);
}
```

You can see the **createCanvas()** instruction is placed inside **setup()** because that's where we set things up like the canvas. We haven't made any changes inside **draw()**.

If we save these changes and reload our sketch, our browser won't show anything. The canvas is there, but it's invisible. This is something that **simple.js** can help with. 

We can ask **simple.js** to set some beginner-friendly options in **setup** using the **simple()** instruction like this:

```
function setup() {
  // create a canvas
  createCanvas(800, 600);

  // simple.js defaults
  simple();
}
```

One of the things it does is set the canvas background to a light grey colour so it is visible, but still neutral and not too intrusive.

If we save those changes and reload the sketch we should see the canvas now:

![grey canvas](https://github.com/makeyourownalgorithmicart/simple.js/blob/master/tutorial/simplejs_tutorial_0.png)

We'll see the other things **simple()** does later in this tutorial.

***

### 3. Draw a Circle
Now that we have a blank canvas, let's draw something. A circle is a simple yet beautiful shape. 

The instruction for drawing a circle is **circle()**. That was easy! 

We do need to say where we want the circle, and what size it needs to be. We need to tell the **circle()** instruction where to pin the centre of the circle on the canvas. The canvas is 800 pixels wide and 600 pixels high, so the middle is at **(400, 300)**. The **circle()** command also expects to be told the **diameter** of the circle. 

Here's the **circle()** command being used to draw a circle of size **200** pixels, centred at **(400, 300)**.

```
function setup() {
  // create a canvas
  createCanvas(800, 600);

  // simple.js defaults
  simple();
}

function draw() {
  // draw circle
  circle(400, 300, 200);
}
```

You can see we've put the **circle()** instruction inside the **draw()** section, because that's where we put instructions that actually crate our drawing.

Here's what the results look like:

![circle on canvas](https://github.com/makeyourownalgorithmicart/simple.js/blob/master/tutorial/simplejs_tutorial_1.png)

What a nice circle!

You may have noticed this happy circle is filled with a yellow colour and has a nice black outline. These are options that the **simple()** instruction set when we used it earlier.

***

### 4. Draw a Square
Another simple shape we can draw is a square. You won't be surprised that the instruction for drawing a square is **square()**. 

What information do we need to give to **square()**? Just like the circle, it needs to know where to draw the square, and what its size should be. Unlike the circle, we use the top left corner of the square to say where the square will be placed. The **square()** command expects the size to be the length of the square's side.

Here's the **square()** command being used to draw a square of size **200** with it's top left corner at **(300, 200)**.

```
function setup() {
  // create a canvas
  createCanvas(800, 600);

  // simple.js defaults
  simple();
}

function draw() {
  // draw square
  square(300, 200, 200);
}
```

Here's what the result looks like:

![square on canvas](https://github.com/makeyourownalgorithmicart/simple.js/blob/master/tutorial/simplejs_tutorial_2.png)

Nice!

***

### 5. Draw a Random Sized Circle
Let's add some unpredictability into our drawing. 

Let's draw that simple circle again, just like before, but this time we won't say what the size the circle should be. Instead we'll use the **randomNumber()** instruction to pick a random number for the size.

The **randomNumber()** instruction needs to be told from what range to pick a random number. If we want the size of the circle to be anything from 0 up to 200, we use `randomNumber(200)`. This could pick 0, or it might choose 7, or 134, or 200, or 199 ... we can't predict what it will choose. The only thing we do know is that the number will never be less that 0, and never be more than 200.

You can see the **randomNumber()** instruction being used where the **circle()** instruction expects the diameter. 

```
function setup() {
  // create a canvas
  createCanvas(800, 600);

  // simple.js defaults
  simple();
}

function draw() {
  // draw circle of random size
  circle(400, 300, randomNumber(200));
}
```

Because the size of the circle is now a random number, the result will be different every time we run the program. Here are the results of running it four times.

![random circle size](https://github.com/makeyourownalgorithmicart/simple.js/blob/master/tutorial/simplejs_tutorial_3.png)

