#### _Moderators and admins can access these points_

## Show all orders

* ### URL
> > /api/admin/orders
* ### Method
> > GET
* ### URL Params
> > None
* ### Data Params
> > None
* ### Success response
> > `Code: 200` <br>
> > `Content: {"Message":"Orders have been retrieved successfully", "Data":[{"id": :id,"ordered_at": :date,"total_price": :price,"status": :status,"shipped_at": :date,"delivered_at": :date,"user_id": :id,"user_name": :name},{"id": :id,"ordered_at": :date,"total_price": :price,"status": :status,"shipped_at": :date,"delivered_at": :date,"user_id": :id,"user_name": :name} ...]  }`
* ### Error response
> > `Code: 401`
> > `Content: { "Message" => "Unauthenticated" }`
<br> **OR** <br>
> > `Code: 403`
> > `Content: { "Message" => "Unauthorized" }`

***
***

## Show orders based on status

* ### URL
> > /api/admin/orders/:status
* ### Method
> > GET
* ### URL Params
> #### Required:
> > `status=[string]`<br>
* ### Data Params
> > None
* ### Success response
> > `Code: 200` <br>
> > `Content: {"Message":"Orders have been retrieved successfully", "Data":[{"id": :id,"ordered_at": :date,"total_price": :price,"status": :status,"shipped_at": :date,"delivered_at": :date,"user_id": :id,"user_name": :name},{"id": :id,"ordered_at": :date,"total_price": :price,"status": :status,"shipped_at": :date,"delivered_at": :date,"user_id": :id,"user_name": :name} ...]  }`
* ### Error response
> > `Code: 401`
> > `Content: { "Message" => "Unauthenticated" }`
<br> **OR** <br>
> > `Code: 403`
> > `Content: { "Message" => "Unauthorized" }`

***
***

## Show an order

* ### URL
> > /api/admin/orders/:id
* ### Method
> > GET
* ### URL Params
> #### Required:
> > `id=[integer]`
* ### Data Params
> > None
* ### Success response
> > `Code: 200` <br>
> > `Content: {"Message":"Order has been retrieved successfully","Data":{"id": :id,"total_price": :price,"status": :status,"shipped_at": :date,"delivered_at": :date,"ordered_at": :date,"user_id": :id,"user_name": :name,"watches":[{"id": :id,"name": :name,"quantity": :quantity,"price": :price},{"id": :id,"name": :name,"quantity": :quantity,"price": :price} ...] }}`
* ### Error response
> > `Code: 401`
> > `Content: { "Message" => "Unauthenticated" }`
<br> **OR** <br>
> > `Code: 403`
> > `Content: { "Message" => "Unauthorized" }`
<br> **OR** <br>
> > `Code: 404`
> > `Content: { "Message" => "Order not found" }`


***
***

## Ship a pending order

* ### URL
> > /api/admin/orders/:id
* ### Method
> > PATCH
* ### URL Params
> #### Required:
> > `id=[integer]`
* ### Data Params
> > None
* ### Success response
> > `Code: 200` <br>
> > `Content: {"Message":"Order has been shipped successfully"}`
* ### Error response
> > `Code: 401`
> > `Content: { "Message" => "Unauthenticated" }`
<br> **OR** <br>
> > `Code: 403`
> > `Content: { "Message" => "Unauthorized" }`
<br> **OR** <br>
> > `Code: 404`
> > `Content: { "Message" => "Order not found" }`
<br> **OR** <br>
> > `Code: 409`
> > `Content: { "Message" => "Order has already been shipped or cancelled" }`


***
***

## Deliver a shipped order

* ### URL
> > /api/admin/orders/:id
* ### Method
> > PATCH
* ### URL Params
> #### Required:
> > `id=[integer]`
* ### Data Params
> > None
* ### Success response
> > `Code: 200` <br>
> > `Content: {"Message":"Order has been delivered successfully"}`
* ### Error response
> > `Code: 401`
> > `Content: { "Message" => "Unauthenticated" }`
<br> **OR** <br>
> > `Code: 403`
> > `Content: { "Message" => "Unauthorized" }`
<br> **OR** <br>
> > `Code: 404`
> > `Content: { "Message" => "Order not found" }`
<br> **OR** <br>
> > `Code: 409`
> > `Content: { "Message" => "Order cannot be delivered" }`


***
***

## Cancel an order

* ### URL
> > /api/admin/orders/:id
* ### Method
> > PATCH
* ### URL Params
> #### Required:
> > `id=[integer]`
* ### Data Params
> > None
* ### Success response
> > `Code: 200` <br>
> > `Content: {"Message":"Order has been cancelled successfully"}`
* ### Error response
> > `Code: 401`
> > `Content: { "Message" => "Unauthenticated" }`
<br> **OR** <br>
> > `Code: 403`
> > `Content: { "Message" => "Unauthorized" }`
<br> **OR** <br>
> > `Code: 404`
> > `Content: { "Message" => "Order not found" }`
<br> **OR** <br>
> > `Code: 409`
> > `Content: { "Message" => "Order has already been delivered or cancelled" }`