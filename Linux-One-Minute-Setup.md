## One Minute Setup Guide
This is a simple and fast guide to correctly set the environment, **on a Linux machine**, to get you going with our plataform, so you can develop and contribute.

You shall move on to others guides and/or tutorials, if you want to know the features of our plataform, as soon as you finish this guide.

With no futher delay, let us proceed!

## Requirements
To make this tutorial quick, we'll assume that you already have the following features installed on your machine:
* MySQL (which can be installed via apt)
 * Packages required: libmysqlclient-dev and libmysqlclient18
* RVM (which installation guide lies on its [own website](https://rvm.io/rvm/install))
 * We recommend that you **do not** install RVM as root!
 * **Note:** The Ruby version used in this project is **1.9.3**. Therefore is **_mandatory_** to have it installed in your RVM.

And, last but not least,
* Git (which also can be installed via apt by the package name _git-core_)

With that said, we can proceed smoothly. :)

## Configuring
First of all, clone the project by executing:

```bash
$ git clone git@github.com:gems-uff/sapos.git
```
Then, make a file named `.rvmrc`. Edit it and write the following line on it:
```bash
rvm use 1.9.3@sapos --create
```
The `.rvmrc` file will be executed everytime you access the project folder. The code above select the Ruby version and the Gemset which will be used. The `--create` flag will make the rvm create the Gemset `sapos` if it does not exist in your machine.
This will assure that you'll be using the correct Ruby version and Gemset everytime you access the project's folder.

Then, the next step is setting up the database. For this step of the configuration go to the `config` folder on the project root. 

There you'll find a file named `database.yml.example`. Copy and paste it **in the same folder**, and renaming the new file to `database.yml`.