To bind class methods to template we can use @ annotation before event.

e.g 
```html
<template>
  <div>
    <button @click="handleAction">Click Here</button>
  </div>
<template>
```
```js
export class MyFirstElement extends AjnaElement {
  constructor () {
    super();
  }

 handleClick (event) {
   alert("Event Handled")
 }
}
```