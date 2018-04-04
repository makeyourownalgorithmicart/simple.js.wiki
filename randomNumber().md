### Why?
Most introductions to Processing and p5js will use random() to provide random locations, sizes of shapes or RGB levels for colour. However they gloss over the fact that random() will provide floating point numbers, like 12.43 or 0.383. These are dealt with transparently by p5js when used for locations, sizes and RGB colours - despite the fact that RGB level are actually integer 0-255, there is no such thing as a rectangle of length 12.3 pixels, etc.

Learners are then surprised when they want to use random() to pick integers for a different purpose, rolling virtual dice for example:

```
if (random(6) == 1) {
  // do something with a chance of 1/6
  // doesn't actually work because random(6) doesn't return integers
}
```

For beginners it would be much easier to have a function which picks whole numbers which is what most people intuitively do. This avoids having to learn about the difference between integers and floats, as well as the extra code `int(random())`.

A further complexity for new coders is the inconsistency of limits. `random(5)` could return 0 but never return 5. This is counter-intuitive for new coders.


***


### Details
There are two uses of `randomNumber()`.

```
randomNumber(n)
```

Returns a whole number between 0 and `n`, where the result could be 0 or `n`. 

```
randomNumber(a,b)
```

Returns a whole number between `a` and `b`, where the result could be `a` or `b`.


***


### Example and Test
A test sketch compares `random()`, `randomNumber(N)` and `randomNumber(a,b)`. [https://github.com/makeyourownalgorithmicart/simple.js/blob/master/examples/sketch_randomNumber.js](https://github.com/makeyourownalgorithmicart/simple.js/blob/master/examples/sketch_randomNumber.js)