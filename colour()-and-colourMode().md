### Why?
**p5js** uses the American English spelling of **colour**, that is, **color**.

Learners find themselves having to unnecessarily debug code where they've used **colour()** instead of **color()**. For others, the unfamiliar spelling makes **p5js** feel intrinsically unfamiliar. 

**simple.js** provides **colour()** and **colourMode()** which are effectively aliases for **color()** and **colorMode()**, respectively.

***


### Details

```
colour(arguments)
```

**colour(arguments)** can be used in place of **color(arguments)**. 

The **simple.js** implementation simply passes through the `arguments` to the native **color()**. This means we can use all the forms of arguments for **color()** listed on the **p5js** reference page:
* [https://p5js.org/reference/#/p5/color](https://p5js.org/reference/#/p5/color)

Examples: `colour(255, 0, 0)` returns a red colour, and `colour(128, 100)` returns a translucent grey colour.

```
colourMode(arguments)
```

**colourMode(arguments)** can be used in place of **colorMode(arguments)**. For example, `colourMode(HSB)` switches to HSB. 

***


### Example and Test
A test sketch demonstrates the use of **colour()** and **colourMode()**:
* use of RGB triplets
* use of the shorter (grey, alpha) combination
* use of switching to HSB color mode

[https://github.com/makeyourownalgorithmicart/simple.js/blob/master/examples/sketch_colour.js](https://github.com/makeyourownalgorithmicart/simple.js/blob/master/examples/sketch_colour.js)