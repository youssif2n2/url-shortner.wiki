## Signup
_The user has to be unauthenticated_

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
_The user has to be unauthenticated_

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

## Logout
_The user has to be authenticated_

* ### URL 
> > /api/logout
* ### Method
> > DELETE
* ### URL Params
> > None
* ### Data Params
> > None
* ### Success response
> > `Code: 200` <br>
> > `Content: { "Message" => "Logged out successfully" } `
* ### Error response
> > `Code: 401`
> > `Content: { "Message" => "Unauthenticated" }`

***
***

## Verify email
_The user has to be authenticated_

* ### URL 
> > /api/verify-email
* ### Method
> > POST
* ### URL Params
> > None
* ### Data Params
> #### Required:
> > `token=[string]`
* ### Success response
> > `Code: 200` <br>
> > `Content: { "Message" => "The email is verified successfully", }`
* ### Error response

> > `Code: 401`
> > `Content: { "Message" => "Invalid or expired token" }`
<br> **OR** <br>
> > `Code: 422`
> > `Content: { "Message" => "The given data was invalid",
                 "errors": {
                         'code' : [:messages ] } }`


***
***
## Resend Verification Code
_The user has to be authenticated_

* ### URL 
> > /api/verify-email/resend
* ### Method
> > POST
* ### URL Params
> > None
* ### Data Params
> > None
* ### Success response
> > `Code: 201` <br>
> > `Content: { "Message" => "Verification code has been sent to the user's email. It will expire after :x minutes" } `
* ### Error response
> > `Code: 502`
> > `Content: { "Message" => "Failed to send the code" }`

***
***

## Forgot Password
_The user has to be unauthenticated_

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
_The user has to be unauthenticated_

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