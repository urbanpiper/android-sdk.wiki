There are two types of login

1. Phone number based login
2. Social login

## Phone number based login

A user can login to the app using a registered phone number and password

**Params**

| Params | Description |
|--------| ----- |
| phone | Phone number of the user|
| password | Password of the user |

```kotlin
upClient.login(phone: String, password: String): Observable<AuthSuccessResponse> 
```

## Social Login

Urban piper system currently supports social login via - Facebook and google

The setup for social login providers are out of scope of this document, but here are some links that might be useful,
- https://developers.google.com/identity/sign-in/android/start-integrating
- https://developers.facebook.com/docs/facebook-login/android/

After successful login with social auth provider with either Facebook or google. Login should be verified by calling the method below,

**Params**

| Params | Description |
| -------- | ----- |
| email  | Email of the user |
| provider | which auth provider was used (Eg. Google or Facebook) |
| accessToken | Token from the auth provider |

```kotlin
upClient.socialLogin(email: String, provider: String, accessToken: String): Observable<SocialAuthResponse> 
```

This method returns an object of type ```SocialAuthResponse```. ``` SocialAuthResponse ``` has a fields called ```success``` and ```message```.
* If ```success``` = ```true``` then the user is successfully logged in. 
* If ```success``` = ```false``` and the field ```message``` = ```phone_number_required``` the user has to go through the social registration flow.

Jump to [Social Registration Flow](https://github.com/urbanpiper/android-sdk/wiki/Registering-a-new-user) to understand the steps required to register social login.