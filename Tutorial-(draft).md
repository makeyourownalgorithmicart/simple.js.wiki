This is a tutorial showing how to use the nice things that **simple.js** provides.


### 0. Getting Set Up
If you are new to coding, you may want to ask your teacher to set things up. 

To use **simple.js** simply include it in the HTML just like any other **p5js** library. Make sure it is referenced after the reference to **p5js** itself. 

Here is an example index.html file showing how simple.js is included:

```
<!DOCTYPE html>
<html>
  <head>
    <meta name="viewport" width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=0>
    <style> body {padding: 0; margin: 0;} </style>
    <script src="../p5.min.js"></script>
    <script src="../simple.js"></script>
    <script src="sketch_repeat.js"></script>
  </head>
  <body>
  </body>
</html>
```


### 1. First Steps
A **p5js** program always has two sections, like the following:

```
function setup() {

}


function draw() {

}
```

The two sections 