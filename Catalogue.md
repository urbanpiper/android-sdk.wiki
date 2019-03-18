## Catalogue

This returns a list of active categories and items from a store from which an order can be placed. 

### Get Categories

This method returns the list of active categories and items of items from which an order can be placed.

```kotlin
getCategories(locationId: Int): Observable<CategoriesResponse>
```

### Get Category Items

This endpoint returns the list of active items belonging to a particular category.

```kotlin
getCategoryItems(categoryId: Int, locationId: String, offset: Int, limit: Int): Observable<CategoryItemResponse>
```

### Get Item details

This method returns detailed information for a particular ordering item

```kotlin
getItemDetails(itemId: Int, locationId: Int): Observable<ItemDetailsResponse>
```

### Search items

This method handles requests made for searching items in the current inventory.
```kotlin
searchItems(query: String, locationId: Int): Observable<CategorySearchResponse>
```

### Get Recommended Items

returns a list of active recommended items which are sent based on the location id (based on the store)

```kotlin
getRecommendedItems(locationId: Int): Observable<RecommendedItemResponse>
```

### Get filter and sort options

This endpoint handles requests to get available filter and sort options for a category.

```kotlin
getFilterAndSortOptions(categoryId: Int ) : Observable<FilterAndSortOptionsResponse>
```

### Get Filtered Items

returns a list of active items filtered based on the filters passed

```kotlin
getFilteredItems(categoryId: Int, locationId: String, filterBy: String, offset: Int, limit: Int): Observable<CategoryItemResponse>
``` 

### Get Sorted Items

returns a list of active items sorted based on the sort option passed

```kotlin
getSortedItems(categoryId: Int, locationId: String, sortBy: String, offset: Int, limit: Int): Observable<CategoryItemResponse>
```

### Get Recommended Items

returns a list of active recommended items which are sent based on the location id (based on the store)

```kotlin
getRecommendedItems(locationId: Int): Observable<RecommendedItemResponse>
```

### Get related Items
returns a list of items which are sent based on the location id and other items
Multiple item id's can be passed as comma separated values Eg( id1,id2,id3 )

```kotlin
getRelatedItems(itemId: String, locationId: Int): Observable<RecommendedItemResponse>
```