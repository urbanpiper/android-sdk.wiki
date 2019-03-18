# User

To make authentication easier builders are provided, ```RegistrationBuilder``` for phone authentication
, ```SocialRegBuilder``` for social authentication and ```ResetPasswordBuilder``` to reset password

There are two types of authentication
- Phone Authentication 
- Social Authentication
 
## Phone Authentication

### Login
There is no need to use a builder to perform login, the method below can be used

```kotlin
upClient.login(phone: String, password: String): Observable<AuthSuccessResponse> 
```

### Get User
Add this

### Sign Up

The RegistrationBuilder can be used for Sign Up.

The RegistrationBuilder is available through the upClient object after init by calling the method.
It returns an instance of the RegistrationBuilder.

```kotlin
upClient.getRegistrationBuilder()
```

Sign up is a multi step process

1. Create a new user 
2. Verify OTP

The methods below can be accessed from the RegistrationBuilder

**Step 1** - A new user can be created by calling the method below, it creates a new user and it automatically sends an OTP for verification via SMS/EMAIL. 

```kotlin
regBuilder.createUser(phone: String, email: String, password: String, name: String): Observable<RegistrationResponse> 
``` 

**Step 2** - The OTP must be sent back to the UP server to validate the user.

```kotlin
regBuilder.verifyOTP(phone: String, name: String, pin: String): Observable<RegistrationResponse>
```

If the user does not receive the OTP for some reason, the OTP can be sent to the user again. Keep in mind you should wait at least 60 seconds before attempting to resend the OTP.

```kotlin
regBuilder.resendOTP(phone: String): Observable<RegistrationResponse>
```

## Social Authentication

The developer key's for Facebook and Google must be configured separately and it is out of scope of this doc.

The SocialRegBuilder can be used to preform social login 

The SocialRegBuilder is available through the upClient object after init by calling the method.
It returns an instance of the SocialRegBuilder
```kotlin
upClient.getSocialRegBuilder()
```

If the user has already finished signed up before, This method can be used for login

```kotlin
socialRegBuilder.socialLogin(email: String, provider: String, accessToken: String): Observable<SocialAuthResponse> 
```

### Social Registration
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
The ResetPasswordBuilder can be used to reset password

The ResetPasswordBuilder is available through the upClient object after init by calling the method.
It returns an instance of the ResetPasswordBuilder.

```kotlin
upClient.getResetPasswordBuilder()
```

Password may need to be reset because the user has forgotten the password

Reset password is a two step process
1. Make a request to send the reset password token
2. Verify the token sent via SMS/Email and update the password

**Step 1** - The reset password token(code) can be sent to user by calling the method below

```kotlin
resetPasswordBuilder.getResetPasswordToken(phone: String): Observable<GenericResponse>
```

**Step 2** - The token from the user and the new password should be sent with the below method. The server requires that the same password should be sent twice so it can be verified.

```kotlin
resetPasswordBuilder.resetPassword(phone: String, newPassword: String, confirmPassword: String, token: String): Observable<GenericResponse> 
```




