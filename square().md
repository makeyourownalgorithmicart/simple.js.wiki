### Update: square() removed from simple.js

The square() instruction no longer needs to be provided by simple.js as it has been introduced by [p5js 0.7.3](https://github.com/processing/p5.js/releases/tag/0.7.3).

This is good news as the p5js project has recognised the need to make the language more accessible to younger and non-technical newcomers to creative coding.


***


### Why?
The youngest of children will know what a square or a circle is, but not necessarily an ellipse or a rectangle.

The lack of a square() function for drawing squares is a barrier for some new learners. The additional complexity of a square being a special kind of rectangle is just enough to put some learners off, depriving them of their first successful sketch.


***


### Details
![square diagram](https://github.com/makeyourownalgorithmicart/simple.js/blob/master/wiki_images/simplejs_square.png)
```
square(x, y, size)
```

Draws a square with side of length `size`, with its top left corner at `(x,y)`. 


***


### Example and Test
A test sketch compares square() with rect(): [https://github.com/makeyourownalgorithmicart/simple.js/blob/master/examples/sketch_square.js](https://github.com/makeyourownalgorithmicart/simple.js/blob/master/examples/sketch_square.js)