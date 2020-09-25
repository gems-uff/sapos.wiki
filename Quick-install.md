Precondition: Git and Ruby 2.7.x
```bash
$ git clone https://github.com/gems-uff/sapos.git
```
```bash
$ cd sapos
```
```bash
$ git checkout bugfixes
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

If you want a more detailed information about these steps go to [Explained Quick install for development](Explained-Quick-install-for-development).