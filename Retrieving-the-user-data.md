## Retrieving the user data for a logged-in user

If the user is logged in, the user details can be retrieved from the SDK by calling the method.

Note - This will return `null` if the user is logged out.

``` val user: User = upClient.getUser()```