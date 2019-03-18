Welcome to the android-sdk wiki!

# Android SDK for UP

## Basic Setup

The Urban piper android SDK is written in kotlin and it is fully interoperable in java.

### Add the dependency

This will be written later, as we have not hosted the project anywhere

### Init

The SDK should be init inside the extended application class. 

The **UPClientBuilder** must be used to create an object of the type **UPClient**

The required parameters are
- Biz id 
- API username 
- API key
- Application context
- callback - It returns user info if user is signed in, or it returns an error
- language (Optional - The default language is english)

Example 

Init SDK in kotlin

```kotlin
 upClient = UPClientBuilder()
            .setBizId("76720224")
            .setApiUserName("")
            .setApiKey("")
            .setLanguage("") (Optional - The default language is english)
            .setApplicationContext(this)
            .setCallback(object : Callback<UserBizInfoResponse> {
                override fun success(response: UserBizInfoResponse) {
                    Log.d("callback response", " $response")
                }

                override fun failure(upClientError: UpClientError) {
                    upClientError.getResponseCode()
                    Log.e("", " Failure response  ${upClientError.getResponseCode()}")
                }
            })
            .build()
```

Init SDK in java


```java 
  UPClient client = new UPClientBuilder()
          .setBizId("")
          .setApiKey("")
          .setApiUserName("")
          .setApiKey("")
          .setLanguage("") (Optional - The default language is english)
          .setApplicationContext(context)
          .setCallback(new Callback<UserBizInfoResponse>() {
              @Override
              public void success(UserBizInfoResponse response) {

              }

              @Override
              public void failure(@NotNull UpClientError upClientError) {

              }
          });
```
### Usage

All the methods are available through **UPClient** object after init.
There are two types of each method
1. This method returns an CancellableTask using which the task can be cancelled. 
The result is returned as a callback which is passed in as a param.

Eg: 
```kotlin
 upclient.getBanners(callback): CancellableTask
```
Callback is a custom callback class in the SDK
```kotlin
   
upClient.getBanners(object: Callback<BannerResponse>{
      override fun success(response: BannerResponse) {
         // Returns successful response       
      }

      override fun failure(upClientError: UpClientError) {
         // Returns failure response. The failure response is a custom class in the SDK called UpClientError       
      }
})
    
```

2. This method returns an RXJava observable through which the result of the network response can be observed.

Eg: 
```kotlin
upclient.getBanners(): Observable<BannerResponse>
```

### User

Once the SDK is initialized and if the user is logged in the user info can be accessed by using the method

```kotlin
upclient.getUser()
```

















