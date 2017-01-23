This page looks at how to handle access control using the output from Openmaize.Authenticate.

The first section dealr with creating a Plug which you can add to the controller, and the second section looks at overriding the default `action` function (this method can only be used with Phoenix apps).

The functions `user_check`, `id_check`, `auth_error` and `auth_action` in the examples below are all defined in [this module](https://github.com/riverrun/openmaize-phoenix-example/blob/master/web/controllers/authorize.ex).

##Authorization using Plug

###Checking for a current user

The most basic check is the `user_check` function, which just checks if the current user is not nil.
To use this function, add the following line to your controller:

    plug :user_check

the above line calls the user_check function before every route in the controller. You can also specify which routes you want it run before:

    plug :user_check when action in [:index, :show]

###Checking the current user id

The `id_check` function checks that the id of the current user is the same as the id in the route. It can be used in the same way as `user_check`:

    plug :id_check when action in [:edit, :update, :delete]

###Authorization based on user role

The following Plug can be used to grant / deny access based on user role:

    def role_check(%Plug.Conn{assigns: %{current_user: nil}} = conn, _opts) do
      auth_error conn, "You need to log in to view this page", session_path(conn, :new)
    end
    def role_check(%Plug.Conn{assigns: %{current_user: current_user}} = conn, [roles: roles]) do
      if current_user.role in roles, do: conn,
      else: auth_error conn, "You are not authorized to view this page", user_path(conn, :index)
    end
    def role_check(conn, _) do
      auth_error conn, "You are not authorized to view this page", user_path(conn, :index)
    end

To call this Plug, add the following line to the controller:

    plug :role_check, [roles: ["admin", "user"]] when action in [:create, :update]

##Overriding the `action` function

In Phoenix apps, the function `action/2` is called before each route. We can override this and authorize the user at this stage. In all the examples below, we will add the current user to the output. As a result, you will need to add `user` to the argument list in each function. For example, `def index(conn, params)` will become `def index(conn, params, user)`.

###Checking for a current user

The `auth_action` function in the example Authorize module just checks for a current user. It then either sends the arguments `conn, params, current_user` to the route or denies access to the user.

To use this function, add the following line to the controller:

    def action(conn, _), do: auth_action(conn, __MODULE__)

