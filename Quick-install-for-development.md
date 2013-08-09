Precondition: Git and Ruby 1.9.3
```
1. git clone git@github.com:gems-uff/sapos.git
```
```
2. cd sapos
```
```
3. bundle install --without staging production
```
```
4. rake db:setup
```
```
5. rails server
```
Postcondition: Access http://0.0.0.0:3000 using "admin@change.me" user and "admin" password