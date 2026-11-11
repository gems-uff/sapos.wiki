Precondition: previous release of SAPOS installed

Run the steps below as the operating system user that runs Rails (`su - <rails user>`), not as root. Files that root creates in the clone, such as the cache under `tmp/` or a new log under `log/`, cannot be written by the application, which Passenger runs as that user.

Go to the SAPOS directory (/usr/local/sapos in this example):
```bash
$ cd /usr/local/sapos
```

Get new versions from Git:
```bash
$ git fetch --tags --force
```

`--force` also updates a tag that was moved after your last fetch. A plain `git fetch --tags` keeps the old one, and you would check out the old code under the new version number.

Remove local changes to db/schema.rb:
```bash
$ git checkout db/schema.rb
```

Save other local changes in the stash:
```bash
$ git stash
```

Check-out the desired version, replacing `<version>` with one of the [releases](https://github.com/gems-uff/sapos/releases)*:
```bash
$ git checkout <version>
```
*Obs 1.: If you are using a version < 4.0.0 and are willing to upgrade to a newer version, you will have to migrate first to version 4.0.0-migration before migrating to the desired version.

*Obs 2.: Make sure to check the [requirements](Explained-Quick-install-for-production#requirements) of the version you intent to install.

*Obs 3.: If you are upgrading from a version older than 7.15.22, `config/database.yml` stopped being tracked by git in that version. Before the `git stash` step, keep a copy of your file outside the clone and restore the tracked version with `git checkout -- config/database.yml`, and put your copy back after the checkout. Read also the notes of each [release](https://github.com/gems-uff/sapos/releases) between your version and the new one, where a step that an upgrade needs is announced.


Restore local changes from stash:
```bash
$ git stash apply
```

Install new gems:
```bash
$ bundle install
```

The `deployment` and `without` settings made at install time (see [Explained quick install for production](Explained-quick-install-for-production)) are remembered in `.bundle/config`, and so are the `--deployment --without development test` flags of older versions of this guide. Bundler deprecated those flags because it will stop remembering them. An instance installed with them can record the same settings the current way, once, with `bundle config set --local deployment 'true'` and `bundle config set --local without 'development test'`.

Check the queries stored in the database, migrate it, and check them again:
```bash
$ bundle exec rake queries:check RAILS_ENV="production"
$ bundle exec rake db:migrate RAILS_ENV="production"
$ bundle exec rake queries:check RAILS_ENV="production"
```

The queries created through the screen (`Informativos` > `Consultas`) belong to your instance, and the repository cannot test them. `queries:check` runs each of them against the current schema and lists the ones that fail. A query that fails only in the second run was broken by a migration that renamed or dropped a column, and will fail the next time someone opens the report or the notification fires. Fix it in the same screen. The task exists since version 7.15.35.

Compile the assets:
```bash
$ bundle exec rake assets:clean assets:precompile RAILS_RELATIVE_URL_ROOT=/sapos RAILS_ENV="production"
```

`RAILS_RELATIVE_URL_ROOT` is the sub-URI of the instance, the `RackBaseURI` of its Apache block. With another prefix, the compiled stylesheets point to images that do not exist. No Node.js or Yarn is needed for this step, because the only JavaScript dependency ships in the committed `node_modules` folder. See [Explained quick install for production](Explained-quick-install-for-production) for why.

Restart SAPOS:
```bash
$ touch tmp/restart.txt
```