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

### **Step 1** 

The UrbanPiper system checks to see if the user exists in the system. If the user exists an OTP is sent to their number. The reset password OTP is sent to user by calling the method below,

| Params | Description |
|--------| ----- |
| phone  | Phone number of the user |


```kotlin
resetPasswordBuilder.sendResetPasswordOTP(phone: String): Observable<GenericResponse> 
```

### **Step 2** 
Using the `OTP` received from the previous step, the password for the user can be reset by calling the method below, 

| Params | Description |
| -------- | ----- |
| phone | The phone number of the user |  
| newPassword | New password set by the user  |
| confirmPassword | This should be the same as the new password, for server side verification |
| OTP | The otp sent to the user | 


```kotlin
resetPasswordBuilder.resetPassword(phone: String, newPassword: String,confirmPassword: String, otp: String):Observable<GenericResponse>
```