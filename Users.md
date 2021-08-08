#### _Moderators and admins can access these points_

## Show all users

* ### URL
> > /api/admin/users
* ### Method
> > GET
* ### URL Params
> > None
* ### Data Params
> > None
* ### Success response
> > `Code: 200` <br>
> > `Content: {"Message":"Users have been retrieved successfully","Data":[{"id": :id,"first_name": :name,"last_name": :name,"email": :email,"gender": :gender } , {"id": :id,"first_name": :name,"last_name": :name,"email": :email,"gender": :gender} ...]}`
* ### Error response
> > `Code: 401`
> > `Content: { "Message" => "Unauthenticated" }`
<br> **OR** <br>
> > `Code: 403`
> > `Content: { "Message" => "Unauthorized" }`

***
***

## Show users based on their gender

* ### URL
> > /api/admin/users/:gender
* ### Method
> > GET
* ### URL Params
> #### Required:
> > `gender=[string]`
* ### Data Params
> > None
* ### Success response
> > `Code: 200` <br>
> > `Content: {"Message":"Users have been retrieved successfully","Data":[{"id": :id,"first_name": :name,"last_name": :name,"email": :email} , {"id": :id,"first_name": :name,"last_name": :name,"email": :email} ...]}`
* ### Error response
> > `Code: 401`
> > `Content: { "Message" => "Unauthenticated" }`
<br> **OR** <br>
> > `Code: 403`
> > `Content: { "Message" => "Unauthorized" }`
<br> **OR** <br>
> > `Code: 404`

***
***

## Show a user

* ### URL
> > /api/admin/users/:id
* ### Method
> > GET
* ### URL Params
> #### Required:
> > `id=[integer]`
* ### Data Params
> > None
* ### Success response
> > `Code: 200` <br>
> > `Content: {"Message":"User has been retrieved successfully", "Data":{ "id": :id,"first_name": :name,"last_name": :name,"email": :email,"email_verified_at": :date,"gender": :gender,"primary_phone": :phone, "sec_phone": :phone,"primary_address": :address,"sec_address": :address, "created_at": :date, "updated_at": :date } }`
* ### Error response
> > `Code: 401`
> > `Content: { "Message" => "Unauthenticated" }`
<br> **OR** <br>
> > `Code: 403`
> > `Content: { "Message" => "Unauthorized" }`
<br> **OR** <br>
> > `Code: 404`
> > `Content: { "Message" => "User not found" }`

***
***

## Show user's orders

* ### URL
> > /api/admin/users/:id/orders
* ### Method
> > GET
* ### URL Params
> #### Required:
> > `id=[integer]`
* ### Data Params
> > None
* ### Success response
> > `Code: 200` <br>
> > `Content:  {"Message": "Orders have been retrieved successfully","Data":[{"id": :id,"user_id": :id,"shipped_at": :date,"delivered_at": :date,"status": :status,"total": :price,"created_at": :date,"updated_at": :date},{"id": :id,"user_id": :id,"shipped_at": :date,"delivered_at": :date,"status": :status,"total": :price,"created_at": :date,"updated_at": :date} ...] } `
* ### Error response
> > `Code: 401`
> > `Content: { "Message" => "Unauthenticated" }`
<br> **OR** <br>
> > `Code: 403`
> > `Content: { "Message" => "Unauthorized" }`
<br> **OR** <br>
> > `Code: 404`
> > `Content: { "Message" => "User not found" }`
