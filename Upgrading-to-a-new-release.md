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

If you are using a version < 4.0.0 and are willing to upgrade to a newer version, you will have to migrate the database at the version 4.0.0-migration before checking-out the desired version
```bash
$ git checkout 4.0.0-migration
$ bundle exec rake db:migrate RAILS_ENV="production"
```

Check-out the desired version (4.0.0 in this example):
```bash
$ git checkout 4.0.0
```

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
$ bundle exec rake assets:clean assets:precompile RAILS_ENV="$2"
```

Restart SAPOS:
```bash
$ touch tmp/restart.txt
```