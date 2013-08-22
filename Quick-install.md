Precondition: Git and Ruby 1.9.3
```bash
$ git clone git@github.com:gems-uff/sapos.git
```
```bash
$ cd sapos
```
```bash
$ bundle install --without staging production
```
```bash
$ rake db:setup
```
```bash
$ rails server
```
Postcondition: Access http://0.0.0.0:3000 using `admin@change.me` user and `admin` password

If you want a more detailed information about these steps go to [Explained Quick install for development](wiki/Explained-Quick-install-for-development).