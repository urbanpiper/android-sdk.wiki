## Checkout

The CheckoutBuilder can be used for checkout.

The CheckoutBuilder is available through the upClient object after init by calling the method. It returns an instance of the CheckoutBuilder.

```kotlin
upClient.getCheckOutBuilder()
```

Checkout is a multi step process
1. Validate Cart
2. Validate Coupon
3. Init Payment
4. Place Order
5. Verify Payment

Step 1 - Validate cart should be called everytime the cart changes.
This method pre-processes the contents of the cart to return the computational details for the order, like the charges, taxes, total, etc. We strongly recommend client applications not to perform these complex computations at their end, since there are many variables that can affect the computations—not all of which are available with the client application at any time.

```kotlin
checkoutBuilder.validateCart(order: Order): Observable<ValidateCartResponse>
```

Step 2 - ValidateCoupon should be called when a coupon is added by the user. If user has applied a coupon this method should be called everytime the cart changes.
This method adds the discount from the coupon, pre-processes the contents of the cart to return the computational details for the order, like the charges, taxes, total, discount, etc. 

```kotlin
checkoutBuilder.validateCoupon(couponCode: String, body: ValidateCouponBody)
: Observable<OrderValidateCouponResponse> {
```

Step 3 - 