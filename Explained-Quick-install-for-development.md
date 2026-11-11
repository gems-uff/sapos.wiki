## Development Environment Quick Setup
This is a simple and fast guide to correctly set the environment to get you going with our platform, so you can develop and contribute.

Remember that this guide will help you to set a **development** environment. The production environment setup requires a little more care. Its guide can be found [here](Explained-Quick-install-for-production).

You shall move on to other guides and/or tutorials, if you want to know the features of our platform, as soon as you finish this guide.

With no further delay, let us proceed!

## Summary
* [Requirements](#wiki-requirements)
* [Configuration](#wiki-configuration)
* [Running the tests](#wiki-tests)

## <a name="requirements"/> Requirements
To make this tutorial quick, we'll assume that you already have **Ruby** installed on your machine, in the version named by the [`.ruby-version`](https://github.com/gems-uff/sapos/blob/main/.ruby-version) file of the repository.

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

The `bundle install` will analise the file `Gemfile.lock` and install the dependencies of the project. The `bundle config` line, which Bundler remembers in `.bundle/config`, tells it to skip the `production` group. That group only holds `mysql2`, the MariaDB/MySQL driver, which compiles against the database client headers and is not needed to develop on SQLite. The old `bundle install --without ...` form is deprecated in the Bundler that SAPOS uses (`BUNDLED WITH` in `Gemfile.lock`). If you want to develop on MariaDB/MySQL, skip this line and install the client headers first.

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

If you want to test the e-mails and the Notifications feature of SAPOS, keep in mind that in development nothing leaves your machine. `config/environments/development.rb` hands every message to letter_opener_web, and you read them at `http://localhost:3000/letter_opener`. Two things decide whether a message is produced at all:

1) The `redirect_email` variable. Log into SAPOS, go to `Configurações`, and then `Variáveis`. The seed already creates `redirect_email`, **empty**, and an empty `redirect_email` stops the e-mails SAPOS sends. Fill it with an e-mail address to have the notifications sent to that address instead of their recipients, or delete the variable to have them go to their real recipients (still captured by letter_opener_web).

2) The running server. In development, notifications are only sent from inside `rails server` (`config.should_send_emails` in `config/environments/development.rb`), so trigger one with the `Enviar agora` action in `Informativos` > `Notificações`. The `maintenance:run` task, which the production cron runs, sends nothing in development, and you need no cron here.

## <a name="tests"/> Running the tests
The whole suite runs with:

```bash
$ bundle exec rspec
```

It runs on SQLite, from the `test` block of `config/database.yml`, and loads the schema into the test database by itself. The feature specs drive a real browser through Selenium, Firefox by default or Chrome with `SELENIUM_BROWSER=chrome`. The browser has to be installed, and the matching driver comes from the Selenium Manager bundled in `selenium-webdriver`. They run headless. Set `BROWSER` to any value to watch the window. Coverage is collected by default, and `SKIP_COVERAGE=1` turns it off.

See [CONTRIBUTING.md](https://github.com/gems-uff/sapos/blob/main/CONTRIBUTING.md) for when a contribution is ready, and `AGENTS.md` for the cases where SQLite and the production MariaDB behave differently.
