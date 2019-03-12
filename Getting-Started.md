Welcome to the android-sdk wiki!

# Android SDK for UP

## Basic Setup

The Urban piper android SDK is written in kotlin and it is fully interoperable in java.

### Add the dependency

This will be written later, as we have not hosted the project anywhere

### Init

The SDK should be init inside the extended application class. 

The **UPClientBuilder** must be used to create an object of the type **UPClient**

Example 

Init SDK in kotlin

```
val upClient: UPClient = UPClientBuilder()
.setBizId("Replace with your biz id")
.setApiUserName("Replace with your api username")
.setApiKey("Replace with your api key")
.setLanguage("Replace with your language")
.build()
```

Init SDK in java


``` 
UPClient upClient = new UPClientBuilder()
.setBizId("76720224")
.setApiUserName("biz_adm_clients_yjXwAgQzHqYM")
.setApiKey("5ee66ab0ec691963ebe2e9485ae0fdfe232d8fa8")
.setLanguage("en")
.build()
```

The api also returns a callback, which will be filled in later










