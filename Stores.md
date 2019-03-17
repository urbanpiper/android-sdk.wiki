# Stores

### Get Nearest Store
This method helps determine the nearest store from which an order can be delivered.
It expects the latitude/longitude information of the location to be delivered to.
Along with the store information, this endpoint also returns the biz related information,
which can be cached for later use.

```kotlin
getNearestStore(lat: Double, lng: Double): Observable<StoreReponse>
``` 

### Get all Stores

This method returns all the stores configured for a business.

```kotlin
getAllStores(): Observable<StoreListResponse>
```
