There are four major use cases for User and Authentication

* [Login an existing User](https://github.com/urbanpiper/android-sdk/wiki/Login-an-existing-User)
* [Reset password for an existing User](https://github.com/urbanpiper/android-sdk/wiki/Reset-Password-for-an-exisiting-user)
* [Registering a new User](https://github.com/urbanpiper/android-sdk/wiki/Registering-a-new-user)
* [Retrieving the user data for a logged-in user](https://github.com/urbanpiper/android-sdk/wiki/Retrieving-the-user-data)

# User

There are two types of authentication

1. Phone Authentication
2. Social Authentication
 
## Phone Authentication

### Login

To login the user, use the method below,

**Params**

| Params | Description |
|--------| ----- |
| phone | Phone number of the user|
| password | Password of the user |


```kotlin
upClient.login(phone: String, password: String): Observable<AuthSuccessResponse> 
```

### Get User
If the user is logged in, the user details can be retrieved from the SDK by calling the method.

Note - This will return null if the user is logged out.

``` upClient.getUser()```

### Sign Up

Signing up a new user is a two step process,

1. Create a new user 
2. Verify OTP

To make the process of sign up easier, a registration builder is provided with the SDK.

The registration builder can be retrieved from the SDK using the method below,

```kotlin
upClient.getRegistrationBuilder()
```

The methods below can be accessed from the RegistrationBuilder

**Step 1** 

A new user can be created by calling the method `createUser(...)` from the `RegistrationBuilder`. It automatically sends an OTP for verification via SMS/EMAIL.

**Params**

| Params | Description |
|--------| ----- |
| phone | Phone number of the user |
| email | Email of the user |
| password | password set by the user |
| name | name of the user |

```kotlin
regBuilder.createUser(phone: String, email: String, password: String, name: String): Observable<RegistrationResponse> 
``` 

**Step 2** 

The user must be validated by sending the OTP using the `verifyOTP(...)` method in the `RegistrationBuilder`. 

**Params**

| Params | Description |
|--------| ----- |
| phone | Phone number of the user |
| name | name of the user |
| otp | OTP received by the user |

```kotlin
regBuilder.verifyOTP(phone: String, name: String, otp: String): Observable<RegistrationResponse>
```

**Resend OTP** 

If the user does not receive the OTP for some reason, the OTP can be resent to the user. 
NOTE - Please wait at least 60 seconds before attempting to resend the OTP.

**Params**

| Params | Description |
|--------| ----- |
| phone | Phone number of the user |


```kotlin
regBuilder.resendOTP(phone: String): Observable<RegistrationResponse>
```

## Social Authentication

The Facebook APP ID and Google OAuth Client Id must be configured separately and it is out of scope of this doc.


### Social Login

After successful login with external authentication platform like facebook or google. Login should be verified by calling the method below,


| Params | Description |
|--------| ----- |
| email  | Email of the user |
| provider | which auth provider was used (Eg. Google or Facebook) |
| accessToken | Token from the auth provider |

```kotlin
upClient.socialLogin(email: String, provider: String, accessToken: String): Observable<SocialAuthResponse> 
```

### Social Registration


To make the process of sign up easier, a ```SocialRegBuilder``` is provided with the SDK.

The registration builder can be retrieved from the SDK using the method below,

```kotlin
upClient.getSocialRegBuilder()
```

Social registration can be performed using social reg builder.
Registering a social user starts with a call to verifyPhone number.

```kotlin
socialRegBuilder.verifyPhone(
        email: String, phone: String, provider: String, accessToken: String
): Observable<SocialAuthResponse>
```

Based on the result of the verifyPhone api call the social user registration varies in two way.

The verifyPhone api returns an 'SocialAuthResponse' object, the object contains the 'message' variable

**Case 1** - In the Case where the message variable is ```new_registration_required``` the user has to be registered to the business by calling the method 'createSocialUser' and the methods 'verifyRegOTP' and 'resendRegOTP' should be used to used to verify the account and resend the otp.

Creating a social user sends an OTP to the user through SMS/Email
```kotlin
socialRegBuilder.createSocialUser(
        phone: String, email: String, password: String, name: String
    ): Observable<RegistrationResponse> 
```

The pin received by the user has to be verified, this is done by calling the method below

```kotlin
socialRegBuilder.verifyRegOTP(phone: String, name: String, pin: String): Observable<RegistrationResponse>
```
If the pin has to be resent to the user the below method can be used. It is recommended that the you wait 60 seconds before trying to resend the OTP

```kotlin
socialRegBuilder.resendRegOTP(phone: String): Observable<RegistrationResponse>
```
**Case 2** - For cases where the message variable is other than 'new_registration_required' the phone number is already present in the system an the user's phone number needs to be verified using the functions verifySocialOTP and to resend a new OTP the function resendSocialOTP should be used.

```kotlin
socialRegBuilder.verifySocialOTP(
     email: String, provider: String, accessToken: String, action: String, phone: String, otp: String
): Observable<SocialAuthResponse>
```

If the pin has to be resent to the user the below method can be used. It is recommended that the you wait 60 seconds before trying to resend the OTP
```kotlin
socialRegBuilder.resendSocialOtp(
     email: String, phone: String, provider: String, accessToken: String
): Observable<SocialAuthResponse>
```
## Reset Password

The password may need to be reset because the user has forgotten the password. 

To make the process of resetting the password easier, a ```ResetPasswordBuilder``` is provided with the SDK.

The ```ResetPasswordBuilder``` can be retrieved from the SDK using the method below,

```kotlin
upClient.getResetPasswordBuilder()
```

Reset password is a two step process

1. Send the password reset OTP to the user via SMS/ Email.
2. Verify the token sent via SMS/ Email and update the password.

**Step 1** - The reset password OTP is sent to user by calling the method below,

| Params | Description |
|--------| ----- |
| phone  | Phone number of the user |

```kotlin
resetPasswordBuilder.sendResetPasswordOTP(phone: String): Observable<GenericResponse> 
```

**Step 2** - The password can be reset with the method below,

| Params | Description |
| -------- | ----- |
| phone | The phone number of the user |  
| newPassword | New password set by the user  |
| confirmPassword | This should be the same as the new password, for server side verification |
| OTP | The otp sent to the user | 

```kotlin
resetPasswordBuilder.resetPassword(phone: String, newPassword: String, confirmPassword: String, otp: String):Observable<GenericResponse>
```




