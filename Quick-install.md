Precondition: Git and Ruby in the version named by the repository's [`.ruby-version`](https://github.com/gems-uff/sapos/blob/main/.ruby-version) (the `Gemfile` refuses any other series)
```bash
$ git clone https://github.com/gems-uff/sapos.git
```
```bash
$ cd sapos
```
```bash
$ bundle config set --local without production
```
```bash
$ bundle install
```
```bash
$ cp config/database.yml.example config/database.yml
```
```bash
$ rake db:setup
```
```bash
$ rails server
```
Postcondition: Access http://0.0.0.0:3000 using `admin@change.me` user and `admin` password

If you want a more detailed information about these steps go to [Explained Quick install for development](Explained-Quick-install-for-development).