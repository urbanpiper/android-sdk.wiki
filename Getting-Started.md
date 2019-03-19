Welcome to the urban piper android-sdk wiki!

# Android SDK for UP

## Basic Setup

The Urban piper android SDK is written in Kotlin and it is fully interoperable in java.

### How it works

The urban piper SDK is built so that third party developers can build native android applications with the urbanpiper platform

### Add the dependency

This will be written later, as we have not hosted the project anywhere

### Initialisation

The SDK should be initialised inside the extended application class. 

The ```UPClientBuilder``` must be used to create an object of the type ```UPClient```

The required parameters are

| Params  | Description |
| ------------- | ------------- |
| Biz id | Business id of the merchant for whom the app is being built |
| API username  | API username used internally in the SDK to connect to the backend |
| API key | API key used internally in the SDK to connect to the backend |
| Application Context| Application context from the application class |
| Callback | callback of type UserBizInfoResponse    |
| Language | This is an optional field. The default language is set the ```en```. Other languages can be configured (eg. ```hi```)    |

#### Example 

#### Init SDK in kotlin

```kotlin
 upClient = UPClientBuilder()
            .setBizId("76230224")
            .setApiUsername("biz_adm_clients_yj1234QzHqYM")
            .setApiKey("5ee66ab0ec691963ebe2e9485ae0fdfe897d8fa8")
            .setLanguage("en") // Optional - The default language is english
            .setApplicationContext(this)
            .setCallback(object : Callback<UserBizInfoResponse> {
                override fun success(response: UserBizInfoResponse) {
                    Log.d("Myapp", "Success Response " + response.toString())
                }

                override fun failure(upClientError: UpClientError) {
                    upClientError.getResponseCode()
                    Log.e("Myapp", "Failure response " + upClientError.getResponseCode())
                }
            })
            .build()
```

#### Init SDK in java

```java 
  UPClient upClient = new UPClientBuilder()
          .setBizId("76230224")
          .setApiUsername("biz_adm_clients_yj1234QzHqYM")
          .setApiKey("5ee66ab0ec691963ebe2e9485ae0fdfe897d8fa8")
          .setLanguage("en") // Optional - The default language is english
          .setApplicationContext(context)
          .setCallback(new Callback<UserBizInfoResponse>() {
              @Override
              public void success(UserBizInfoResponse response) {
                   Log.d("Myapp", "Success Response " + response.toString())
              }

              @Override
              public void failure(@NotNull UpClientError upClientError) {
                  Log.e("Myapp", "Failure response " + upClientError.getResponseCode())
              }
          });
```
### Usage

All the methods are available through ```UPClient``` object after init.

Each method can be called in two different ways

**Case 1** - The result is returned as a callback which is passed in as a param.
This method returns an CancellableTask using which the task can be cancelled. 
```Callback<T>``` is a custom callback class in the SDK that is used to return the result of the network request

Eg: 

```kotlin
upClient.getBanners(object: Callback<BannerResponse>) {
      override fun success(response: BannerResponse) {
         // Returns successful response       
      }

      override fun failure(upClientError: UpClientError) {
         // Returns failure response. The failure response is a custom class in the SDK called UpClientError       
      }
})  
```

**Case 2** - This method returns an RXJava observable through which the result of the network response can be observed.

Eg: 
```kotlin
upclient.getBanners(): Observable<BannerResponse>
```

_**From here on all examples will be written in kotlin with its RXJava implementation.**_

### User

Once the SDK is initialized and if the user is logged in the user info can be accessed by using the method

```kotlin
upclient.getUser()
```

















