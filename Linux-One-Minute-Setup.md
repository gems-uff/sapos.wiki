## One Minute Setup Guide
This is a simple and fast guide to correctly set the environment, **on a Linux machine**, to get you going with our plataform, so you can develop and contribute.

You shall move on to others guides and/or tutorials, if you want to know the features of our plataform, as soon as you finish this guide.

With no futher delay, let us proceed!

## Requirements
To make this tutorial quick, we'll assume that you already have the following features installed on your machine:
* MySQL (which can be installed via apt)
 * Packages required: libmysqlclient-dev and libmysqlclient18
* RVM (which installation guide lies on its [own website](https://rvm.io/rvm/install))
 * We recommend that you **do not** install RVM as root!
 * **Note:** The Ruby version used in this project is **1.9.3**. Therefore is **_mandatory_** to have it installed in your RVM.

And, last but not least,
* Git (which also can be installed via apt by the package name _git-core_)

With that said, we can proceed smoothly. :)

## Configuration
First of all, clone the project:

```bash
$ git clone git@github.com:gems-uff/sapos.git
```
Then, make a file named `.rvmrc` at the project's root folder. Edit it and write the following line on it:
```bash
rvm use 1.9.3@sapos --create
```
The `.rvmrc` file will be executed everytime you access the project folder. The code above select the Ruby version and the Gemset which will be used. The `--create` flag will make the rvm create the Gemset `sapos` if it does not exist in your machine.
This will assure that you'll be using the correct Ruby version and Gemset everytime you access the project's folder.

Then, the next step is setting up the database. For this step of the configuration go to the `config` folder on the project root. 

There you'll find a file named `database.yml.example`. Copy and paste it **in the same folder**, renaming the new file to `database.yml`.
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

> **Note:** We recommend that you use MySQL, since the original project was design with it. Nevertheless, you can use whatever database you want, using the correct adapter that is.

Since this is a quick tutorial, we'll not enter further in detail about the options available in this configuration file. 

Instead, we'll show you a commented template of a configuration file (using MySQL, with adapter `mysql2`):

```yml
# gem install mysql2

development:
  adapter: mysql2                 # Database adapter
  database: Intranet_development  # Database name
  username: root                  # Database username
  password:                       # Database password
  host: localhost                 # Database host address
  
test:
  adapter: mysql2
  database: Intranet_test
  username: root
  password:
  host: localhost
  
production:
  adapter: mysql2
  database: Intranet_production
  username: root
  password:
  host: localhost
```
As you can see, its a pretty much suggestive configuration file. Just fill it with the matching information about your database and it'll work nicelly.

We are almost there! We need, now, to make Rails generate the database stuff and, then, we are ready to go.

To do that, execute the following commands **in the same order that it is displayed**:

```bash
$ rake db:create
$ rake db:schema:load
$ rake db:seed
```

With this, the database should be successfully generated, and you should be ready to go!

Go ahead and execute:
```bash
rails -s
```

And then access `localhost:3000` and enjoy it! :)