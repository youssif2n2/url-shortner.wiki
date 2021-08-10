#### _Authneticated users can access these points_

## Get user's information

* ### URL
> > /api/user
* ### Method
> > GET
* ### URL Params
> > None
* ### Data Params
> > None
* ### Success response
> > `Code: 200` <br>
> > `Content: {"Message":"User has been retrieved successfully","Data":{"id": :id,"first_name": :name,"last_name": :name,"email": :email,"gender": :gender } }`
* ### Error response
> > `Code: 401`
> > `Content: { "Message" => "Unauthenticated" }`


***
***

## Update user's information

* ### URL
> > /api/user
* ### Method
> > PATCH
* ### URL Params
> > None
* ### Data Params
> #### Required:
> > `first_name=[string,max:15]`<br>
> > `last_name=[string,max:15]`<br>
> > `email=[email,unique]` <br>
> > `gender=["male" or "female"]`<br>
> > `primary_phone=[string,max:20]`<br>
> > `primary_address=[string,max:100]`<br>
> #### Optional:
> > `sec_phone=[string,max:20]`<br>
> > `sec_address=[string,max:100]`<br>
* ### Success response
> > `Code: 200` <br>
> > `Content: {"Message":"User has been updated successfully"}`
* ### Error response
> > `Code: 401`
> > `Content: { "Message" => "Unauthenticated" }`
<br> **OR** <br>
> > `Code: 422`
> > `Content: { "Message" => "The given data was invalid",
                 "errors": {
                         :field : [:messages ], :field : [:messages ] ...} }`


***
***

## Update user's password

* ### URL
> > /api/user/password
* ### Method
> > PATCH
* ### URL Params
> > None
* ### Data Params
> > `password=[string]`<br>
> > `new_password=[string,min:6]` must contain at least one number and one letter<br>
> > `new_password_confirmation=[password]`<br>
* ### Success response
> > `Code: 200` <br>
> > `Content: {"Message":"Password has been updated successfully"}` <br>
* ### Error response
> > `Code: 401`
> > `Content: { "Message" => "Unauthenticated" }`
<br> **OR** <br>
> > `Code: 422`
> > `Content: { "Message" => "The given data was invalid",
                 "errors": {
                         :field : [:messages ], :field : [:messages ] ...} }`
