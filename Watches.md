#### _Moderators and admins can access these points_

## Create a watch

* ### URL
> > /api/admin/watches
* ### Method
> > POST
* ### URL Params
> > None
* ### Data Params
> #### Required:
> > `name=[string,max:20]`<br>
> > `description=[string,max:255]`<br>
> > `image=[image]` <br>
> > `price=[unsigned decimal,max:99999.99]`<br>
> > `quantity=[unsigned integer]`<br>
* ### Success response
> > `Code: 201` <br>
> > `Content: { "Message" => "Watch has been created successfully", }`
* ### Error response
> > `Code: 401`
> > `Content: { "Message" => "Unauthenticated" }`
<br> **OR** <br>
> > `Code: 403`
> > `Content: { "Message" => "Unauthorized" }`
<br> **OR** <br>
> > `Code: 422`
> > `Content: { "Message" => "The given data was invalid",
                 "errors": {
                         :field : [:messages ], :field : [:messages ] ...} }`

***
***

## Show all watches

* ### URL
> > /api/admin/watches
* ### Method
> > GET
* ### URL Params
> > None
* ### Data Params
> > None
* ### Success response
> > `Code: 200` <br>
> > `Content: {"Message":"Watches have been retrieved successfully","Data":[{"id": :id,"name": :name,"description": :description,"image": :image,"price": :price, "quantity": :quantity } , {"id": :id,"name": :name,"description": :description,"image": :image,"price": :price, "quantity": :quantity} ...]}`
* ### Error response
> > `Code: 401`
> > `Content: { "Message" => "Unauthenticated" }`
<br> **OR** <br>
> > `Code: 403`
> > `Content: { "Message" => "Unauthorized" }`

***
***

## Show a watch

* ### URL
> > /api/admin/watches/:id
* ### Method
> > GET
* ### URL Params
> #### Required:
> > `id=[integer]`
* ### Data Params
> > None
* ### Success response
> > `Code: 200` <br>
> > `Content: {"Message":"Watch has been retrieved successfully", "Data":{ "id": :id,"name": :name,"description": :description,"image": :image,"price": :price, "quantity": :quantity, "created_at": :date, "updated_at": :date }}`
* ### Error response
> > `Code: 401`
> > `Content: { "Message" => "Unauthenticated" }`
<br> **OR** <br>
> > `Code: 403`
> > `Content: { "Message" => "Unauthorized" }`
<br> **OR** <br>
> > `Code: 404`
> > `Content: { "Message" => "Watch not found" }`

***
***

## Update a watch

* ### URL
> > /api/admin/watches/:id
* ### Method
> > PATCH
* ### URL Params
> #### Required:
> > `id=[integer]`
* ### Data Params
> #### Required:
> > `name=[string,max:20]`<br>
> > `description=[string,max:255]`<br>
> > `price=[unsigned decimal,max:99999.99]`<br>
> > `quantity=[unsigned integer]`<br>
* ### Success response
> > `Code: 201` <br>
> > `Content: { "Message" => "Watch has been updated successfully", }`
* ### Error response
> > `Code: 401`
> > `Content: { "Message" => "Unauthenticated" }`
<br> **OR** <br>
> > `Code: 403`
> > `Content: { "Message" => "Unauthorized" }`
<br> **OR** <br>
> > `Code: 404`
> > `Content: { "Message" => "Watch not found" }`
<br> **OR** <br>
> > `Code: 422`
> > `Content: { "Message" => "The given data was invalid",
                 "errors": {
                         :field : [:messages ], :field : [:messages ] ...} }`

***
***

## Update a watch's image

* ### URL
> > /api/admin/watches/:id/image
* ### Method
> > PATCH
* ### URL Params
> #### Required:
> > `id=[integer]`
* ### Data Params
> #### Required:
> > `image=[image]`<br>
* ### Success response
> > `Code: 201` <br>
> > `Content: { "Message" => "Watch has been updated successfully", }`
* ### Error response
> > `Code: 401`
> > `Content: { "Message" => "Unauthenticated" }`
<br> **OR** <br>
> > `Code: 403`
> > `Content: { "Message" => "Unauthorized" }`
<br> **OR** <br>
> > `Code: 404`
> > `Content: { "Message" => "Watch not found" }`
<br> **OR** <br>
> > `Code: 422`
> > `Content: { "Message" => "The given data was invalid",
                 "errors": {
                         "image": [:messages] }}`

***
***

## Delete a watch

* ### URL
> > /api/admin/watches/:id
* ### Method
> > DELETE
* ### URL Params
> #### Required:
> > `id=[integer]`
* ### Data Params
> > None
* ### Success response
> > `Code: 200` <br>
> > `Content: {"Message":"Watch has been deleted successfully"}`
* ### Error response
> > `Code: 401`
> > `Content: { "Message" => "Unauthenticated" }`
<br> **OR** <br>
> > `Code: 403`
> > `Content: { "Message" => "Unauthorized" }`
<br> **OR** <br>
> > `Code: 404`
> > `Content: { "Message" => "Watch not found" }`


