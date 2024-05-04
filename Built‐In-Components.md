In vue js we have five built in components which are used to 
 `<Transition>` :

    `<Transition>` is a built-in component: this means it is available in any component's template without having to importing it. It is used to apply enter and leave animations on elements or components.
     at enter or leave we can do transition based on conditional render 
*  Conditional rendering via v-if
*  Conditional display via v-show
*  Dynamic components toggling via the <component> special element
* Changing the special key attribute
### ex:
      <Transition>
        <p v-if="exists">hello</p>
    </Transition>


`<Transitiongroup>` :