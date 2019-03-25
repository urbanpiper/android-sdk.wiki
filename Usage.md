# Usage

### Usage

All the methods are available through ```UPClient``` object after init.

Each method can be called in two different ways,

**Case 1** 

In this case, the result from the network request is returned as a `Callback<T>`, the `Callback<T>` is passed into the method as a param. This method returns a `CancellableTask` using which the task can be cancelled by calling ```cancellableTask.cancel()```. 

```Callback<T>``` where `T` is the type of response returned, it is a custom callback class in the SDK that is used to return the result of the network request. 

Eg in kotlin: 

```kotlin
 val cancellableTask = upClient.getBanners(object : Callback<BannerResponse>{
            override fun success(response: BannerResponse) {

            }

            override fun failure(upClientError: UpClientError) {

            }
        })

// Note - This method can be called to cancel the network request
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

// This method cancels the network request
cancellableTask.cancel();
```

**Case 2**

This result is returned as an RXJava observable through which the result of the network response can be observed.

Eg in kotlin: 

```kotlin
upClient.getBanners()
       .observeOn(AndroidSchedulers.mainThread())
       .subscribeOn(Schedulers.io())
       .subscribe(object: Observer<BannerResponse> {
           override fun onComplete() {

           }

           override fun onSubscribe(d: Disposable) {

           }

           override fun onNext(t: BannerResponse) {

           }

           override fun onError(e: Throwable) {

           }
        })
```

Eg in java:


```java
Observable<BannerResponse> observable = upClient.getBanners();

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

_**NOTE - Going forward in this doc, all examples will be written in kotlin with its RXJava implementation.**_