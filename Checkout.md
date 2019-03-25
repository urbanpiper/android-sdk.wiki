## Checkout Workflow

Checkout workflow represents a standard checkout procedure in UrbanPiper system. It is a state-based workflow that defines the sequence of steps & transactions that a user can go through when creating a new order. 

The SDK provides something called a `CheckoutBuilder` that will help in managing these states & workflow. However, before we jump on to the technical details of each state, let's first understand the logical flow through this diagram: 

![](https://user-images.githubusercontent.com/19944703/54951431-9f0b7780-4f69-11e9-9815-30172cd855e8.png)


Two important pointers: 
- When a previous state is changed, then all the states following that become invalid. For example, if the user is at `Initiate Payment` state, but the user changes the cart — then the cart has to be validated again and all the following states (`Validate Coupon` & `Initiate Payment`) are invalid. 
- If the current state is changed, then that state itself needs to be updated. For example, if the user changes the coupon and applies a new coupon — then `Validate Coupon` state needs to be refreshed. 




## Checkout

The CheckoutBuilder can be used for checkout.

The CheckoutBuilder is available through the upClient object after init by calling the method. It returns an instance of the CheckoutBuilder.

```kotlin
upClient.getCheckOutBuilder()
```

Checkout is a multi step process
- Validate Cart
- Validate Coupon
- Init Payment
- Place Order
- Verify Payment

#### Validate cart
Validate cart should be called every time the cart changes, if user is in the cart page.
This method pre-processes the contents of the cart to return the computational details for the order, like the charges, taxes, total, etc. We strongly recommend client applications not to perform these complex computations at their end, since there are many variables that can affect the computations—not all of which are available with the client application at any time.

```kotlin
checkoutBuilder.validateCart(order: Order): Observable<ValidateCartResponse>
```

#### Validate Coupon
ValidateCoupon should be called when a coupon is added by the user, if user is in the cart page. If user has applied a coupon this method should be called every time the cart changes.
This method adds the discount from the coupon, pre-processes the contents of the cart to return the computational details for the order, like the charges, taxes, total, discount, etc. 

```kotlin
checkoutBuilder.validateCoupon(couponCode: String, body: ValidateCouponBody)
:Observable<OrderValidateCouponResponse> 
```

There are multiple payment modes for checkout
- Cash On Delivery
- Payment Gateway (Eg. razorpay)
- Payment through webview (Eg. Paytm)

#### Cash On Delivery

The order can be placed directly as there is not need for payment. 

```kotlin
checkoutBuilder.placeOrder(body: Order): Observable<OrderSaveResponse>
```

#### Payment gateway/ Payment through webview

Step 1 - To start a payment call the initPayment method

```kotlin
fun initPayment(
        storeId: Int, amount: Int, redirectUrl: String, paytm: String?, simpl: String?
    ): Observable<PaymentInitResponse> 
```
**params**
- store id - Id of the store
- amount - order total amount
- redirectUrl = https://urbanpiper.com
- paytm send ```true``` if paytm is the payment option or send ```null```
- simpl send ```true``` if simpl is the payment option or send ```null```
- If both paytm and simpl are not being used then send both options as null.

If the response is successful, proceed to step 2.

**Step 2** - Create a provisional order. A provisional order is an order in which, the order object has 
```order.state = "awating_payment"```

```kotlin
checkoutBuilder.placeOrder(body: Order): Observable<OrderSaveResponse>
```

If the provisional order was placed successfully, proceed to step 3

**Step 3** - Make payment through the 3rd party payment provider. If the payment was made using a webview with the url provided by the init response, using a redirection flow. The payment is finished. and the order confirmation screen can be shown to the user. 

If the payment method did not use a redirection flow, proceed to step 4.

**Step 4** - verify payment. The backend verifies that the payment has been completed. 

```kotlin
checkoutBuilder.verifyPayment(
    transactionId: String, gwTxnId: String, transactionStatus: Int
): Observable<PaymentCallbackResponse>
``` 
**params**
- transactionId - Transaction Id from the payment init response
- gwTxnId - Payment gateway transaction id
- transactionStatus - Status of the transaction it can have the following values
`0` - Transaction success
`1` - Transaction failed
`5` - Transaction cancelled 

The payment is completed after this step
 







