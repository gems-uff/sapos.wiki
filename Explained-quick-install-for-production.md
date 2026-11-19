## Production Environment Quick Setup
This is a guide with the same pattern as the [Explained Quick install for development](Explained-Quick-install-for-development), except that it covers the setup of the Production Environment, which includes additional steps that should be done.

Remember that this guide will help you to set a **production** environment. The development environment setup guide can be found [here](Explained-Quick-install-for-development).

You shall move on to other guides and/or tutorials if you want to know the features of our platform as soon as you finish this guide.

With no further delay, let us proceed!

## Sumary
* [Requirements](#wiki-requirements)
* [Configuration](#wiki-configuration)

## <a name="requirements"/> Requirements 
To make this tutorial quick, we'll assume that you already have the following installed in your computer:

* Ruby - Make sure you're using Ruby's correct version, the one named by the `.ruby-version` file of the SAPOS version you are installing (`git show <version>:.ruby-version`). Versions older than 6.0.0, which lack that file, declare it in the `ruby` line of the `Gemfile`. The series for each SAPOS version:

|SAPOS|RUBY|
|---|---|
|>= 7.15.23|3.4.x|
|>= 5.1.x, <= 7.15.22|3.2.x|
|>= 4.5.x, <= 5.0.x|2.7.x|
|= 4.4.x|2.4.x|
|= 4.3.x|2.2.0|
|<= 4.2.x|1.9.3|

* Apache
* Passenger
* MariaDB/MySQL, with the client development headers (the `mysql2` gem is a native extension and compiles against them, `libmariadb-dev` on Debian/Ubuntu)

With that said, we can proceed smoothly. :)

## <a name="configuration"/> Configuration
First of all, clone the project at the `usr/local` folder and update the current branch with the wanted version, replacing the `<version>` with the wanted version:

```bash
$ cd /usr/local
$ git clone https://github.com/gems-uff/sapos.git
$ cd sapos
$ git checkout <version>
```

Now, here's something that we have not done in the development guide: generate a key (a secret token) that allows sessions for the application to be verified against a known secure key to prevent tampering. To do that, you should execute:

```bash
$ bundle exec rails secret
```

This command needs the gems, which are only installed further below. Before that, `ruby -rsecurerandom -e 'puts SecureRandom.hex(64)'` prints the same kind of key, and is what `rails secret` runs.

Then, you shall create an environment variable with this value in the operating system user account that runs Rails. This environment variable should be named SECRET_KEY_BASE. This is usually done in Unix environments by adding the following line to the .profile file in the home of the Rails user:

```bash
export SECRET_KEY_BASE=<the key generated with _bundle exec rails secret_>
```

This is a good moment to also add to .profile the environment variable that informs that we intend to run Sapos in production:

```bash
export RAILS_ENV="production"
```

Sapos protects its public admission forms with Google reCAPTCHA, and this is the
only environment where it runs: `config.should_use_recaptcha` is `false` in
development and test, so there is nothing to configure there.

The keys are **not** kept in the repository. Create a
`config/initializers/recaptcha.rb` in the instance, with the pair you obtained
from the Google reCAPTCHA admin console:

```ruby
Recaptcha.configure do |config|
  config.site_key = "<your site key>"
  config.secret_key = "<your secret key>"
end
```

Two consequences of this file living outside git. It has to be created once per
instance, and it is **not** restored by `git checkout` of a new version — which
is what you want, since upgrading must not overwrite your keys. And because the
secret key is a credential, keep the file readable only by the user that runs
Rails.

If you ever need an automated tool to submit the public admission forms — a
homologation round, for instance — Google publishes a pair of testing keys that
always validate; they are listed in the
[reCAPTCHA FAQ](https://developers.google.com/recaptcha/docs/faq). Back up the
file first, swap the keys in, and put the real ones back as soon as you are
done. An instance running the testing keys has no protection at all, so never
leave them in place on anything reachable from the internet.

We need, now, to make Rails generate the database stuff.

We suggest that you use **MariaDB/MySQL** for the production environment. The database configuration lives in `config/database.yml`, which is not tracked by git (it carries credentials). Create yours by copying the example:

```bash
$ cp config/database.yml.example config/database.yml
```

The example keeps every environment on SQLite and ends with a commented MariaDB/MySQL block. Replace the SQLite `production` block with the commented one and fill it (and, optionally, `production_read_only`) with your database, user and password, so it looks like this:

```yml
production:
  adapter: mysql2
  encoding: utf8mb4
  collation: utf8mb4_unicode_ci
  database: <your database>
  username: <your user>
  password: <your password>
  socket: /var/run/mysqld/mysqld.sock
  pool: 5
```

`encoding` is the character set (`utf8mb4` is full UTF-8) and `collation` is the comparison and sorting rule. Use `utf8mb4_unicode_ci` (case- and accent-insensitive) so the database matches what the application and the test suite expect. Additionally, it is possible to add a `production_read_only` environment with a username that only has read access for custom queries and notifications. If you do not set it, SAPOS will use the production environment.

SAPOS keeps uploaded files (admission attachments, student photos, report images) inside the database, and the `mysql2` adapter sends each file within the SQL statement as hexadecimal text, which doubles its size. The server variable `max_allowed_packet` caps that statement: with the default of 16 MiB, an upload above about 8 MB fails with an error after the transfer, below the 15 MB that the forms accept. Raise it in a configuration file of your own, so package upgrades do not overwrite it (on Debian/Ubuntu, for example, `/etc/mysql/mariadb.conf.d/60-server-local.cnf`):

```ini
[mysqld]
max_allowed_packet = 64M
```

Restart MariaDB afterwards and check the value with `SELECT @@global.max_allowed_packet;`. Anything from 32M up covers the 15 MB limit.

Now, we need to use this info and make Rails generate the entire structure for us. To do that, execute:

```bash
$ bundle config set --local deployment 'true'
$ bundle config set --local without 'development test'
$ bundle install
$ bundle exec rake db:setup
$ bundle exec rake assets:clean assets:precompile RAILS_RELATIVE_URL_ROOT=/sapos
```

The `bundle install` will analyse the file `Gemfile.lock` and install the dependencies of the project. Notice that we used the `bundle config` command to set the environment to production and to disable the installation of development and test dependencies.

The `rake db:setup` will create the database of the current environment, creating all the required tables, and then run the `db/seeds.rb` file (which loads everything under `db/seeds/`) to insert default data on the database.

The `rake assets:clean` clean all compiled assets and the `assets:precompile` compile all the assets named in the `config.assets.precompile`.

Notice that no Node.js or Yarn installation is required, even though SAPOS uses a JavaScript library (CodeMirror, which renders the code and SQL editors in the admissions forms). This is on purpose: `config/initializers/assets.rb` adds `node_modules` to the Sprockets asset load path, and that folder is committed to the repository, so `assets:precompile` finds the library straight from the clone. Only a developer upgrading that dependency needs Yarn — and the `rake javascript:check` task, which runs in CI, is what keeps the committed folder from drifting away from `package.json` and `yarn.lock`.

With this the database should be successfully generated!

But first, in such important environment as production is, you must ensure that your important information, such as database user and password in `database.yml` will be inaccessible. To do this, just remove the _read_ permission, by doing:

```bash
$ chmod o-r  config/database.yml
```

Now, create a link of this project `public` folder to the Apache root folder:

```bash
$ ln -s /usr/local/sapos/public /var/www/sapos
```
> Run the command above as Super User.

Then serve this folder with Passenger under the sub-URI `/sapos`. On Debian/Ubuntu, create `/etc/apache2/conf-available/sapos.conf` with:

```
Alias /sapos /var/www/sapos
<Directory /var/www/sapos>
    Options -MultiViews
    PassengerAppRoot /usr/local/sapos
    PassengerRuby <path of the Ruby that runs SAPOS>
    PassengerPreloadBundler on
    RackBaseURI /sapos
</Directory>
```

and enable it with `a2enconf sapos` (with `a2enmod passenger` first, if the Passenger package did not enable the module). What each line does:

* `Alias` maps the sub-URI to the link, which is needed when `/var/www` is not itself the `DocumentRoot` of the virtual host that serves SAPOS.
* `PassengerAppRoot` names the clone, instead of leaving Passenger to find it through the link.
* `PassengerRuby` is the Ruby of `.ruby-version`, with the gems installed above. With RVM, it is the wrapper `/home/<user>/.rvm/wrappers/ruby-<version>/ruby`, in the home of the user that installed that Ruby. `passenger-config about ruby-command` prints the `PassengerRuby` line for the Ruby it runs on, the first `ruby` in the `PATH`. Run it in a shell where the Ruby of `.ruby-version` is the active one (with RVM, after `rvm use <version>`), because in any other shell it prints the system Ruby. With RVM it may print the same wrapper under another path, `/home/<user>/.rvm/gems/ruby-<version>/wrappers/ruby`, and either one works.
* `RackBaseURI` is the sub-URI. Passenger hands it to the application as `RAILS_RELATIVE_URL_ROOT`, which puts the prefix in every route and link the application builds. It must be the same prefix given to `assets:precompile` above. That task runs outside Passenger and does not get the variable, and the stylesheets it compiles carry the prefix.

* `PassengerPreloadBundler on` makes Passenger put `-r bundler/setup` in the application's `RUBYOPT`, so Bundler activates the versions of `Gemfile.lock` before anything else. Keep it in the block. Passenger's own loader requires `stringio` before the application's Bundler, which activates the version that Ruby ships as a default gem. Whenever `Gemfile.lock` locks another version of it, the two disagree. Up to Ruby 3.2, RubyGems swapped the activated default gem for the locked version. Since Ruby 3.4 it refuses, and Passenger fails to spawn the application with `You have already activated stringio <version>, but your Gemfile requires stringio <other version>`. That is how an upgrade of Ruby took SAPOS down once. Whether a given `Gemfile.lock` triggers it depends on the default gems it locks, which changes with every dependency update. Running `ruby -e 'require "stringio"; require "bundler/setup"'` in the clone reproduces the order Passenger follows. With the directive, the order no longer matters.

Unless `PassengerUser` names a user, Passenger runs the application as the owner of its startup file, `config.ru`, so the clone must belong to the operating system user that runs Rails (`chown -R <rails user>: /usr/local/sapos`). When that owner is root, Passenger runs the application as `PassengerDefaultUser` instead, `nobody` unless configured. Passenger sets `RAILS_ENV` itself, from `PassengerAppEnv` (`production` unless configured), and starts the application through that user's login shell (`PassengerLoadShellEnvvars`, on by default), which reads the `.profile` where you set `SECRET_KEY_BASE`. That is how the key reaches the application, with no `SetEnv` in the Apache configuration.

Uploads pass through Apache and Passenger before SAPOS sees them, and SAPOS checks the size of each file only after the whole request has arrived. Without a limit of its own, Apache accepts a request body of up to 1 GiB (its default since 2.4.54), and Passenger buffers the whole body before handing it to the application, in `/tmp` unless told otherwise. Where `/tmp` is a tmpfs, that buffer and the temporary copy Rack keeps of each attachment live in RAM. Add to the `<Directory>` block above:

```
    LimitRequestBody 134217728
    SetEnv TMPDIR /var/tmp
```

and, in Passenger's module configuration (`/etc/apache2/mods-available/passenger.conf` on Debian/Ubuntu), inside its `<IfModule mod_passenger.c>`:

```
  PassengerDataBufferDir /var/tmp
```

* `LimitRequestBody` is the largest request body Apache accepts, in bytes. The admission form sends all the attachments of an application in a single request, so the limit has to cover their sum, not one file: 128 MB holds more than eight attachments at the 15 MB limit of the forms. A larger request gets a 413 from Apache before its body is read. With several instances, the directive can also go once in a configuration file of its own (`/etc/apache2/conf-available/limits.conf`, enabled with `a2enconf limits`), and then it applies to everything that Apache serves through Passenger. Apache does not enforce it for PHP served through `SetHandler proxy:fcgi` in the same server.
* `PassengerDataBufferDir` is where Passenger buffers the request, and `TMPDIR` is where Rack writes the temporary copy of each attachment: with both, the upload goes to disk instead of `/tmp`. Passenger hands `SetEnv` to the application with each request, so `TMPDIR` does not show in the environment of the process, and it takes effect anyway. On Debian the `apache2` service runs with `PrivateTmp=yes`, which makes `/var/tmp` a private directory of Apache on disk.

Optionally, cap the time Apache waits for a request body, so that a slow upload cannot hold an Apache worker indefinitely. In `/etc/apache2/mods-available/reqtimeout.conf`, `RequestReadTimeout body=10-600,minrate=500` allows at most 10 minutes per request, at no less than 500 bytes per second. A request cut this way reaches SAPOS as a 500 from `mod_passenger`, without a Rails stack trace in the log.

Now that you changed the configurations of your server you shall restart it to make all modifications work. Just run:

```
$ systemctl restart apache2
```
> Run the command above as Super User.

Now you should be ready to start to access the project.
To do so, just access http://www.foo.com/sapos , where www.foo.com shall be replaced by the server domain.
Sign in using `admin@change.me` user and `admin` password, and enjoy the application.

> **Reminder**: Go to Configurations and change the email and password of the user `admin@change.me` after signing in. See [SAPOS User Guide](https://github.com/gems-uff/sapos/wiki/Manual-do-SAPOS) for more details on how to do this. 

SAPOS sends e-mail (notifications, user invitations and password resets, the identification code of the admission applications) through `sendmail`. `config/environments/production.rb` sets `delivery_method = :sendmail` with `/usr/sbin/sendmail`, so the server needs a mail transfer agent that provides it. To use an external SMTP server instead, see the [FAQ](FAQ#wiki-external-smtp).

The repository carries addresses of the UFF instance that yours has to replace: the host of the links inside the e-mails (`config.action_mailer.default_url_options` in `config/environments/production.rb`), the recipients of the error e-mails (`exception_recipients`, same file), and the senders (`ActionMailer::Base.default from` and `sender_address` in `config/application.rb`, `config.mailer_sender` in `config/initializers/devise.rb`). These are local changes to tracked files, and the [upgrade guide](Upgrading-to-a-new-release) keeps them across versions with `git stash`. The `reply_to` variable, in `Configurações` > `Variáveis`, also comes from the seed with a UFF address.

The seed also creates the `redirect_email` variable **empty**, and while it is empty SAPOS sends none of the e-mails above (only the error e-mails go out). When the instance is ready to send, delete it in `Configurações` > `Variáveis` (or fill it with an address, and every notification goes there instead of to its recipients).

SAPOS also needs a daily maintenance task, `maintenance:run` (`lib/tasks/maintenance.rake`). It sends the notifications that are due, frees the files of expired signed documents and cleans the upload cache. Without it, no scheduled notification is ever sent.

Create the file `/etc/cron.daily/sapos` with the following content: 

```
#!/bin/sh
su - <rails user> -c 'cd /usr/local/sapos && bundle exec rails maintenance:run'
```

Remember to replace `<rails user>` by the operating system user that runs Rails. `su -` opens a login shell for that user, which reads the `.profile` where you set `RAILS_ENV` and `SECRET_KEY_BASE` (and loads RVM, when the Ruby comes from it). 

The task does not need `RAILS_RELATIVE_URL_ROOT`, because nothing it sends links back to the instance. The text of a notification is written in its screen, so a link to SAPOS inside it has to be written in full, sub-URI included, and the grade report it may attach goes without the QR code.

`cron.daily` runs once a day, at the hour that `/etc/crontab` sets for it (06:25 on a stock Debian). A notification goes out at the first run after its due time, so that hour decides the day of the notifications whose offset has hours (see the notifications section of the [Manual do SAPOS](Manual-do-SAPOS)).

A server with several instances (one per graduate program, say) keeps one clone, one operating system user and one database per instance, each with its own `config/database.yml`, its own `SECRET_KEY_BASE` and its own sub-URI, and one Apache block like the one above per instance. With each clone at the same place in the home of its user (`~/sapos`, say), the cron file runs the task for each of them in turn:

```
#!/bin/sh
for user in <rails user 1> <rails user 2>; do
  su - $user -c 'cd ~/sapos && bundle exec rails maintenance:run'
done
```

Then, add execute permission to the file and make sure it is owned by the root user: 

```bash
$ cd /etc/cron.daily
$ chmod 700 sapos
$ chown root:root sapos
```

Now you are ready to go! Enjoy SAPOS!