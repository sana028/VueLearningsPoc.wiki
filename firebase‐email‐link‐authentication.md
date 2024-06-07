To implement email link authentication in a Vue.js application after set up the firebase:

we need to Enable Email Link (passwordless sign-in) under the Email/Password provide in firebase sign-in method tab.

after enabling we can implement the email-link authentication.

we have three in-built functions to implement the email link authentication

1. **sendSignInLinkToEmail** : 
      The sign-in operation has to always be completed in the app unlike other out of band email actions (password reset and email verifications). This is because, at the end of the flow, the user is expected to be signed in and their Auth state persisted within the app.
      we need to provide email verification url to this method it will add in sign-in email link 


### `const signIn = async () => {`
###   `const actionCodeOptions = {`
###     `url: import.meta.env.VITE_WEBSITE_PATH + '/verify-email',`
###     `handleCodeInApp: true,`
###   `}`
###   `v$.value.$touch();`
###   `if (!v$.value.$invalid) {`
###     `console.log('hello');`
###     `try {`
###       `await sendSignInLinkToEmail(auth, emailAddress.value, actionCodeOptions);`
###       `store.userEmail = emailAddress.value;`
###       `localStorage.setItem('email', emailAddress.value)`
###       `alert('Sign-in link sent! to your email')`

###     `} catch (error) {`
###       `console.error(error);`
###     `}`
###   `}`