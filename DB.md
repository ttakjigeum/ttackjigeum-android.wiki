### Room
```
targetPrice: Int
notificationStatus: Boolean
productId: Long
```



### Firestore
- Product Collection
```
id
name
original_price
target_price
lowest_price
average_price
is_favorite
url
image_url
....
```
- ProductPrice Collection
```
productId
datetime
price
....
```