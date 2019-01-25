### Update: circle() removed from simple.js

The circle() instruction no longer needs to be provided by simple.js as it has been introduced by [p5js 0.7.3](https://github.com/processing/p5.js/releases/tag/0.7.3).

This is good news as the p5js project has recognised the need to make the language more accessible to younger and non-technical newcomers to creative coding.


***



### Why?
Some learners find the word **ellipse** a little off-putting. The youngest children know what a **circle** is, but not all of them will know what an ellipse is.

Initial research suggests more people find the **diameter** a more comfortable concept than the **radius** when thinking about a circle's size.


***


### Details
![circle diagram](https://github.com/makeyourownalgorithmicart/simple.js/blob/master/wiki_images/simplejs_circle.png)
```
circle(x, y, diameter)
```

Draws a circle with a diameter of `diameter`, with its centre at `(x,y)`. 


***


### Example and Test
A test sketch compares circle() with ellipse(): [https://github.com/makeyourownalgorithmicart/simple.js/blob/master/examples/sketch_circle.js](https://github.com/makeyourownalgorithmicart/simple.js/blob/master/examples/sketch_circle.js)