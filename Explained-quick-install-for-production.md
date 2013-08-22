## Production Environment Quick Setup
This is a guide with the same pattern of the [Explained Quick install for development](Explained-Quick-install-for-development), except the fact that it covers the setup of the Production Environment, which includes additional steps that should be done.

Remember that this guide will help you to set a **production** environment. The development environment setup guide can be found [here](Explained-Quick-install-for-development).

You shall move on to other guides and/or tutorials, if you want to know the features of our plataform, as soon as you finish this guide.

With no futher delay, let us proceed!

## Requirements
To make this tutorial quick, we'll assume that you already have **Ruby _1.9.3_** installed on your machine.

> Make sure you're using Ruby's correct version.


With that said, we can proceed smoothly. :)

## Configuration
First of all, clone the project by opening the terminal:

```bash
$ git clone git@github.com:gems-uff/sapos.git
```

Then, as the majority of Ruby projects, right after creating a new Rails project, we'll execute:

```bash
$ bundle install
```

This command will analise the file `Gemfile.lock` and install the dependencies of the project. In development guide we used the flag `--without` which tells what environment(s) shall not have its dependencies installed. Notice that, now, we do not exclude any environment.

Now, another thing that we have not done in the development guide is generate a key (a secret token) which allows sessions for the application to be verified against a known secure key to prevent tampering. To do that you should execute:

```bash
$ bundle exec rake secret
```

Now, you shall copy the new key, edit the file `config/initializers/secret_token.rb` and add the key to the file, or replace the existing token.

We are almost there! Now we need to make Rails generate the database stuff and, then, we are ready to go.

To do that, execute the following command on terminal:

```bash
$ rake db:setup
```

The `rake db:setup` will create the database of the current environment, creating all the required tables, and then run the `db/seed.rb` file to insert default data on the database.

With this, the database should be successfully generated, and you should be ready to go!

Execute the following line on your terminal:
```bash
rails server
```

This will start a server at a default port (which is, generally, 3000), allowing you to access your web application.

Then, all you have to do is access `localhost:3000`, sign in using `admin@change.me` user and `admin` password, and enjoy the application.

> **Reminder**: Go to Configurations and change the email and password of the user `admin@change.me` after signing in. See [SAPOS User Guide](https://github.com/gems-uff/sapos/wiki/Manual-do-SAPOS) for more details on how to do this. 