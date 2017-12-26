## Animations with CSS

links to cool articles:  
* [Improve UX with animations](https://medium.com/bridge-collection/improve-the-payment-experience-with-animations-3d1b0a9b810e)

Animations are easy, coming up with animations is the hard part! Conceptualising how things should move is the hard part. Here is where a design background comes in handy. 

## Intro to Pseudo-classes

A CSS pseudo-class is a keyword added to a selector that specifies a special state of the selected element(s). 

Pseudo-classes let you apply a style to an element not only in relation to the content of the document tree, but also in relation to external factors like the history of the navigator (:visited, for example), the status of its content (like :checked on certain form elements), or the position of the mouse (like :hover, which lets you know if the mouse is over an element or not).

```css
selector:pseudo-class {
  property: value;
}

```

[Pseudoclasses](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-classes)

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

### Exercise solution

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

### Building an animated button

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
  box-shadow: 0 6px #efa424;
  border-radius: 20px;
}

.btn:hover {
  box-shadow: 0 4px #efa424;
  top: 2px;
}

.btn:active {
  box-shadow: 0 0 #efa424;
  top: 6px;
}

```







