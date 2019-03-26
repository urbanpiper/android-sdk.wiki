## Cart Primary methods

There can be two scenarios when you add a new item to the cart: <br>
* **Scenario 1:** Item doesn't have any options <br>
* **Scenario 2:** Item has options 

Both the above scenarios will have different ways to create a `CartItem`. Once you have a `CartItem`, it can be added to the cart. However, before we jump on that, let's understand how to identify if the item has option. 

From the `getCategoryItems` ([Refer this](https://github.com/urbanpiper/android-sdk/wiki/how-to-get-the-catalogue#get-category-items)) you'll get list of items. Each item, will have an array variable `optionGroup`. If the `optionGroup` count is:
1. Equal to `0` — this means no options exist 
2. Greater than `0` - this means options exist 

With that understanding, let's see how both these scenarios can be handled: 

### Scenario 1: Item has no options

This is a straight-forward scenario. Here, the cart item can be simply be added to the cart.

**Params**

| Params | Description |
|--------| ----- |
| OrderCategory | The category of the item |
| item | The item to be added to the cart  |

```kotlin
cart.addItem(category: OrderCategory, item: CartItem)
```

### Scenario 2: Item has option

`ItemOptionBuilder` is a helper class that facilitates the addition and removal of `ItemOption` for an item. 
Using the item option builder is a three step process.

#### Step 1: Initialise the ItemOptionBuilder 
`ItemOptionBuilder` can initialised by passing the `CartItem` object. Here is how it can be done: 

```kotlin
val itemOptionBuilder = ItemOptionBuilder(item: CartItem)
```

#### Step 2: Configure the CartItem with ItemOptions
Every time a new option is selected by the user, this method can be called for adding `ItemOptions`

```kotlin
itemOptionBuilder.addOption(optionGroupId: Int, itemOption: OrderItemOption )
``` 

When a user removes previously added option, then this should be called for removing `ItemOption`:

```kotlin
itemOptionBuilder.removeOption(optionGroupId: Int, itemOption: OrderItemOption )
```

#### Step 3: Building the CartItem

Once the user is finished adding options to the `CartItem`. The `build()` method on the `ItemOptionBuilder` returns an instance of `CartItem` with the options added.

```kotlin
val cartItem = itemOptionBuilder.build()
``` 

This item can be added to the cart using the method below,

**Params**

| Params | Description |
|--------| ----- |
| OrderCategory | The category of the item |
| item | The item to be added to the cart  |

```kotlin
cart.addItem(category: OrderCategory, item: CartItem)
```

> Note: If there are any invalid group that don't satisfy the restrictions set for the group, the `build()` method of the `ItemOptionBuilder` throws an error with the first invalid group the builder finds.

## Removing an item from cart

Removes an `CartItem` added to the cart that was previously added

**Params**

| Params | Description |
|--------| ----- |
| OrderCategory | The category of the item |
| item | The item to be added to the cart  |

```kotlin
cart.removeItem(category: OrderCategory, item: CartItem)
```

## Clear cart
Removes all the cart items in the cart.

> Note: This cart should cleared using this method when the store associated with the cart changes to remove the items associated with the previous `store` as items are unique on a store by store basis.

```swift
cart.clearCart()
```




