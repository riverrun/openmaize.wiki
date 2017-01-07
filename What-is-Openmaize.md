Openmaize is a collection of functions which can be used to authenticate users in any Plug-based application. It aims to be secure, lightweight and well-documented.

##Plug

Before going into more detail about what Openmaize is, it will be useful to look closer at what a `Plug` is.

In simple terms, a Plug is a function that takes a `conn` (connection) struct as input, modifies the struct or checks certain values within the struct, and then returns the struct. As Plugs are composable, it is very straightforward to chain many of them together into a `pipeline`.

##Openmaize Plugs

All of the Openmaize Plugs check values within the conn struct and then either set the `current_user` or add an info or error message to the conn struct.

###Openmaize???

The name Openmaize is a pun on the phrase "Open Sesame", which comes from the story of Alibaba and the Forty Thieves.
