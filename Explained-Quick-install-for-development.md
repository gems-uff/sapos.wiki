## Development Environment Quick Setup
This is a simple and fast guide to correctly set the environment to get you going with our platform, so you can develop and contribute.

Remember that this guide will help you to set a **development** environment. The production environment setup requires a little more care. Its guide can be found [here](Explained-Quick-install-for-production).

You shall move on to other guides and/or tutorials, if you want to know the features of our platform, as soon as you finish this guide.

With no further delay, let us proceed!

## Summary
* [Requirements](#wiki-requirements)
* [Configuration](#wiki-configuration)

## <a name="requirements"/> Requirements
To make this tutorial quick, we'll assume that you already have **Ruby** installed on your machine, in the version named by the [`.ruby-version`](https://github.com/gems-uff/sapos/blob/main/.ruby-version) file of the repository. We also assume you have wget. 

> Make sure you're using Ruby's correct version. Version managers such as RVM and rbenv read `.ruby-version` on their own, and the `ruby` line of the `Gemfile` refuses any other series.


With that said, we can proceed smoothly. :)

## <a name="configuration"/> Configuration
First of all, clone the project by opening the terminal:

```bash
$ git clone git@github.com:gems-uff/sapos.git
```

Then, as the majority of Ruby projects, right after creating a new Rails project, we'll execute:

```bash
$ bundle config set --local without production
$ bundle install
```

The `bundle install` will analise the file `Gemfile.lock` and install the dependencies of the project. The `bundle config` line, which Bundler remembers in `.bundle/config`, tells it to skip the `production` group: it only holds `mysql2`, the MariaDB/MySQL driver, which compiles against the database client headers and is not needed to develop on SQLite. The old `bundle install --without ...` form is deprecated in the Bundler that SAPOS uses (`BUNDLED WITH` in `Gemfile.lock`). If you want to develop on MariaDB/MySQL, skip this line and install the client headers first.

We are almost there! Now we need to set up the database configuration and make Rails generate the database stuff.

The real `config/database.yml` is not tracked by git (it may carry credentials and differs per environment). Create yours by copying the example:

```bash
$ cp config/database.yml.example config/database.yml
```

The example is preset to use SQLite, so you need no database server to develop. If you want to use MySQL/MariaDB instead (closer to production), edit `config/database.yml` following the commented block at the end of the example.

Now, to generate the database structure, execute the following command on terminal:

```bash
$ rake db:setup
```

The `rake db:setup` will create the database of the current environment, creating all the required tables, and then run the `db/seeds.rb` file (which loads everything under `db/seeds/`) to insert default data on the database.

With this, the database should be successfully generated, and you should be ready to go!

Execute the following line on your terminal:
```bash
$ rails server
```

This will start a server at a default port (which is, generally, 3000), allowing you to access your web application.

Then, all you have to do is access `localhost:3000`, sign in using `admin@change.me` user and `admin` password, and enjoy the application.

> **Reminder**: Go to Configurations and change the email and password of the user `admin@change.me` after signing in. See [SAPOS User Guide](https://github.com/gems-uff/sapos/wiki/Manual-do-SAPOS) for more details on how to do this. 

If you want to test the Notifications feature of SAPOS, you will also need to follow two steps: 

1) Log into SAPOS, go to `Configurações`, and then `Variáveis`. Add a variable named `redirect_email`. As the value of this variable, insert an email address that will receive the notifications (if you do not do this, notifications will be sent to their real destinations, which is probably not desirable during development).

2) Create a cron file that runs the maintenance task, which (among other things) sends any pending notifications. The file should be named  `/etc/cron.daily/sapos` and have the following content:

```
#!/bin/sh
cd /path/to/your/sapos && bundle exec rails maintenance:run
```

Remember to replace `/path/to/your/sapos` by the directory where you cloned the project.

Then, add execute permission to the file and make sure it is owned by the root user: 

```bash
$ cd /etc/cron.daily
$ chmod 700 sapos
$ chown root:root sapos
```
