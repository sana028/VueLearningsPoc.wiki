 In Vue we have  different options which are  available to us on the Vue instance when using the Options API.

   1.data
   2.props
   3.methods
   4.watch
   5.computed properties.
   6.emits
   7.expose.

### data :
  The data option is a function that returns an object with all the data properties inside.

The object returned by the data function can be accessed with this.$data, and a specific data property 'count' can be accessed with this.$data.count, or simply this.count.

  ex: `export default {`
          `data(){`
              `return{`
                   `message:'hello'`
                `}`
            `}`
        `}`

### props :

  using props we can define those props which are sending from parent to child component. 

