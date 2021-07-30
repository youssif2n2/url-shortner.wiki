## Login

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
> > `Content: { 'Message' => 'Login successfully',
            'token' => :token,
            'type' => 'Bearer',
            'Role' => :role`
* ### Error response
> > `Code: 403`
> > `Content: { 'Message' => 'Already authenticated' }`
<br> **OR** <br>
> > `Code: 401`
> > `Content: { 'Message' => 'Invalid email or password' }`