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

We suggest that you use MySQL engine for the production environment. So, we need to setup some of the database stuff. These stuff are located in `config/database.yml`. This file should look like this:

```yml
# SQLite version 3.x
#   gem install sqlite3
development:
  adapter: sqlite3
  database: db/development.sqlite3
  pool: 5
  timeout: 5000

# Warning: The database defined as "test" will be erased and
# re-generated from your development database when you run "rake".
# Do not set this db to the same as development or production.
test:
  adapter: sqlite3
  database: db/test.sqlite3
  pool: 5
  timeout: 5000

production:
  adapter: sqlite3
  database: db/production.sqlite3
  pool: 5
  timeout: 5000
```

The `database.yml`, as you can suggestively tell, is the database setup file which will tell to Rails the username, the password and other informations concerning the database which will be used in your application.

Since this is a quick tutorial, we'll not explain any further detail about the options available in this configuration file. So we suggest that you just change the production environment setup, like that:

```yml
# gem install mysql2

(...)

production:
  adapter: mysql2
  encoding: utf8 
  reconnect: false
  database: sapos_production
  pool: 5
  username: sapos
  password: **********
  socket: /var/run/mysqld/mysqld.sock
```

As you can see, its a pretty suggestive configuration file. Just fill it with the matching information about your database and it'll work nicelly.

Now, we need to use this info and make Rails generate the database structure for us. To do that, execute:

```bash
$ rake db:setup
```

The `rake db:setup` will create the database of the current environment, creating all the required tables, and then run the `db/seed.rb` file to insert default data on the database.

With this, the database should be successfully generated, and you should be ready to go!

But first, in such important environment as production is, you must ensure that your important information, such as database user and password in `database.yml` and the key from the `secret_token.rb`, will be inaccessible. To do this, just remove the _read_ permission, by doing:

```bash
$ chmod o-r  config/database.yml config/initializers/secret_token.rb
```

Now, you should be ready to start to access the project...

Execute the following line on your terminal:
```bash
rails server
```

This will start a server at a default port (which is, generally, 3000), allowing you to access your web application.

Then, all you have to do is access `localhost:3000`, sign in using `admin@change.me` user and `admin` password, and enjoy the application.

> **Reminder**: Go to Configurations and change the email and password of the user `admin@change.me` after signing in. See [SAPOS User Guide](https://github.com/gems-uff/sapos/wiki/Manual-do-SAPOS) for more details on how to do this. 