Welcome to the urban piper android-sdk wiki!

# Android SDK for UP

## Basic Setup

### How it works

The urban piper SDK is built for third party developers to build native android applications for online ordering with the urbanpiper platform.

The Urban piper android SDK is written in Kotlin and it is fully interoperable in java.

### Add the dependency

*** This will be written later, as we have not hosted the project anywhere.

### Initialisation

The SDK should be initialised inside the extended application class. 

The ```UPClientBuilder``` must be used to create an object of the type ```UPClient```

The required parameters are,

```bizId```, `ApiUsername`, `Apikey` can be obtained by contacting the technical team at support@urbanpiper.com

| Params  | Description |
| ------------- | ------------- |
| BizId | Business id of the merchant for whom the app is being built |
| ApiUsername  | API username used internally in the SDK to connect to the backend |
| ApiKey | API key used internally in the SDK to connect to the backend |
| ApplicationContext | Application context from the application class |
| Callback<UserBizInfoResponse> | Callback<T> is a class in the UPSDK used to return network response results. Callback is of type `UserBizInfoResponse`. If the user is logged in it returns the user's info, otherwise it returns an error. |
| Language | This is an optional field. The default language is set the ```en```. Other languages can be configured (eg. ```hi```)    |

#### Example 

#### Init SDK in kotlin

```kotlin
 val upClient = UPClientBuilder()
            .setBizId("76230224")
            .setApiUsername("biz_adm_clients_yj1234QzHqYM")
            .setApiKey("5ee66ab0ec691963ebe2e9485ae0fdfe897d8fa8")
            .setLanguage("en") // Optional - The default language is english
            .setApplicationContext(context)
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



