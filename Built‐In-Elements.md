In vue js we have three built in elements which are used for specific tasks they are
     1. `<component>`
     2. `<slot>`
     3. `<template>`


### <component>
    component element used to create a dynamic component using **'is'** attribute this attribute will bind the component name to component element and it will render the component as a html template or vue component.

   1. using **is** attribute with v-bind and adding component name to **is** will render the component as html template
      ex: you need to render two components based on a condition any one component want be active like those type of scenarios you can use the` component` 
      element.
   2. we can render Vue component also in component element using** is** attribute for this you need to give as 
      ` <component is="vue:component-name"></component>`

### Note: The v-model directive does not work with native HTML form input tags (such as <input> or <option>) created with the <component> element.