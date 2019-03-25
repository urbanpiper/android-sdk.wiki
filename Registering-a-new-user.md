# User registration

A user can be registered in two ways: 

* Phone number based registration.
* Social Registration.

## Phone number based registration

A user can be registered with phone number authentication using a `RegistrationBuilder` which is provided with the SDK.	
The registration builder can be retrieved from the SDK using the method below,	

```kotlin	
val registrationBuilder = upClient.getRegistrationBuilder()	
```	

Registering a new user with Phone number based authentication is a two step process,	
1. Initiate User registration
2. Verify the account 

#### Step 1: Initiate User registration
A new user can be created by calling the method `createUser(...)` method from the `RegistrationBuilder. It automatically sends an OTP for verification via SMS/EMAIL. A new user can be created by calling the method below,

**Params**	

 | Params | Description |	
|--------| ----- |	
| phone | Phone number of the user |	
| email | Email of the user |	
| password | password set by the user |	
| name | name of the user |	

 ```kotlin	
val observable = registrationBuilder.createUser(phone: String, email: String, password: String, name: String): Observable<RegistrationResponse> 	
``` 

#### Step 2: Verify the account 
Using the `OTP` received in the previous step, `verifyOTP(...)` method in the `RegistrationBuilder` should be called

**Params**	

| Params | Description |	
|--------| ----- |	
| phone | Phone number of the user |	
| name | name of the user |	
| otp | OTP received by the user |	

 ```kotlin	
regBuilder.verifyOTP(phone: String, name: String, otp: String): Observable<RegistrationResponse>	
```
> Note: Once a user's `OTP` has been verified successfully the user can be logged into the system by using the [login](https://github.com/urbanpiper/android-sdk/wiki/Login-an-existing-User#phone-number-based-login) method.

## Social Registration

> Note: The Social User Registration should only the initiated when the `success` variable in the [social login](https://github.com/urbanpiper/android-sdk/wiki/Login-an-existing-User#social-login) response is `false` and the `message` variable of the response is `phone_number_required`.

A User can be registered with a social login provider, using the `SocialRegBuilder`. 

An instance of `SocialRegBuilder` can be accessed by calling the following method:

```kotlin	
val socialRegBuilder = upClient.getSocialRegBuilder()	
```

Registering a social user starts with a call to verify if the phone number is registered. 

**Params**	

| Params | Description |	
|--------| ----- |
| email | The user's email id from the social login provider |
| phone | Phone number of the user prefixed with the user's country code |
| provider | The social login method selected by the user (Google or Facebook) |

```kotlin	
socialRegBuilder.verifyPhone(	
        email: String, phone: String, provider: String, accessToken: String	
): Observable<SocialAuthResponse>
```

The verifyPhone api returns an 'SocialAuthResponse' object if the response was successful, the object contains the 'message' variable.

Based on the value of the message variable the social user registration can have two cases. 

#### Case 1: `message` is `new_registration_required`

In this case the user has to be registered and the OTP sent to the user has to be verified.

The new social login user can be registered using the method `createSocialUser(...)` from the 
`SocialRegBuilder`. This method automatically sends an OTP to phone number passed in. 

**Params**	

| Params | Description |	
|--------| ----- |
| phone | Phone number of the user prefixed with the user's country code |
| email | The user's email id from the social login provider |
| password | The password set by the user |
| name | The user's name from the social login provider |

```kotlin	
val observable = socialRegBuilder.createSocialUser(	
        phone: String, email: String, password: String, name: String	
): Observable<RegistrationResponse> 	
```

The user must be verified for a successful registration. The `OTP` sent to the user in the previous step can be verified by calling the `verifyRegOTP(...)` from the `SocialRegBuilder` as shown below,

**Params**	

| Params | Description |	
|--------| ----- |
| phone | Phone number of the user prefixed with the user's country code |
| email | The user's email id from the social login provider |
| password | The password set by the user |
| name | The user's name from the social login provider |


```kotlin	
socialRegBuilder.verifyRegOTP(phone: String, name: String, otp: String): Observable<RegistrationResponse>	
```
#### Case 2: Message is something other than 

In this case the user is already registered and only OTP verification is required. The `OTP` would have already been sent in the `verifyPhone(...)` method call. In this case the method `verifySocialOTP(...)`#  should be called from the `SocialRegBuilder`

| Params | Description |	
|--------| ----- |
| email | The user's email id from the social login provider |
| provider | The social login method selected by the user (Google or Facebook) |
| accessToken |	Token from the auth provider |
| phone | Phone number of the user prefixed with the user's country code |
| otp | OTP received by the user |

```kotlin	
socialRegBuilder.verifySocialOTP(	
     email: String, provider: String, accessToken: String, action: String, phone: String, otp: String	
): Observable<SocialAuthResponse>	
```

In case, the user hasn't received the OTP, another OTP can be sent using the `resendSocialOtp(...)` method from the `SocialRegBuilder` as shown below.

| Params | Description |	
|--------| ----- |
| email | The user's email id from the social login provider |
| phone | Phone number of the user prefixed with the user's country code |
| provider | The social login method selected by the user (Google or Facebook) |
| accessToken |	Token from the auth provider |

```kotlin	
socialRegBuilder.resendSocialOtp(	
     email: String, phone: String, provider: String, accessToken: String	
): Observable<SocialAuthResponse>	
```

> Note: Once a user has successfully verified the otp the [social user login](https://github.com/urbanpiper/android-sdk/wiki/Login-an-existing-User#social-login) method should called to login the user.




















