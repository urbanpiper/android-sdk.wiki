# Self branded wallet

## Past wallet Transactions
This method fetches past wallet transactions for a user. Here is how this method can be called:

| Params | Description |
|--------| ----- |
| offset | `Default - 0` The offset from which the items should be returned from |
| limit | `Default - 20` The number of items to be fetched from the next call |

```kotlin
val observable = getWalletTransactions(limit: String, offset: String): Observable<TransactionsResponse>
```

## Init Wallet reload

This method initiated a wallet reload transaction. Here is how this method can be called:

**Params**

| Params | Description |
|--------| ----- |
| store id | Id of the store |
| amount | order total amount |
| redirectUrl | https://urbanpiper.com |
| paytm | send `true` if paytm is the payment option or send `null` |
| simpl | send `true` if simpl is the payment option or send `null` |
If both paytm and simpl are not being used then send both options as null.


```kotlin
val observable = initWalletReload(
        storeId: Int, amount: Int, redirectUrl: String, paytm: String?, simpl: String?
): Observable<PaymentInitResponse>
```

## Verify Wallet reload

This step is only required if the payment did not happen through a redirection flow (i.e - through a webview with a redirection url from the payment init response). This Marks the completion of a transaction.

**Params**

| Params | Description |
|--------| ----- |
| transactionId | Transaction Id from the payment init response |
| gwTxnId | Payment gateway transaction id |
| transactionStatus | Status of the transaction it can have the following values 0 - Transaction success 1 - Transaction failed 5 - Transaction cancelled |

```kotlin
val observable = verifyWalletPayment(
        transactionId: String, gwTxnId: String, transactionStatus: Int
): Observable<PaymentCallbackResponse>
```
