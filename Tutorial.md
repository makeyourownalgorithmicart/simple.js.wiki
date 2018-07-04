![simplejs logo](https://github.com/makeyourownalgorithmicart/simple.js/blob/master/logo/simplejs_logo.png)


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

We can ask **simple.js** to set some beginner-friendly options in **setup()** using the **simple()** instruction like this:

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

Note: since release v1.1 **simple()** creates a default 800x600 canvas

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

The number picked by **randomNumber()** will always be a whole number, sometimes called an **integer**.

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

We can see circles of different sizes - randomly chosen sizes in, fact.


***


### 6. Draw Random Sized Circles - But Not Too Small
Let's draw a row of four circles with each one having a randomly chosen size .. but a size that isn't too small.

What we mean is that the size is still chosen at random, but this time the range has a lower limit as well as an upper limit. That means the randomly chosen size can't be smaller than the lower limit. 

Let's take this in steps. For the first step, let's draw a row of circles of the same size **100**. We learned how to draw circles earlier in this tutorial. 

Here's the code, showing just the **draw()** section, because the **setup()** hasn't changed from before.

```
function draw() {
	// draw a row of circle of size 100
	circle(200, 300, 100);
	circle(300, 300, 100);
	circle(400, 300, 100);
	circle(500, 300, 100);
	circle(600, 300, 100);
}
```

And here's the resulting row of circles.

![row of circles](https://github.com/makeyourownalgorithmicart/simple.js/blob/master/tutorial/simplejs_tutorial_4.png)

Now lets change the code so the size of the circles is anything between **50** and **100**. We can do this by using the **randomNumber()** instruction in a new way. We can provide it with two numbers, the lower and upper limit of the range we want it to pick a random number from. This means we'll be using `randomNumber(50,100)`.

Here's the full program:

```
function setup() {
	// create a canvas
	createCanvas(800, 600);

	// simple.js defaults
	simple();
}

function draw() {
	// draw circle of random size
	circle(200, 300, randomNumber(50,100));
	circle(300, 300, randomNumber(50,100));
	circle(400, 300, randomNumber(50,100));
	circle(500, 300, randomNumber(50,100));
	circle(600, 300, randomNumber(50,100));
}
```

And the results of four runs of the code:

![circles with random size, lower and upper limit](https://github.com/makeyourownalgorithmicart/simple.js/blob/master/tutorial/simplejs_tutorial_5.png)

Cool! We can see the circles do have random sizes, but we can also see the circles don't get too small because of the lower limit of **50**.

***

### 7. Make Code Re-Usable
Sometimes we'll write code that we like so much that we'll want to use it again and again. It would be good if we could **re-use** useful code without having to type it all out again every time we want to use it.

We can do that by packaging up the code and giving it a name. Then, every time we want to *re-use* that code, we just call it by that name.

Look at the following code which draws a small flower at random location, using four small circles as petals.

```
function draw() {
	// random location (x,y)
	var x = randomNumber(800);
	var y = randomNumber(600);

	// four petals
	circle(x+10, y, 20);
	circle(x-10, y, 20);
	circle(x, y+10, 20);
	circle(x, y-10, 20);
}
```

Let's talk about the code. That `var x = randomNumber(800)` picks a number between **0** and **800** and gives it a name **x**. Whenever we use **x** in the code, it will always be interpreted as the number. Similarly **y** will be a number picked at random between **0** and **600**. 

Those things, **x** and **y** are called **variables**, which is why the code uses `var` to create them.

The next bit of code draws four small circles of size **20** at locations just above, below, to the right and to the left of **(x, y)**. You can see how the **variables** are being used instead of specific numbers for the location of the circles. 

Here's what one run of the code looks like. Another run will put the flower at a different location because the **(x,y)** will be different.

![flower](https://github.com/makeyourownalgorithmicart/simple.js/blob/master/tutorial/simplejs_tutorial_6.png)

Now imagine we love that flower so much that we want to package up the code and give it name. These code packages are called **functions**. We've seen functions before - the setup() and draw() sections we've been using are functions. In pretty much everything we use in **p5js** is a function - **circle()** is a function, so is **square()**. 

Let's make our own function. Have a look at the following code:

```
function my_flower() {
  // random location (x,y)
  var x = randomNumber(800);
  var y = randomNumber(600);

  // four petals
  circle(x+10, y, 20);
  circle(x-10, y, 20);
  circle(x, y+10, 20);
  circle(x, y-10, 20);
}
```

We can see the instruction `function mayflower()` used to create a new function and name it **my_flower**. We've put our flower drawing code inside the curley brackets `{ }`, simply copied and pasted from above. 

That's it! That's pretty much all there is to packaging up our own code so we can re-use it. 

To use this new **my_flower()** function we just use its name whenever we want to run all that packaged code. The following full program that shows us using **my_flower()** five times inside the **draw()** function.

```
function setup() {
  // create a canvas
  createCanvas(800, 600);

  // simple.js defaults
  simple();
}


function draw() {
  // draw 5 flowers
  my_flower();
  my_flower();
  my_flower();
  my_flower();
  my_flower();
}


function my_flower() {
  // random location (x,y)
  var x = randomNumber(800);
  var y = randomNumber(600);

  // four petals
  circle(x+10, y, 20);
  circle(x-10, y, 20);
  circle(x, y+10, 20);
  circle(x, y-10, 20);
}
```

Two things worth noticing about that code. The first is that the **draw()** function is now fairly empty, all it contains are the five references to **my_flower()**. That's because we've moved the bulk of the work to the function **my_flower()**. The second is that the **my_flower()** function is defined outside **draw()**. In fact it sits on it's own in the program, as an equal to the **setup()** and **draw()** functions.

Here's the result:

![my_flower() function](https://github.com/makeyourownalgorithmicart/simple.js/blob/master/tutorial/simplejs_tutorial_7.png)

We've just packaged up some code so that it can be re-used. And we've re-used it five times. Neat!

In larger projects, it's common for functions to be re-used by other coders. Whenever we use a **p5js** function we're re-using code that someone else kindly wrote.

***

### 8. Draw 100 Randomly Placed Flowers
Let's draw lots of flowers. In fact let's draw **100** flowers, all placed randomly on the canvas.

We could write code where we individually write out the instructions for **100** flowers, with each one having **4** circles - that that's **400** circles in total! That would be a very laborious and error-prone way of coding. Surely there's a better way?

There is a better way. We can ask our computer to repeat a set of instructions as many times as we want.

Have a look at the following and see if you can work out what it does:

```
repeat(10, my_flower)
```

The name of the instruction **repeat** suggests it repeats stuff. What does it repeat, and how often? That **10** looks like the number of repetitions we want. And that **my_flower** suggests that it is the function **my_flower** that's repeated **10** times. 

You'd be correct. 

Look at the following **draw()** function:

```
function draw() {
  // draw 10 flowers
  repeat(10, my_flower);
}
```

It's a really simple **draw()** function, with what looks like only one instruction `repeat(10 my_flower)`. That's all that's needed to draw that flower **10** times. 

![repeat(10, myflower)](https://github.com/makeyourownalgorithmicart/simple.js/blob/master/tutorial/simplejs_tutorial_8.png)

The power of coding is starting show itself. To draw **100** flowers we simply change that **10** to a **100**. Here's the full code:

```
function setup() {
  // create a canvas
  createCanvas(800, 600);

  // simple.js defaults
  simple();
}


function draw() {
  // draw 10 flowers
  repeat(100, my_flower);
}


function my_flower() {
  // random location (x,y)
  var x = randomNumber(800);
  var y = randomNumber(600);

  // four petals
  circle(x+10, y, 20);
  circle(x-10, y, 20);
  circle(x, y+10, 20);
  circle(x, y-10, 20);
}
```

And the results:

![repeat(100, my_flower)](https://github.com/makeyourownalgorithmicart/simple.js/blob/master/tutorial/simplejs_tutorial_9.png)

That's very busy! 

Before we leave this section, let's show how functions can be useful in a different way. That drawing has the flowers placed randomly all over the canvas, and some of the flowers are on or over the edges of the canvas. Let's fix this. To do that we just need to have a lower and upper limit on the random numbers used for the flower coordinates. All we need to do is change the **my_flower()** code as shown:

```
// random location (x,y) but away from the edge
var x = randomNumber(100, 700);
var y = randomNumber(100,500);
```

Because the horizontal location of a flower **x** must be between **100** and **700** it is kept away from the left and right edges of the canvas. The same idea applies to the vertical **y** coordinate.

The important thing is that by changing the actual definition of **my_flower()** we affect all code that uses this function. Here's what the new results look like:

![updated my_flower()](https://github.com/makeyourownalgorithmicart/simple.js/blob/master/tutorial/simplejs_tutorial_10.png)

We can see that every single flower is affected by the small change we made to **my_flower()**. Coding by breaking your project into smaller functions is a good habit. Smaller bits of code are easier to work with, less prone to error, and any fixes automatically filter through to anyone using those functions.

***

### 9. Let's Draw A Row of Lots of Flowers
This last topic combines both of the last two ideas of functions and repetition.

We want to draw a row of lots of flowers. We want them to start at the horizontal position **100** and repeat up to the horizontal position **600**. We want to place them as close together as possible, but not so close they look too crowded. 

How can we do this? We'll certainly **re-use** that **my_flower()** function that we made before. We'll have to change it because it currently draws flowers at random locations. Even if we got it to draw flowers at specific locations, we don't really want to be writing out lots of my_flower() instructions just to draw lots of flowers. working out the evenly spaced locations would be enough of a pain by itself, never mind the typing.

If only we had an easy way of repeating stuff but keeping a count as we went along, from a starting position to an end position.

Have a look at the following code, and see if you can work out what it does:

```
repeat(200, 600, 100, my_flower);
```

This is the **repeat()** instruction we've used above, but this time we're giving it more information through those brackets. We can see the reference to **my_flower**, so we're probably repeating that function, just like before.

What do those three numbers, **200**, **600** and **100** mean? They must control how often we repeat **my_flower()**, but how? The answer is that during the repetitions a count is kept. That count starts at **200**, is increased with every repletion by **100**, until it reaches **600** at which point the repetition ends. 

That may sound complicated do let's look at it another way:
- count is **200**, **my_flower()** is run, count is increased by **100**
- count is **300**, **my_flower()** is run, count is increased by **100** 
- count is **400**, **my_flower()** is run, count is increased by **100** 
- count is **500**, **my_flower()** is run, count is increased by **100** 
- count is **600**, **my_flower()** is run for the last time

We can see that **my_flower()** is run a total of **5** times. Notice that we didn't say we wanted **my_flower()** to be run **5** times, but that's what happened. What we did say is that we wanted the count to start at **200**, increase by **100** with every repetition, until it reached **600**.

If we could use that count as the horizontal position of the flowers, then we'd have a row of evenly spaced flowers. Wouldn't it be nice if that count was passed to **my_flower()**? 

It would, and it is. We need to update our definition of **my_flower()** to accept this information, and then use it to work out the location of the flower. Have a look at the following:

```
function my_flower(x) {
  // flower is at (x,y)
  var y = 300;

  // four petals
  circle(x+10, y, 20);
  circle(x-10, y, 20);
  circle(x, y+10, 20);
  circle(x, y-10, 20);
}
```

We can see there is now an **x** inside the brackets when we define the function. That means the function is expecting one piece of information to be passed to it. Inside the function, we have changed the code that works out the flower location. Before **x** and **y** were random numbers. Now **y** is simply set to **300**, half way down the canvas. What about **x**? A variable named **x** is created automatically when the function is used, and the value of **x** will be whatever is passed to the function. For example, if we used `my_function(10)` then **x** inside the function will be **10**. 

Let's try this. The following shows just the changed **draw()** function.

```
function draw() {
  repeat(200, 600, 100, my_flower);
}
```


And the result:

![repeat with counter](https://github.com/makeyourownalgorithmicart/simple.js/blob/master/tutorial/simplejs_tutorial_11.png)

That worked! The flowers are drawn at **x** **200**, **300**, **400**, **500**, and **600**.

Now let's see more of that code power. What happens if we change the amount the count increases from **100** to **50**? While we're at it, let's also change the count's starting value to **100**, and the end to **700**.

Here's the full code:

```
function setup() {
  // create a canvas
  createCanvas(800, 600);

  // simple.js defaults
  simple();
}


function draw() {
  // repeat flowers using counter
  repeat(100, 700, 50, my_flower);
}


function my_flower(x) {
  // flower is at (x,y)
  var y = 300;

  // four petals
  circle(x+10, y, 20);
  circle(x-10, y, 20);
  circle(x, y+10, 20);
  circle(x, y-10, 20);
}
```

The results show the how useful **repeat()** with a counter passed to a function can be.

![repeat with changed count](https://github.com/makeyourownalgorithmicart/simple.js/blob/master/tutorial/simplejs_tutorial_12.png)