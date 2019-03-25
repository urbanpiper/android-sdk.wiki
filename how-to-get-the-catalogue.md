## How to get the Catalogue

A catalogue is the collection of items in a systematic order. In UrbanPiper system, the catalogue can have: - categories - items (with options & nested options).

Also, it is also possible to: - filter items - search items

## A small caveat
1. **Store-specific catalogue** <br>
In UrbanPiper system, catalogue can vary at the store level. Which means, each store can have its own catalogue (these variations can be as small as stock-availability/pricing/charges or they can be as vast as the whole catalogue). <br>
Therefore, it is critical that before the ordering cycle starts— user get the catalogue of a store that is associated to the location they are looking the order to be delivered. (Check [this](https://github.com/urbanpiper/android-sdk/wiki/how-to-get-a-store) for associating the nearest store) <br><br>
Please note that in this case— while calling the catalogue methods `locationId` (`Store.bizLocationId`) has to be passed in as a param `locationId`.

2. **Generic catalogue** <br> 
As it can be interpreted from the above point that user needs to be associated to a store for starting the order. For that, the user needs to either enter a location/ the app has to pick up his location, and then this location needs to be associated to a store. However, for user-experience sake one might not want to have location selection as a blocker experience. That's why generic catalogue exist. <br> <br>
This is a catalogue that can be show to the user who hasn't selected the delivery location. It is important to note that, items can't be added to the cart from this catalogue (user needs to enter first enter the location to be able to do that). <br><br>
Please note that in this case— while calling the catalogue methods `-1` has to be passed in as a param `locationId`. 

### Get Categories
Catalogue starts with Categories. Inside a catalogue, there can be one of more categories. Each category will be a collection of items. 

> Note: UrbanPiper system also supports sub-categories, for understanding how sub-categories are handled refer this

Here is how category method can be called:

**Params**

| Params | Description |
|--------| ----- |
| locationId | Pass the Store.bizLocationId of the nearest store to the user to get the store specific category items. Pass a `-1` reference to get the generic category items |

```kotlin
val observable = getCategories(locationId: Int): Observable<CategoriesResponse>
```

### Get Category Items

Items are the products in the catalogue that can be ordered. These items can be fetched for any category by passing the category reference (`ItemCategory.id`) & the location Id (`locationId`).

**Params**

| Params | Description |
|--------|-------------|
| categoryId | The `ItemCategory.id` for which the items are to be retrieved |
| locationId | Pass the Store.bizLocationId of the nearest store to the user to get the store specific category items. Pass a `-1` reference to get the generic category items  |
| offset | `Default - 0` The offset from which the items should be returned from |
| limit | `Default - 20` The number of items to be fetched from the next call |

```kotlin
val observable = getCategoryItems(categoryId: Int, locationId: String, offset: Int, limit: Int): Observable<CategoryItemResponse>
```

### Get filter and sort options

UrbanPiper SDK supports filter and sort on each category, the supported filter and sort options for a given category can be retrieved from the UrbanPiper system using the method below,

**Params**

| Params | Description |
|--------| ----- | 
| categoryId  | The `Category.id` for which the filter and sort options are to be retrieved |

```kotlin
val observable = getFilterAndSortOptions(categoryId: Int ) : Observable<FilterAndSortOptionsResponse>
```

