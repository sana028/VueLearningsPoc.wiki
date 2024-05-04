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
              Provides transition effects for multiple elements or components in a list.it have same events like transition.

`<TransitionGroup> supports the same props, CSS transition classes, and JavaScript hook listeners as <Transition>, with the following differences:
`

`By default, it doesn't render a wrapper element. But you can specify an element to be rendered with the tag prop.
`

`Elements inside are always required to have a unique key attribute.
`

`CSS transition classes will be applied to individual elements in the list, not to the group / container itself.`