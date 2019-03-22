## How to get the Catalogue

The UrbanPiper system has two types of catalogues a generic catalogue and a store catalogue for each store.

The store catalogue is unique to each store as the data such as categories, items, item prices, item stock etc. vary on a store by store basis.

To retrieve the store catalogue, the [nearest store](https://github.com/urbanpiper/android-sdk/wiki/how-to-get-a-store) should be found. This method returns a `StoreResponse` which has a `Store` object as a field. This store object contains the field `Store.bizLocationId` which should be passed in the param `locationId` of the catalogue methods.

The generic catalogue can be retrieved by passing an `null` reference in the param `locationId` of the catalogue methods. 

> Note: A generic catalogue item should not be added to the cart.<br>
> <br>
> The generic catalogue should only be displayed when there are no stores near by to the user or if the app does not have the users location due location services being disabled or because of failure in retrieving the users location.

## Categories

Retrieving the categories that are configured in the UrbanPiper system.


```kotlin
upClient.getCategories(locationId: Int)
```

