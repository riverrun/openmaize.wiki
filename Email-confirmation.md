If you are using the Openmaize.ConfirmEmail or Openmaize.ResetPassword plug, you will need
to create an Email module - this is not provided by Openmaize. This [example app](https://github.com/riverrun/openmaize-phoenix-example) shows you how you can use Bamboo,
with Bamboo.SMTPAdapter, to handle emailing the users.

The relevant files to look at are `mix.exs`, `lib/email.ex`, `lib/welcome/mailer.ex`, `config/config.exs` and `config/test.exs`.