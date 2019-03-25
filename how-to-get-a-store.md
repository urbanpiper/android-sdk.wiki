## Get the nearest store

In hyper-local commerce, the catalogue can change with the store. Therefore, it is imperative to associate a user with a store. 

For associating the nearest store, the lat/long of the user's desired delivery location need to be passed on to the following method:

> Note: When the nearest store is retrieved, the categories, category items and the cart associated with the previous store must be discarded, because the categories and category items might differ on a store by store basis.

**Params**

| Params | Description |
|--------| ----- |
| lat | Latitude of the user's location |
| lng | Longitude of the user's location |


```kotlin
upClient.getNearestStore(lat: Double, lng: Double)
```