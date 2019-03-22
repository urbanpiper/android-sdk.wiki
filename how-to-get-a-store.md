## Get the nearest store

To get the nearest store, the user's location is required. The following method takes the users location and returns the nearest store if the user is within the deliverable area of that store.

> Note: When the nearest store is retrieved, the categories, category items and the cart associated with the previous store must be discarded, because the categories and category items might differ on a store by store basis.

**Params**

| Params | Description |
|--------| ----- |
| lat | Latitude of the user's location |
| lng | Longitude of the user's location |


```kotlin
upClient.getNearestStore(lat: Double, lng: Double)
```