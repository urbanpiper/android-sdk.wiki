## Catalogue

List of methods for retrieving items for placing orders.

### Methods

`.getCategories(locationId: Int, callback: Callback<CategoriesResponse>): CancellableTask`

`.getCategoryItems(categoryId: Int, locationId: String, offset: Int, limit: Int, callback: Callback<CategoryItemResponse>): CancellableTask`

`.getFilterAndSortOptions(categoryId: Int, callback: Callback<FilterAndSortOptionsResponse>) : CancellableTask`

`.getFilteredItems(categoryId: Int, locationId: String, filterBy: String, offset: Int, limit: Int, callback: Callback<CategoryItemResponse>): CancellableTask`

`.getSortedItems(categoryId: Int, locationId: String, sortBy: String, offset: Int, limit: Int, callback: Callback<CategoryItemResponse>): CancellableTask`

`.getRecommendedItems(locationId: Int, callback: Callback<RecommendedItemResponse>): CancellableTask`

`.getRelatedItems(itemId: String, locationId: Int, callback: Callback<RecommendedItemResponse>): CancellableTask`

`.getItemDetails(itemId: Int, locationId: Int, callback: Callback<ItemDetailsResponse>): CancellableTask`

`.searchItems(query: String, locationId: Int, callback: Callback<CategorySearchResponse>): CancellableTask`
