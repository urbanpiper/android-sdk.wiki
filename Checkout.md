## Checkout Workflow

Checkout workflow represents a standard checkout procedure in UrbanPiper system. It is a state-based workflow that defines the sequence of steps & transactions that a user can go through when creating a new order. 

The SDK provides something called a `CheckoutBuilder` that will help in managing these states & workflow. However, before we jump on to the technical details of each state, let's first understand the logical flow through this diagram: 

![](https://user-images.githubusercontent.com/19944703/58422773-14eaa700-80b1-11e9-9b55-beacb8ced937.png)

Two important pointers: 
- When a previous state is changed, then all the states following that become invalid. For example, if the user is at `Initiate Payment` state, but the user changes the cart — then the cart has to be validated again and all the following states (`Validate Coupon` & `Initiate Payment`) are invalid. 
- If the current state is changed, then that state itself needs to be updated. For example, if the user changes the coupon and applies a new coupon — then `Validate Coupon` state needs to be refreshed. 

# Checkout States

As explained in the introduction of Checkout Workflow, UrbanPiper SDK provides `CheckoutBuilder` to facilitate state management and checkout workflow. Here is how you can get an instance of `CheckoutBuilder`:

```kotlin
upClient.getCheckOutBuilder()
```
Now that you have the instance of `CheckoutBuilder` let's get into the details of each state: 

### Validating cart

Once the user finalizes the cart, the checkout workflow starts by validating the cart. This state validates that the items selected in the cart are available at the associated store. 

* If it is successful, it'll return: supported payment options, taxes, charges, etc. 
* Else, it'll return the relevant error 

Here is how this method can be called:

**Params**

| Params | Description |
|--------| ----- |
| Order | Pass in the order object after creating it |

```kotlin
checkoutBuilder.validateCart(order: Order): Observable<ValidateCartResponse>
```

> Note: Each time the cart is changed, this method needs to be called again to update the state

### Validating coupon

After the cart is validated, in the previous state, Users can apply a coupon (if they have one). Since an applied coupon can change the order total and other data received from Validate Cart state— client needs to move the user to Validate Coupon state. 

* If it is successful, it'll return coupon discount, order total, taxes & charges
* Else, it'll return the relevant error

Here is how this method can be called:

**Params**

| Params | Description |
|--------| ----- |
| couponCode | The coupon code to be applied. |
| ValidateCouponBody | Pass in the `ValidateCouponBody` object after creating it |

```kotlin
checkoutBuilder.validateCoupon(couponCode: String, body: ValidateCouponBody)
:Observable<OrderValidateCouponResponse> 
```

> Note: Each time the coupon is changed, this method needs to be called again to update the state

### Initiate payment

Initiating the payment initiates the online payment. It also creates a provisional order in the UrbanPiper system. 

Users are moved to this state, only if they chose an online payment option(i.e. not cash on delivery). 

Here is how this method can be called:

| Params | Description |
|--------| ----- |
| storeId | Pass the Store.bizLocationId of the nearest store |
| amount | The total amount to be paid by the user for the transaction |
| redirectUrl | redirect url - https://urbanpiper.com  |
| paytm | pass `true` if paytm is the payment option or send `null`
| simpl | send `true` if simpl is the payment option or send `null`

If both paytm and simpl are not being used, send both options as null.

```kotlin
fun initPayment(
        storeId: Int, amount: Int, redirectUrl: String, paytm: String?, simpl: String?
    ): Observable<PaymentInitResponse> 
```

> Note: Each time the payment option is changed, this method needs to be called again to update the state

### Payment through external 

The after the initPayment step, make the payment through the external gateway, if the payment is successful proceed to the next step. If the payment is not successful, the payment process has to be restarted by placing provisional order again.

### Place order

This state is the final state for placing an order in the UrbanPiper system. However, if the user used an online payment option, payment validation needs to be done. 

| Params | Description |
|--------| ----- |
| Order | Pass in the order object after creating it |

```kotlin
checkoutBuilder.placeOrder(body: Order): Observable<OrderSaveResponse>
```

### Verify payment

Verifies the payment gateway transaction. 

This state is only required when the user selected payment option is `.paymentGateway`. 

* If it is successful, the order is placed successfully
* Else, it'll return the relevant error

```kotlin
checkoutBuilder.verifyPayment(
    transactionId: String, gwTxnId: String, transactionStatus: Int
): Observable<PaymentCallbackResponse>
```

# Other helper methods:

### Payment modes

Returns the list of supported payment options by the UrbanPiper system. Here is how it can be called:

```kotlin
val paymentOptionsArray = checkoutBuilder.getPaymentModes()
```

### Clear coupon

Removes the coupon code that was applied and the `validateCoupon` response in the `CheckoutBuilder`. Here is how it can be called:

```kotlin
checkoutBuilder.clearCoupon()
```


