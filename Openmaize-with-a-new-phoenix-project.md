###Create new phoenix project

Run the following commands (replace alibaba with the name of your project):

    mix phoenix.new alibaba
    cd alibaba

###Run the Openmaize installer

Download and install the [openmaize_phx installer](https://github.com/riverrun/openmaize/raw/master/installer/archives/openmaize_phx-2.7.0.ez).

    mix archive.install https://github.com/riverrun/openmaize/raw/master/installer/archives/openmaize_phx-2.7.0.ez

For a basic setup, run the following command:

    mix openmaize.phx

With the above command, the user model uses "username" to identify the user. If you want to use "email" instead, run this command:

    mix openmaize.phx email

If you want to add email confirmation and password resetting, add
the `--confirm` option:

    mix openmaize.phx --confirm

If you want to create authentication files for an api, use the `--api` option:

    mix openmaize.phx --api

###Add openmaize to deps and applications

1. Add openmaize to your `mix.exs` dependencies

    ```elixir
    defp deps do
      [{:openmaize, "~> 2.7"}]
    end
    ```

2. List `:openmaize` as an application dependency

    ```elixir
    def application do
      [applications: [:logger, :openmaize]]
    end
    ```

3. Run `mix deps.get`

###Edit the database configuration

Edit the database configuration, changing the username and password in
the `config/dev.exs` and `config/test.exs` files.

If you have `sed` installed, you can do this by running the following commands:

    sed -i 's/username: "postgres"/username: "dev"/g' config/dev.exs config/test.exs
    sed -i 's/password: "postgres"/password: System.get_env("POSTGRES_PASS")/g' config/dev.exs config/test.exs

###Create the database and run the migration

    mix ecto.setup

###Customize the Phoenix app

If you ran the `mix openmaize.phx` command with the `--confirm` option,
you will need to edit the `lib/name_of_your_project/mailer.ex`
file, using an email library of your choice. See [this page](https://github.com/riverrun/openmaize/wiki/Email-confirmation) for more information.

To see which routes are available, you can run `mix phoenix.routes`,
and to start the server, run `mix phoenix.server`. For tests, run
`mix test`.
