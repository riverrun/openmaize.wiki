Openmaize is a collection of functions which can be used to authenticate users in any Plug-based application. It aims to be secure, lightweight and well-documented.

##Plug

Before going into more detail about what Openmaize is, it will be useful to look closer at what a `Plug` is.

In simple terms, a Plug is a function that takes a `conn` (connection) struct as input, modifies the struct or checks certain values within the struct, and then returns the struct. As Plugs are composable, it is very straightforward to chain many of them together into a `pipeline`.

##Openmaize Plugs

All of the Openmaize Plugs check values within the conn struct and then either set the `current_user` or add an `openmaize_info` or `openmaize_error` message to the conn struct.

###Openmaize.Authenticate

Set the `current_user` value based on the session information in the `conn`.

###Openmaize.Login

Attempt to login the user.

###Openmaize.OnetimePass

Attempt to login the user a one-time password.

###Openmaize.ConfirmEmail

Check the email confirmation link.

###Openmaize.ResetPassword

Check the email confirmation link so that the user's password can be reset.

###Openmaize.Remember

Set the `current_user` value based on a `remember me` cookie in the `conn`.

##Openmaize???

The name Openmaize is a pun on the phrase "Open Sesame", which comes from the story of Alibaba and the Forty Thieves.
