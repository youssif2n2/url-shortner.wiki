#### _Only customers(users and guests) can access these points_

## Show all watches

* ### URL
> > /api/shop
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
> > `Content: {"Message":"Watch has been retrieved successfully", "Data":{ "id": :id,"name": :name,"description": :description,"image": :image,"price": :price}}`
* ### Error response
> > `Code: 403`
> > `Content: { "Message" => "Admin's accounts are not allowed" }`
<br> **OR** <br>
> > `Code: 404`
> > `Content: { "Message" => "Watch not found" }`