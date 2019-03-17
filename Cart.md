## Cart

The SDK contains a local implementation of cart that can be used. The cart is maintained as a singleton in the UPSDK

The Cart is available through the upClient object after init by calling the method. It returns an instance of the Cart.

```kotlin
upClient.getCart()
```

The following methods are available

### add item
```kotlin
cart.addItem(category: OrderCategory, item: CartItem) 
```
### remove item
```kotlin
cart.removeItem(category: OrderCategory, item: CartItem)
```
### clear cart
```kotlin
cart.clearCart()
```
### get Total Number of items in the cart
```kotlin
cart.getTotalItemsInCart(cart: TreeMap<OrderCategory, ArrayList<CartItem>>): Int
```
### Get all cart items
```kotlin
cart.getAllCartItems(): ArrayList<CartItem>
```
### get cart value
```kotlin
cart.getCartValue(): Float
```
### Get item count based on the item id
```kotlin
cart.getCartValue(): Float
```
### Get cart Tree map - The is maintained internally as a tree map
```kotlin
cart.getCartTreeMap(): TreeMap<OrderCategory, ArrayList<CartItem>> 
```






