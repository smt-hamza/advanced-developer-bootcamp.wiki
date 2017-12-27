# Animations with CSS

links to cool articles:  
* [Improve UX with animations](https://medium.com/bridge-collection/improve-the-payment-experience-with-animations-3d1b0a9b810e)

Animations are easy, coming up with animations is the hard part! Conceptualising how things should move is the hard part. Here is where a design background comes in handy. 

# Intro to Pseudo-classes

A CSS pseudo-class is a keyword added to a selector that specifies a special state of the selected element(s). 

Pseudo-classes let you apply a style to an element not only in relation to the content of the document tree, but also in relation to external factors like the history of the navigator (:visited, for example), the status of its content (like :checked on certain form elements), or the position of the mouse (like :hover, which lets you know if the mouse is over an element or not).

```css
selector:pseudo-class {
  property: value;
}

```

[MDN Pseudo-classes](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-classes)

We will be examining the following in more detail, 

* hover
* active 
* focus

## pseudo-class Hover

Trigger by a user mousing over -> `:hover `

```css
div:hover {
 background: purple;
}
```

## pseudo-class Focus

Triggers when an element "receives focus" `:focus`

```css
input:focus {
 color: red;
}
```

## pseudo-class Active

Triggers when an element is "being activated by user". 
When the element performs an action, that is what meant by being
activated by a user. Like when you click a button, the act of pressing
is activating the button. 

```css
button: active {
 color: green;
}
```

### Example

```html
<h3>Using only CSS...</h3>
<button id="btn1">Turn me purple WHILE a user clicks me</button>
<button id="btn2">Turn me green when a user mouses over me</button>
<button id="btn3">Turn me orange while I have focus(whatever that means)</button>
```
```css
#btn1:active {
  background-color: purple;
}

#btn2:hover {
  background-color: green;
}

#btn3:focus {
  background-color: orange;
}
```

### Example

```html
<link href="https://fonts.googleapis.com/css?family=Lato:300,400" rel="stylesheet">

 <h1>This Button Does Nothing</h1>
 <button class="btn">Click Me</button>
```

```css
body {
  background: #fcd04b;
  font-family: 'Lato';
  color: white;
}

h1 {
  font-weight: 300;
  text-align:center;
}

.btn {
  outline: none;
  border: none;
  cursor: pointer;
  display: block;
  position: relative;
  background: #fcad26;
  font-size: 16px;
  font-weight: 300;
  color: white;
  text-transform: uppercase;
  letter-spacing: 2px;
  padding: 25px 80px;
  margin: 0 auto;
  /*first is the x offset and the second is the y-offset, third is the color*/
  box-shadow: 0 6px #efa424;
  border-radius: 20px;
}

.btn:hover {
  box-shadow: 0 4px #efa424;
  top: 2px;
}

/*When clicking on the button and keeping it clicked, it looks like it is being pressed in.*/
.btn:active {
  box-shadow: 0 0 #efa424;
  top: 6px;
}

```

# CSS Transform

Transform lets you manipulate the coordinate space of the 
CSS visual formatting model. Lets you 
* move, 
* warp, 
* rotate and 
* scale elements. 

[MDN Transform() documentation](https://developer.mozilla.org/en-US/docs/Web/CSS/transform?v=control)

## Translation()

Move something around

* `transform: translateX(arg)` - horizontal movement
* `transform: translateY(arg)` - vertical movement
* `transform: translate(argA, argB)`

```css
div{
 transform: translateX(100px);
}
```
**After translating an element any subsequent transforms won't be on the new value of the element after the transformation but on the original x and y coordinates**

!! That is the reason that transformation is used when it is triggered not as default on a page, 
because the page doesn't remember the state of the new position of the element but only the original before the
transformation took place.
The best way of doing this, is position something on the page where you want it, when it loads and then a trigger a transform to transform it. 

### Example

```html
<p></p>
<p class="move-right"></p>
<p></p>
<p class="move-down"></p>

```

```css
/* #3498db; */
/* #f1c40f */

p { 
  width: 50px;
  height: 50px;
  background-color: #1abc9c;
}

p.move-right {
  background-color: #3498db;
  transform: translateX(100px);
}

p.move-down {
  background-color: #f1c40f;
  transform: translateY(20px);
}

p:hover {
  transform: translate(20px, 20px);
 /***After translating an element any subsequent transforms won't be on the new value of the element after the transformation but on the original x and y coordinates***/
}
```

## Scale()

[MDN Scale() documentation](https://developer.mozilla.org/en-US/docs/Web/CSS/transform-function/scale)
[Transform-Origin documentation](https://developer.mozilla.org/en-US/docs/Web/CSS/transform-origin)

Scaling, alter the size of an element

* `transform: scaleX(arg)` - stretching horizontally
* `transform: scaleY(arg)` - stretching vertically
* `transform: scale(arg)` or `transform: scale(argA, argB)` 

```css
div{
 transform: scale(2);
 /* doubles the size of divs */
}
```

### Example

```html
<p>Hello</p>
<p class="transformed">Hello</p>
```

```css
p { 
  width: 50px;
  height: 50px;
  background-color: #1abc9c;
  color: #ecf0f1;
  border: 2px solid #2c3e50;
}

.transformed {
  background-color: #3498db;
  transform: scale(2);
  transform-origin: 0 0;

  /*
    Where the origin of the transformation is happening., standard is the from the middle of the element evenly, 
    now it scales  2x, whilst remaining with the same origin top, left origin, 
    origin: 0 0, sets the origin to the top left instead of the standard which is in the middle. 
  */


  /*
     transform-origin: left; 
     which keeps the y origin in the center, but the x-origin will be made to transform 
     from the left, keeping the left fixed and growing from there.
  */

  /*
     transform-origin: left top; = transform-origin: 0 0;
     transform-origin: left bottom; 
     
     transform-origin: right top;  
     => scales to the left where right side is fixed, scales to the bottom where the top is fixed.

     transform-origin: right bottom; 
     transform-origin: center;  => default - scale from the center
  */
}
```
## Rotate()

[MDN Rotate() documentation](https://developer.mozilla.org/en-US/docs/Web/CSS/transform-function/rotate)
[Angle types](https://developer.mozilla.org/en-US/docs/Web/CSS/angle)

Rotations using CSS to rotate things

```css
div{
 transform: rotate(45deg)
}
```


### Example

```html
<p>Hello</p>
<p class="transformed">Hello</p>
```

```css
p { 
  width: 50px;
  height: 50px;
  background-color: #e74c3c;
  color: #ecf0f1;
  border: 2px solid #2c3e50;
}

.transformed {
  background-color: #9b59b6;
  transform: rotate(90deg);
  /*Choosing the point around which to rotate the element on*/
  transform-origin: top left;
}
```

_Note: To add multiple transforms, you must add them inline, otherwise
the last transform will override the previous ones. 
 transform: rotate(90deg) scale(0.5)_

## Vendor Prefixes 

[MDN Vendor Prefixes](https://developer.mozilla.org/en-US/docs/Glossary/Vendor_Prefix)
[COOL!!! CSS AUTOPREFIXER](https://autoprefixer.github.io/)

_They clutter demo code - so use only in production code, use autoprefixer_

# Transitions Basics

[MDN CSS Transitions](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Transitions/Using_CSS_transitions)

Translating, scaling, rotating is cool but it's not animation!

Transitions allow us to control animation speed when changing CSS properties. 

_double the size of this **div over 3 seconds**_

**4 transition properties**
* transition-duration
* transition-property
* transition-timing-function
* transition-delay

### Example

```html
<p class="box">NO TRANSITION</p>
<p class="animated box">TRANSITION</p>
<p class="crazy box">CRAZINESS</p>
```

```css
.box {
  background: #9b59b6;
  height: 200px;
  width: 200px;
  line-height:200px;
  text-align: center;
  color: white;
  font-size: 20px;
}

.animated {
  transition-property: background;
  transition-duration: 1s;
  transition-timing-function: linear;
}

.box:hover {
  background: #e74c3c;
}

.crazy {
  transition: transform 3s 1s, background 1s 1s;
}

.crazy:hover {
  transform: rotate(720deg) scale(0.5);
  background: #e67e22;
  border-radius: 100px;
}
```

## Transition-Duration and Transition-Property

[MDN Transition-Duration](https://developer.mozilla.org/en-US/docs/Web/CSS/transition-duration)
[MDN Transition-Property](https://developer.mozilla.org/en-US/docs/Web/CSS/transition-property)

transition-duration, how long should the transition last? 

* `transition-duration: 1s;`
* `transition-duration: 0.5s;`
* `transition-duration: 3s, 1s;`

transition-property, what properties should be transitioned? 

* `transition-property: background;`
* `transition-property: opacity;`
* `transition-property: transform;`
* `transition-property: all;`
* `transition-property: color, opacity;`

### Example

```html
<p class="box">BORING</p>
<p class="animated box">ANIMATED</p>

```

```css
.box {
  background: #9b59b6;
  height: 100px;
  width: 100px;
  line-height:100px;
  text-align: center;
  color: white;
  font-size: 17px;
  border-radius: 20px;
}

.animated {
  transition-property: background, border-radius;
  transition-duration: 5s, 1s;
  /*The first duration is for background and the second duration is for border-radius*/
}

.box:hover {
  background: #e74c3c;
  transform-origin: top left;
  transform:scale(2);
  border-radius: 50px;
}
```
## Transition-Timing-Function and Transition-Delay

[MDN transition-timing-function](https://developer.mozilla.org/en-US/docs/Web/CSS/transition-timing-function)
[MDN transition-delay](https://developer.mozilla.org/en-US/docs/Web/CSS/transition-delay)
[Easings functions cheatsheet](http://easings.net/)
[CSS Easing animation tool](https://matthewlein.com/tools/ceaser)
[Cubic-bezier](http://cubic-bezier.com/#.17,.67,.83,.67)

transition-delay, how long of a delay before the transition starts?

* `transition-delay: 4s;`
* `transition-delay: 5ms, 10s;`

transition-timing-function, what's the acceleration curve for the transition?

* `transition-timing-function: ease-in;`
* `transition-timing-function: ease-out;`
* `transition-timing-function: linear;`
* `transition-timing-function: cubic-bezier(0.950, 0.050, 0.795, 0.035);`

### Example

```html
<p class="box">BORING</p>
<p class="animated box">ANIMATED</p>
```

```css
.box {
  background: #9b59b6;
  height: 100px;
  width: 100px;
  line-height:100px;
  text-align: center;
  color: white;
  font-size: 17px;
  border-radius: 20px;
}

.animated{
  transition-property: transform;
  transition-duration: 2s;
  transition-timing-function: cubic-bezier(0.050, 0.005, 0.000, 0.870); 
}

.box:hover {
  transform: translateX(300px);
  background-color: teal;
}
```

## Transition shorthand

[MDN transition](https://developer.mozilla.org/en-US/docs/Web/CSS/transition)

`transition: background 1.5s ease-in 1s;`
* background: transition-property
* 1.5s: transition-duration
* ease-in: transition-timing-function
* 1s: transition-delay

Adding multiple transition for different properties, 

`transition: background 1.5s ease-in 1s, 
              background-color 0.5s linear;`

### Example 

```html
<p class="box">BORING</p>
<p class="animated box">ANIMATED</p>
```

```css
.box {
  background: #9b59b6;
  height: 100px;
  width: 100px;
  line-height:100px;
  text-align: center;
  color: white;
  font-size: 17px;
  border-radius: 20px;
}

.animated{
  transition: transform 2s ease-out 1s, background-color 0.5s linear;
}

.box:hover {
  transform: translateX(300px);
  background-color: teal;
}
```

## CSS Animation Performance

[High performance animations](https://www.html5rocks.com/en/tutorials/speed/high-performance-animations/)

* What can be transitioned?
 very long list!!!
* What should be transitioned? What performs best? Try to stick to these for performance.
 * `transform: translate();`
 * `transform: scale();`
 * `transform: rotate();`
 *  `opacity`
  
## Example project - Building an animated gallery

```html
<h1>An Image Gallery</h1>

<div class="container">
  <div class="item red">
    <img src="https://preview.ibb.co/gQbzQ5/colt_steele_firemarshall.jpg"/>
    <i class="fa fa-camera"></i>
  </div>

  <div class="item blue">
    <img src="http:i.imgur.com/AhCfhrF.jpg"/>
    <i class="fa fa-paw"></i>
  </div>

  <div class="item green">
    <img src="http://preview.ibb.co/kd9Esk/colt_steele_smugglerscave.jpg"/>
    <i class="fa fa-cloud"></i>
  </div>
</div>
```

```css
@import url(https://maxcdn.bootstrapcdn.com/font-awesome/4.7.0/css/font-awesome.min.css);
@import url('https://fonts.googleapis.com/css?family=Raleway:200');

h1 {
  text-align: center;
  font-family: Raleway;
  color: #34495e;
}
.container {
  display: flex;
  justify-content: center;
}

div.item {
  position: relative;
  float: left;
  overflow: hidden;
  margin: 10px 1%;
  min-width: 220px;
  max-width: 310px;
  width: 100%;
  background: #000000;
  text-align: center;
  box-shadow: 0 0 5px rgba(0, 0, 0, 0.15);
}

div.item * {
  box-sizing: border-box;
}

div.item img {
  max-width: 100%;
  vertical-align: top;
  height: 210px;
}

div.item i {
  position: absolute;
  top: 50%;
  left: 50%;
  border-radius: 50%;
  font-size: 34px;
  color: #000000;
  width: 60px;
  height: 60px;
  line-height: 60px;
  background: #ffffff;
}

div.item a {
  left: 0;
  right: 0;
  top: 0;
  bottom: 0;
  position: absolute;
}

div.item.blue {
  background-color: #34495e;
}
div.item.blue i {
  color: #34495e;
}
div.item.red {
  background-color: #e74c3c;
}
div.item.red i {
  color: #e74c3c;
}

div.item.green {
  background-color: #16a085;
}
div.item.green i {
  color: #16a085;
}

div.item:hover img {
  opacity: 0.3;
  filter: grayscale(100%);
}

/*Apply the transition to all the elements inside div with classname .item */
div.item * {
  transition: all .35s ease-in-out;
}

div.item i {
  /*Initial translating to the middle*/
  transform: translate(-50%, -50%) scale(0);
  /*This will effect the icon when we stop hovering, how it leaves the screen*/
  transition: transform 300ms 0ms cubic-bezier(0.6, -0.28, 0.735, 0.045);
}

div.item:hover i {
  /*translating the image to the middle, because of the transform property, every previous transform targeting 
    this element will be overridden */
  transform: translate(-50%, -50%) scale(1);
  /*This only impacts when we hover, not when we leave*/
  transition: transform 300ms 100ms cubic-bezier(0.175, 0.885, 0.32, 1.275);
}
```

_NOTE: Having transitions happen too fast or too slow can have negative effects on the UX. A tiny delay however feels more natural._
