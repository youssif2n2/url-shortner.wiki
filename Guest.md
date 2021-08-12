#### _Unauthneticated users can access these points_

## Signup

* ### URL 
> > /api/signup
* ### Method
> > POST
* ### URL Params
> > None
* ### Data Params
> #### Required:
> > `first_name=[string,max:15]`<br>
> > `last_name=[string,max:15]`<br>
> > `email=[email,unique]` <br>
> > `password=[string,min:6]` must contain at least one number and one letter<br>
> > `password_confirmation=[password]`<br>
> > `gender=["male" or "female"]`<br>
> > `primary_phone=[string,max:20]`<br>
> > `primary_address=[string,max:100]`<br>
> #### Optional:
> > `sec_phone=[string,max:20]`<br>
> > `sec_address=[string,max:100]`<br>
* ### Success response
> > `Code: 201` <br>
> > `Content: { "Message" => "Registered successfully",
            "token" => :token,
            "type" => "Bearer",
            "Role" => :role }`
* ### Error response
> > `Code: 403`
> > `Content: { "Message" => "Already authenticated" }`
<br> **OR** <br>
> > `Code: 422`
> > `Content: { "Message" => "The given data was invalid",
                 "errors": {
                         :field : [:messages ], :field : [:messages ] ...} }`

***
***

## Login

* ### URL 
> > /api/login
* ### Method
> > POST
* ### URL Params
> > None
* ### Data Params
> #### Required:
> > `email=[email]` <br>
> > `password=[string]`
* ### Success response
> > `Code: 201` <br>
> > `Content: { "Message" => "Logged in successfully",
            "token" => :token,
            "type" => "Bearer",
            "Role" => :role }`
* ### Error response
> > `Code: 403`
> > `Content: { "Message" => "Already authenticated" }`
<br> **OR** <br>
> > `Code: 401`
> > `Content: { "Message" => "Invalid email or password" }`
<br> **OR** <br>
> > `Code: 422`
> > `Content: { "Message" => "The given data was invalid",
                 "errors": {
                         :field : [:messages ], :field : [:messages ] } }`

***
***

## Forgot Password

* ### URL 
> > /api/forgot-password
* ### Method
> > POST
* ### URL Params
> > None
* ### Data Params
> #### Required:
> > `email=[email]`
* ### Success response
> > `Code: 201` <br>
> > `Content: { "Message" => "Token has been created and sent to the user's email. It will expire after: :x seconds", }`
* ### Error response
> > `Code: 403`
> > `Content: { "Message" => "Already authenticated" }`
<br> **OR** <br>
> > `Code: 502`
> > `Content: { "Message" => "Failed to send the code" }`
<br> **OR** <br>
> > `Code: 422`
> > `Content: { "Message" => "The given data was invalid",
                 "errors": { "email" : [:messages ] } }`

***
***

## Reset Password

* ### URL 
> > /api/reset-password
* ### Method
> > PATCH
* ### URL Params
> > None
* ### Data Params
> #### Required:
> > `email=[email]` <br>
> > `code=[string]` <br>
> > `password=[string,min:6]` must contain at least one number and one letter <br>
> > `password_confirmation=[password]` <br>
* ### Success response
> > `Code: 200` <br>
> > `Content: { "Message" => "Password has bees reset successfully", }`
* ### Error response
> > `Code: 403`
> > `Content: { "Message" => "Already authenticated" }`
<br> **OR** <br>
> > `Code: 401`
> > `Content: { "Message" => "Invalid or expired token" }`
<br> **OR** <br>
> > `Code: 422`
> > `Content: { "Message" => "The given data was invalid",
                 "errors": {
                         :field : [:messages ], :field : [:messages ] ...} }`

***
***

## Show all watches ordered by date in descending order

* ### URL
> > /api/shop/new
* ### Method
> > GET
* ### URL Params
> > None
* ### Data Params
> > None
* ### Success response
> > `Code: 200` <br>
> > `Content: {"Message":"Watches have been retrieved successfully","Data":[{"id": :id,"name": :name,"description": :description,"image": :image,"price": :price } , {"id": :id,"name": :name,"description": :description,"image": :image,"price": :price} ...]}`
* ### Error response
> > `Code: 403`
> > `Content: { "Message" => "Admin's accounts are not allowed" }`

***
***

## Show all watches ordered by price in descending order

* ### URL
> > /api/shop/highest
* ### Method
> > GET
* ### URL Params
> > None
* ### Data Params
> > None
* ### Success response
> > `Code: 200` <br>
> > `Content: {"Message":"Watches have been retrieved successfully","Data":[{"id": :id,"name": :name,"description": :description,"image": :image,"price": :price } , {"id": :id,"name": :name,"description": :description,"image": :image,"price": :price} ...]}`
* ### Error response
> > `Code: 403`
> > `Content: { "Message" => "Admin's accounts are not allowed" }`

***
***

## Show all watches ordered by date in ascending order

* ### URL
> > /api/shop/lowest
* ### Method
> > GET
* ### URL Params
> > None
* ### Data Params
> > None
* ### Success response
> > `Code: 200` <br>
> > `Content: {"Message":"Watches have been retrieved successfully","Data":[{"id": :id,"name": :name,"description": :description,"image": :image,"price": :price } , {"id": :id,"name": :name,"description": :description,"image": :image,"price": :price} ...]}`
* ### Error response
> > `Code: 403`
> > `Content: { "Message" => "Admin's accounts are not allowed" }`

***
***

## Show most popular watches

* ### URL
> > /api/shop/popular
* ### Method
> > GET
* ### URL Params
> > None
* ### Data Params
> > None
* ### Success response
> > `Code: 200` <br>
> > `Content: {"Message":"Watches have been retrieved successfully","Data":[{"id": :id,"name": :name,"description": :description,"image": :image,"price": :price } , {"id": :id,"name": :name,"description": :description,"image": :image,"price": :price} ...]}`
* ### Error response
> > `Code: 403`
> > `Content: { "Message" => "Admin's accounts are not allowed" }`

***
***

## Show a watch

* ### URL
> > /api/shop/:id
* ### Method
> > GET
* ### URL Params
> #### Required:
> > `id=[integer]`
* ### Data Params
> > None
* ### Success response
> > `Code: 200` <br>
> > `Content: {"Message":"Watch has been retrieved successfully", "Data":{ "id": :id,"name": :name,"description": :description,"image": :image,"price": :price,"in_cart: :number}}`
* ### Notes
> > `in_cart` is the quantity of this watch in the user's cart. `0` means the watch isn't in the cart or the user is not authenticated.
* ### Error response
> > `Code: 403`
> > `Content: { "Message" => "Admin's accounts are not allowed" }`
<br> **OR** <br>
> > `Code: 404`
> > `Content: { "Message" => "Watch not found" }`