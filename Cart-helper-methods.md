## Cart helper methods

## Get total item count in the cart
Returns the total quantity of items added to the cart(e.g. if cart contains one cart item with a quantity of `3`, then this method returns the `3`).

```kotlin
cart.getTotalCount()
```

## Get cart items
Returns a list of all the items added to the cart

```kotlin
cart.getAllCartItems()
```

## Get individual item count for an item
Returns the item count in the cart without factoring in the variants.

If an item has 3 different variants and each of the 3 variants are added to the cart with a quantities of 3, 2, 1, the cart will contain 3 items, in this case, this method returns the item count in the cart as 6 without factoring in the variants.

```kotlin
cart.getItemCountForId(itemId: Int)
```

## Get cart value
Returns the total value of the cart items including the options added

```kotlin
cart.getCartValue()
```