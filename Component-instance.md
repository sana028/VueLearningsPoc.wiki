In Vue js, the component instance is a instance or a copy of the component class/ function.

vue have set of objects and methods for the component instance.

objects :
   ###   $attr :
       $attr object used to add fall thorugh data from  the place where component called.
       
### ex:
    <child style="background: 'green' />
     in child component: using $attr
    <li v-bind=$attr />

where the style attribute will be add on li component


