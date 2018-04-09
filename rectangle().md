### Why?
Many users, including experienced coders, find themselves typing **rectangle()**, instead of **rect()**, causing errors.

**p5js** seems inconsistent in its naming scheme for common instructions, **ellipse()** and **trianlge()** and not appreciated, and **ellipsoid()** has the same length as **rectangle()**.

An alias **rectangle()** for the built-in **rect()** would reduce cognitive interruption.

***


### Details

```
rectangle(arguments)
```

**rectangle(arguments)** can be used in place of **rect(arguments)**. 

The **simple.js** implementation simply passes through the `arguments` to the native **rect()**. This means we can use all the forms of arguments for **rectangle()** listed on the **p5js** reference page:
* [https://p5js.org/reference/#/p5/rect](https://p5js.org/reference/#/p5/rect)

Example: `rect(30, 20, 55, 55, 20)` draws a rectangle at **(30, 20)** of sides **55**, with rounded corners of radius **20**.

***


### Example and Test
A test sketch demonstrates the use of **rectangle()** and **rect()** showing their equivalence:

[https://github.com/makeyourownalgorithmicart/simple.js/blob/master/examples/sketch_rectangle.js](https://github.com/makeyourownalgorithmicart/simple.js/blob/master/examples/sketch_rectangle.js)