Precondition: Git and Ruby 3.2.5
```bash
$ git clone https://github.com/gems-uff/sapos.git
```
```bash
$ cd sapos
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