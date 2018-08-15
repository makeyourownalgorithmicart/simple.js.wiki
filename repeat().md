### Why?
Javascript's **for loop** structure is difficult for many new learners. It's not just children age 6-10 that find it difficult, even first year undergraduate students have found it difficult.

[Logo](https://en.wikipedia.org/wiki/Logo_(programming_language)), a visual language invented in 1967, has a particularly intuitive and simple loop structure:

```
REPEAT 4 [ FORWARD 100 RIGHT 90 ]
```

If all that's needed is t repeat something 4 times, the usual **for loop** is far too complex.

It isn't possible to implement this easily in Javascript sadly do we'll have to compromise and create a function which takes a function to be repeated. That's not ideal, but at least avoid the complexity of loop counters, continuation conditions and counter increments/decrements.


***


### Details
There are two basic forms of the `repeat()` command.

```
repeat(n, my_function)
```
Repeats `n` times, a supplied function `my_function` . You will have to provide the `my_function` yourself.

```
repeat(start, end, step, my_function)
```
Repeats the supplied function `my_function` passing it a parameter that starts at `start`, ends at `end`, increasing in steps of `step`. The parameter's values will include `start` and `end`. The supplied `my_function` must accept a single parameter, this loop counter, which it can choose to use or ignore. 


***


### Example and Test
A test sketch demonstrates repeating a function `my_circle` 5 times. 

It also demonstrates the use of the second form of `repeat` with a function `my_square(x)` where `x` starts from 100, grows by 50, until it reaches 400.

[https://github.com/makeyourownalgorithmicart/simple.js/blob/master/examples/sketch_repeat.js](https://github.com/makeyourownalgorithmicart/simple.js/blob/master/examples/sketch_repeat.js)