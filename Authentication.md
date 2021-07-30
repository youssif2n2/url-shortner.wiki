## Login
_The user has to be unauthenticated_

* ### URL 
> > /login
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
> > `Content: { "Message" => "Login successfully",
            "token" => :token,
            "type" => "Bearer",
            "Role" => :role`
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
                         :field [:message ] } }`

***
***

## Logout
_The user has to be authenticated_

* ### URL 
> > /logout
* ### Method
> > DELETE
* ### URL Params
> > None
* ### Data Params
> > None
* ### Success response
> > `Code: 200` <br>
> > `Content: { "Message" => "Logout successfully" } `
* ### Error response
> > `Code: 401`
> > `Content: { "Message" => "Unauthenticated" }`
