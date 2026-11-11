## Questions Sumary

* [Can I use any other database engine than SQLite?](#wiki-db-engine)
* [Can I have more than you instance of the project in the same machine?](#wiki-more-instance)
* [Can I use an external smtp server to send e-mails?](#wiki-external-smtp)

## Questions

### <a name="db-engine"/>Can I use any other database engine than SQLite?
Yes: MariaDB/MySQL, which is what we suggest for production. SAPOS runs on two engines, SQLite and MariaDB/MySQL, and the file `config/database.yml` tells which one each environment uses. Create it from `config/database.yml.example`, which ships SQLite in every environment and ends with a commented MariaDB/MySQL block for production. [Explained quick install for production](Explained-quick-install-for-production) shows how to fill it. The MariaDB/MySQL driver, `mysql2`, is already in the `production` group of the `Gemfile`.

Other engines, such as PostgreSQL, are not supported. The queries and notifications created through the screens run through code that only knows SQLite and MySQL (`Query.run_read_only_query` in `app/models/query.rb`), and the `Gemfile` declares no driver for any other engine.

### <a name="more-instance"/>Can I have more than you instance of the project in the same machine?
Yes, but you should edit the file `config/initializers/session_store.rb` and give new names to the cookies in a way that they will not conflict with the other instance of the project.

### <a name="external-smtp"/>Can I use an external smtp server to send e-mails?

Yes (thanks to Guilherme Nasseh)! In this case, please, edit the file config/environments/production.rb changing config.action_mailer.delivery_method to `:smtp`, commenting config.action_mailer.sendmail_settings and adding config.action_mailer.smtp_settings with the following configuration (with `:sendmail` left in place, Rails ignores the `smtp_settings`):

```
config.action_mailer.delivery_method = :smtp
config.action_mailer.default_url_options = { :host => 'www.foo.com/sapos' }
#config.action_mailer.sendmail_settings = { :arguments => '-i -f "SAPOS <sapos@www.foo.com>"', :location => '/usr/sbin/sendmail' }

config.action_mailer.smtp_settings = {
        address: "smtp.bar.com",
        port: 587,
        domain: "www.foo.com",
        authentication: "plain",
        enable_starttls_auto: true,
        user_name: ENV["email"],
        password: ENV["password"]
}
```
Obs.: remember to replace www.foo.com by the SAPOS server domain, smtp.bar.com by the SMTP server, and email/password by your SMTP authentication data.