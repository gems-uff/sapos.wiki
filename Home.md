Welcome to the SAPOS Wiki and Documentation.

## Setup
This is a simple and fast guide to correctly set the environment to get you going with our plataform, so you can develop and contribute.

You shall move on to others guides and/or tutorials, if you want to know the features of our plataform, as soon as you finish this guide.

With no futher delay, let us proceed!

## Requirements
To make this tutorial quick, we'll assume that you already have the following features installed on your machine:
* MySQL
* Any Ruby Environment Control Tool, such as:
 * RVM (which will be used in this guide and its installation guide lies on its [own website](https://rvm.io/rvm/install))
 * Rbenv
 * Chruby

 > * We recommend that you **do not** install RVM as root!

 > * **Note:** The Ruby version used in this project is **1.9.3**. Therefore is **_mandatory_** to have it installed in your RVM, on in any other Ruby environment controller.

And, last but not least,
* Git

With that said, we can proceed smoothly. :)

## Configuration
First of all, clone the project by opening the terminal (on Windows, Git Bash):

```bash
$ git clone git@github.com:gems-uff/sapos.git
```
Then, if you are using the RVM to control your Ruby environment, make a file named `.rvmrc` at the project's root folder. Edit it and write the following line on it:
```bash
rvm use 1.9.3@sapos --create
```
The `.rvmrc` file will be executed everytime you access the project folder. The code above select the Ruby version and the Gemset which will be used. The `--create` flag will make the rvm create the Gemset `sapos` if it does not exist in your machine.
This will assure that you'll be using the correct Ruby version and Gemset everytime you access the project's folder.

If you're using a environment controller other than RVM set it to make sure that you use Ruby version 1.9.3 and the gemset `sapos`.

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

Since this is a quick tutorial, we'll not enter further in detail about the options available in this configuration file. 

Instead, we'll show you a commented example of a configuration file (using MySQL, with adapter `mysql2`):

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

To do that, execute the following commands on terminal **in the same order that it is displayed**:

```bash
$ rake db:create
$ rake db:schema:load
$ rake db:seed
```

The `rake db:create` create the database environment. The `rake db:schema:load` loads the `schema.rb` into the database. And, last but not least, `rake db:seed` executes the file `seed.rb`.

With this, the database should be successfully generated, and you should be ready to go!

Execute the following line on your terminal:
```bash
rails -s
```

This will start a server at a default port (which is, generally, 3000), allowing you to access your web aplication.

Then, all you have to do now is access `localhost:3000` and enjoy it! :)