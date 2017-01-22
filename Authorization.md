This page looks at how to use the output from Openmaize.Authenticate to handle access control in your app.

Many of the examples below come from [this module](https://github.com/riverrun/openmaize-phoenix-example/blob/master/web/controllers/authorize.ex).

###Checking for a current user

The most basic check is the `user_check` function, which just checks if the current user is not nil.
To use this function, add the following line to your controller:

    plug :user_check

the above line calls the user_check function before every route in the controller. You can also specify which routes you want it run before:

    plug :user_check when action in [:index, :show]

###Checking the current user id

The `id_check` function checks that the id of the current user is the same as the id in the route. It can be used in the same way as `user_check`:

    plug :id_check when action in [:edit, :update, :delete]
