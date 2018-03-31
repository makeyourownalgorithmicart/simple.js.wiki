### Why?
Javascript's **for loop** structure is difficult for many new learners. It's not just children age 6-10 that find it difficult, even first year undergraduate students have found it difficult.

[Logo](https://en.wikipedia.org/wiki/Logo_(programming_language)), a visual language invented in 1967, has a particularly intuitive and simple loop structure:

```
REPEAT 4 [ FORWARD 100 RIGHT 90 ]
```

If all that's needed is t repeat something 4 times, the usual **for loop** is far too complex.

It isn't possible to implement this easily in Javascript sadly do we'll have to compromise and create a function which takes a function to be repeated. That's not ideal, but at least avoid the complexity of loop counters, continuation conditions and counter increments/decrements.

### Details
```
repeat(n, my_function)
```

Repeats `n` times, a supplied function `my_function` . You will have to provide the `my_function` yourself.

### Example and Test
A test sketch demonstrates repeating a function `my_circle` 5 times: [https://github.com/makeyourownalgorithmicart/simple.js/blob/master/examples/sketch_repeat.js](https://github.com/makeyourownalgorithmicart/simple.js/blob/master/examples/sketch_repeat.js)