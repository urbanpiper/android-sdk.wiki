## How to get the Catalogue

The UrbanPiper system has two types of catalogues a generic catalogue and a store catalogue for each store.

The store catalogue is unique to each store as the data such as categories, items, item prices, item stock etc. vary on a store by store basis.

To retrieve the store catalogue, the [nearest store](https://github.com/urbanpiper/android-sdk/wiki/how-to-get-a-store) should be found. This method returns a `StoreResponse` which has a `Store` object as a field. This store object contains the field `Store.bizLocationId` which should be passed in the param `locationId` of the catalogue methods.

The generic catalogue can be retrieved by passing `-1` in the param `locationId` of the catalogue methods. 

> Note: A generic catalogue item should not be added to the cart.<br>
> <br>
> The generic catalogue should only be displayed when there are no stores near by to the user or if the app does not have the users location due location services being disabled or because of failure in retrieving the users location.

### Get Categories

Retrieving the categories that are configured in the UrbanPiper system.
This method returns the list of active categories and items of items from which an order can be placed.

```kotlin
getCategories(locationId: Int): Observable<CategoriesResponse>
```

### Get Category Items

This endpoint returns the list of active items belonging to a particular category that are configured in the Urban Piper system.

```kotlin
getCategoryItems(categoryId: Int, locationId: String, offset: Int, limit: Int): Observable<CategoryItemResponse>
```

### Get filter and sort options

UrbanPiper SDK supports filter and sort on each category, the supported filter and sort options for a given category can be retrieved from the UrbanPiper system using the method below,

```kotlin
getFilterAndSortOptions(categoryId: Int ) : Observable<FilterAndSortOptionsResponse>
```

