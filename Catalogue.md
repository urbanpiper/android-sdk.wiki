## Catalogue

List of methods for retrieving items for placing orders.

### Methods

### Get Categories 

`.getCategories(locationId: Int, callback: Callback<CategoriesResponse>): CancellableTask`

#### **_Description_**
This method returns the list of active categories of items from which an order can be placed. Since this method is usually one of the first endpoints to be accessed, the biz related ordering metadata is passed-in along with the categories list. This is done so as to reduce the number of outbound requests required to fetch the basic information for an ordering platform.

NOTE: The biz data returned by this method is identical to that returned by the nearest store endpoint. You can use either of them for caching and referencing.

#### **_Params_**
locationId - The ID for the location for which the items need to be fetched.

#### **_Response_**
CategoryResponse

| Parameter | type | Value |
| -------------| ------- | ------------- |
|biz | object | Biz related metadata. Refer biz object.|
objects | array[category] | List of categories.
id | integer|Unique ID of the category.
name|string|The category name.
description|string|Description of the category.
image|string|URL for fetching the image of the category.
item_count|integer|The number of items available under this category.
combo_count|integer|The number of combo items available under this category.
sort_order|integer|A numerical value to determine the position at which this category should appear in a sorted list. 0 is considered to be the first category to show. The server returns categories sorted as per this order.
slug |string|A unique SEO compliant representation of the category, which can be used in the URL when displaying items belonging to this category.
load_from_web | boolean | Determines whether the content for this category should be fetched from a different URL. Usually this will be set to false. This can be used for an announcements section.
web_url | string | The URL from where the category data needs to be fetched if load_from_web is set to true.
sub_categories | array[category] | A list of sub-categories associated with this category. Each sub-category has a structure similar to the category object itself. 

### Get Category Items
`.getCategoryItems(categoryId: Int, locationId: String, offset: Int, limit: Int, callback: Callback<CategoryItemResponse>): CancellableTask`

#### **_Description_**
This endpoint returns the list of active items belonging to a particular category. This endpoint can find use in scenarios:

When the entire menu for a restaurant is to be displayed.
When the location specific list of items need to be shown for accepting an order.

#### **_Params_**
categoryId - The ID for which the items need to be fetched
locationId - The ID for the location for which the items need to be fetched.

#### **_Response_**
CategoryResponse

| Parameter | type | Value |
| -------------| ------- | ------------- |

### Get Filter and Sort Options
`.getFilterAndSortOptions(categoryId: Int, callback: Callback<FilterAndSortOptionsResponse>) : CancellableTask`

#### **_Description_**

#### **_Params_**

#### **_Response_**

| Parameter | type | Value |
| -------------| ------- | ------------- |

### Get Filtered Items
`.getFilteredItems(categoryId: Int, locationId: String, filterBy: String, offset: Int, limit: Int, callback: Callback<CategoryItemResponse>): CancellableTask`

#### **_Description_**

#### **_Params_**

#### **_Response_**

| Parameter | type | Value |
| -------------| ------- | ------------- |

### Get Sorted Items 
`.getSortedItems(categoryId: Int, locationId: String, sortBy: String, offset: Int, limit: Int, callback: Callback<CategoryItemResponse>): CancellableTask`

#### **_Description_**

#### **_Params_**

#### **_Response_**

| Parameter | type | Value |
| -------------| ------- | ------------- |

### Get Recommended Items
`.getRecommendedItems(locationId: Int, callback: Callback<RecommendedItemResponse>): CancellableTask`

#### **_Description_**

#### **_Params_**

#### **_Response_**

| Parameter | type | Value |
| -------------| ------- | ------------- |

### Get Related Items
`.getRelatedItems(itemId: String, locationId: Int, callback: Callback<RecommendedItemResponse>): CancellableTask`

#### **_Description_**

#### **_Params_**

#### **_Response_**

| Parameter | type | Value |
| -------------| ------- | ------------- |

### Get item Details
`.getItemDetails(itemId: Int, locationId: Int, callback: Callback<ItemDetailsResponse>): CancellableTask`

#### **_Description_**

#### **_Params_**

#### **_Response_**

| Parameter | type | Value |
| -------------| ------- | ------------- |

### Search items
`.searchItems(query: String, locationId: Int, callback: Callback<CategorySearchResponse>): CancellableTask`

#### **_Description_**

#### **_Params_**

#### **_Response_**

| Parameter | type | Value |
| -------------| ------- | ------------- |
