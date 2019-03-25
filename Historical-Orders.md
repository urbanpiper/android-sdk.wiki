## Historical Orders

## List of Past Orders

This method helps you fetch the list of user's past orders. Here is how this method can be called:

**No Params**

```kotlin
val observable = getPastOrders(): Observable<OrderHistoryResponse>
```

## Past order details

This method helps you fetch the details of a past order. Here is how this method can be called:

**Params**

| Params | Description |
|--------| ----- |
| orderId | The id of the Past order |

```kotlin
val observable = getPastOrderDetails(orderId: Int): Observable<OrderDetailResponse>
```

## Repeat a past order

**Params**

| Params | Description |
|-------- | ----- |
| orderId | The id of the Past order |
| locationId | Pass the `Store.bizLocationId` if the user location has been associated to a store. Pass a `-1` reference to get the generic category items |
| lat | Latitude of the user  |
| lng | Longitude of user  |
```kotlin
val observable = reOrder(orderId: String, locationId: String, lat: String, lng: String): Observable<ReOrderResponse>
```
