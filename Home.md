Welcome to the SAPOS Wiki and Documentation.

## Setup
This is a simple and fast guide to correctly set the environment to get you going with our plataform, so you can develop and contribute.

Remember that this guide will help you to set a **development** environment. The production environment setup requires a little more care. Its guide will come soon.

You shall move on to others guides and/or tutorials, if you want to know the features of our plataform, as soon as you finish this guide.

With no futher delay, let us proceed!

## Requirements
To make this tutorial quick, we'll assume that you already have the following features installed on your machine:
* MySQL
* Ruby **1.9.3**. 

> Make sure you're using Ruby's correct version.

And, last but not least,
* Git

With that said, we can proceed smoothly. :)

## Configuration
First of all, clone the project by opening the terminal:

```bash
$ git clone git@github.com:gems-uff/sapos.git
```

Then, as the most of Ruby projects, right after creating a new Rails project, we'll execute:

```bash
$ bundle install --without staging production
```

This command will analise the file `Gemfile.lock` and install the dependencies of the project. The flag `--without` just tell what environment(s) shall not have its dependencies installed.

Then, the next step is setting up the database info. For this step of the configuration go to the `config` folder on the project root. 

There you'll find a file named `database.yml`.
Its content should be something like that:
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

Since this is a quick tutorial, we'll not explain any further detail about the options available in this configuration file.

So we recommend that you do not change `database.yml` content. This way, the development database engine will be, by default, SQLite. This will make things quick...

We are almost there! We need, now, to make Rails generate the database stuff and, then, we are ready to go.

To do that, execute the following command on terminal:

```bash
$ rake db:setup
```

This command, `rake db:setup`, is a fast way to do the following:

```bash
$ rake db:create
$ rake db:schema:load
$ rake db:seed
```

The `rake db:create` create the database environment. The `rake db:schema:load` loads the `schema.rb` into the database. And, last but not least, `rake db:seed` executes the file `seed.rb`. 

With this, the database should be successfully generated, and you should be ready to go!

Execute the following line on your terminal:
```bash
rails server
```

This will start a server at a default port (which is, generally, 3000), allowing you to access your web aplication.

Then, all you have to do now is access `localhost:3000`, sign in using `admin@change.me` user and `admin` password, and enjoy the application.

> **Reminder**: Go to Configurations and change the email and password of the user `admin@change.me` after signing in.