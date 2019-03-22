# Installation

Add the dependency

*** This will be written later, as we have not hosted the project anywhere.

# Initialization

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

_**From here on all examples will be written in kotlin with its RXJava implementation.**_

### Usage

All the methods are available through ```UPClient``` object after init.

Each method can be called in two different ways,

**Case 1** 

The result is returned as a `Callback<T>` which is passed in as a param. The `Callback<T>` is always passed in as the last param.  This method returns a `CancellableTask` using which the task can be cancelled by calling ```cancellableTask.cancel()```. 

```Callback<T>``` is a custom callback class in the SDK that is used to return the result of the network request.

Eg in kotlin: 


```kotlin
val cancellableTask = MyApp().getBanners(object: Callback<BannerResponse> {

            override fun success(response: BannerResponse) {
                val banners: BannerResponse = response

                if (!banners.images.isNullOrEmpty()) {
                    for (i in 0 until banners.images.size) {
                        Log.d("Success ", "Banner Name ${banners.images[0].image}")
                        text.text = "Banner Name ${banners.images[0].image}"
                    }
                }
            }

            override fun failure(upClientError: UpClientError) {
                upClientError.getErrorType()
            }
        })

// This method can be called to cancel the network request
cancellableTask.cancel()
```

Eg in java 

```java
CancellableTask cancellableTask = ((MyApp) getApplication())
         .getBanners(new Callback<BannerResponse>() {
               @Override
               public void success(BannerResponse response) {

               }

               @Override
               public void failure(@NotNull UpClientError upClientError) {

                    }
               });

// This method can be called to cancel the network request
cancellableTask.cancel();

```

**Case 2**

This result is returned as an RXJava observable through which the result of the network response can be observed.

Eg in kotlin: 

```kotlin
val compositeDisposable: CompositeDisposable = CompositeDisposable()
        
compositeDisposable.add(
      MyApp().getBanners()
             .observeOn(AndroidSchedulers.mainThread())
             .subscribeOn(Schedulers.io())
             .subscribe({ success ->

             }, { error ->

             })
)
```

Eg in java:


```java
Observable<BannerResponse> observable = ((MyApp) getApplication()).getBanners();

observable.observeOn(AndroidSchedulers.mainThread())
          .subscribeOn(Schedulers.io())
          .subscribe(new Observer<BannerResponse>() {
              @Override
              public void onSubscribe(Disposable d) {

              }

              @Override
              public void onNext(BannerResponse bannerResponse) {

              }

              @Override
              public void onError(Throwable e) {

              }

              @Override
              public void onComplete() {

               }
           });

```




















