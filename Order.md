#### _Only users can access these points_

## Make an order

* ### URL
> > /api/order
* ### Method
> > POST
* ### URL Params
> > None
* ### Data Params
> > None
* ### Success response
> > `Code: 201` <br>
> > `Content: {"Message":"Order has been made successfully"}`
* ### Error response
> > `Code: 401`
> > `Content: { "Message" => "Unauthenticated" }`
<br> **OR** <br>
> > `Code: 403`
> > `Content: { "Message" => "Unauthorized" }`
<br> **OR** <br>
> > `Code: 409`
> > `Content: { "Message" => "Cart is empty" }`

***
***

## Show orders

* ### URL
> > /api/orders
* ### Method
> > GET
* ### URL Params
> > None
* ### Data Params
> > None
* ### Success response
> > `Code: 200` <br>
> > `Content: {"Message":"Orders have been retrieved successfully", "Data":[ {"id": :id,"ordered_at": :date,"total_price": :price,"status": :status,"shipped_at": :date,"delivered_at" :date,"Watches":[{"id": :id,"name": :name, "image": :image,"quantity": :quantity ,"price": :price},{"id": :id,"name": :name,"image": :image,"quantity": :quantity,"price": :price} ...] },{"id": :id,"ordered_at": :date,"total_price": :price,"status": :status,"shipped_at": :date,"delivered_at" :date,"Watches":[{"id": :id,"name": :name, "image": :image,"quantity": :quantity ,"price": :price},{"id": :id,"name": :name,"image": :image,"quantity": :quantity,"price": :price} ...] } ...]  }`
* ### Error response
> > `Code: 401`
> > `Content: { "Message" => "Unauthenticated" }`
<br> **OR** <br>
> > `Code: 403`
> > `Content: { "Message" => "Unauthorized" }`
