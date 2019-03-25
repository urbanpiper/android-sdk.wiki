# Items 

## Item Search
This method can be used to search for items across the catalogue. In UrbanPiper system, items can be searched by item names & searchable-tags (configured in the item details section). 

Here is how the method can be called:

**Params**

| Params | Description |
|--------| ----- |
| query | Keyword by which catalogue should be searched |
| locationId | Pass the `Store.bizLocationId` if the user location has been associated to a store. Pass a `-1` reference to get the generic category items |

```kotlin
val observable = searchItems(query: String, locationId: Int): Observable<CategorySearchResponse>
```

## Item Details
This method can be used to fetch the item description. Here is how the method can be called:

**Params**

| Params | Description |
|--------| ----- |
| itemId | Id of the item |
| locationId | Pass the `Store.bizLocationId` if the user location has been associated to a store. Pass a `-1` reference to get the generic category items |

```kotlin
val observable = getItemDetails(itemId: Int, locationId: Int): Observable<ItemDetailsResponse>
```

## Recommended Items
Recommended items are the items that you want to highlight at the top of your catalogue. Here is how the method can be called:

**Params**

| Params | Description |
|--------| ----- |
| locationId | Pass the `Store.bizLocationId` if the user location has been associated to a store. Pass a `-1` reference to get the generic category items |

```kotlin
val observable = fun getRecommendedItems(locationId: Int): Observable<RecommendedItemResponse>
```

## Related Items
Related items are the items similar to a particular item or items. To fetch all the items similar to a given item, the following method can be called: 

**Params**

| Params | Description |
|--------| ----- |
| itemIds | Id of a single item or Multiple item id's can be passed as comma separated values Eg( id1,id2,id3 ) |
| locationId | Pass the `Store.bizLocationId` if the user location has been associated to a store. Pass a `-1` reference to get the generic category items |

```kotlin
val observable = fun getRelatedItems(itemIds: String, locationId: Int): Observable<RecommendedItemResponse>
```

## Cart Related Items
These are the items that related to the items user has added in the cart. They can be shown in the cart screen for up-selling. Here is how the method can be called:

**Params**

| Params | Description |
|--------| ----- |
| itemIds | Id of a single item or Multiple item id's can be passed as comma separated values Eg( id1,id2,id3 ) |
| locationId | Pass the `Store.bizLocationId` if the user location has been associated to a store. Pass a `-1` reference to get the generic category items |

```kotlin
val observable = fun getCartRelatedItems(itemIds: String, locationId: Int): Observable<RecommendedItemResponse>
```

