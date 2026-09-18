Precondition: previous release of SAPOS installed

Go to the SAPOS directory (/usr/local/sapos in this example):
```bash
$ cd /usr/local/sapos
```

Get new versions from Git:
```bash
$ git fetch
```

Remove local changes to db/schema.rb:
```bash
$ git checkout db/schema.rb
```

Save other local changes in the stash:
```bash
$ git stash
```

Check-out the desired version (4.4.0 in this example)*:
```bash
$ git checkout 4.4.0
```
*Obs 1.: If you are using a version < 4.0.0 and are willing to upgrade to a newer version, you will have to migrate first to version 4.0.0-migration before migrating to the desired version.

*Obs 2.: Make sure to check the [requirements](Explained-Quick-install-for-production#requirements) of the version you intent to install.


Restore local changes from stash:
```bash
$ git stash apply
```

Install new gems:
```bash
$ bundle install --deployment --without development test
```

Migrate the database:
```bash
$ bundle exec rake db:migrate RAILS_ENV="production"
```

Compile the assets:
```bash
$ bundle exec rake assets:clean assets:precompile RAILS_RELATIVE_URL_ROOT=/sapos RAILS_ENV="production"
```

No Node.js or Yarn is needed for this step: the only JavaScript dependency ships in the committed `node_modules` folder. See [Explained quick install for production](Explained-quick-install-for-production) for why.

Restart SAPOS:
```bash
$ touch tmp/restart.txt
```