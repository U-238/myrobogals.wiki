# Developing myRobogals on OSX (Updated Instructions)

Here's how to install a local development copy of myRobogals on Mac OS X.

## Current Versions
Python: 2.7.13

Django: 1.7.11

## Installing homebrew
Install homebrew in terminal:

`/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

Update homebrew:

`brew update`

## Installing mySQL
Install mySQL through homebrew

`brew install mysql`

Start the mySQL service after installation:

`sudo mysql.server start`

Setup your local mySQL database. It is recommended to create a password for the database and database name to be **myrobogals**, and remember that password as it will be needed to get Django working with mySQL

`mysql_secure_installation`

Importing mySQL sample database. You will be prompted to enter your password

`mysql -u root -p myrobogals < myrobogals.sql`

## Updating the Database
This is an optional step to install Sequel Pro to be able to view our mySQL database entries on localhost. First, start off my downloading Sequel Pro from <https://sequelpro.com/> and add it into your Applications folder.

Open the program and under QUICK CONNECT click SOCKET:
> Name: localhost

> Username: root

> Password: (defined above)

> Database: myrobogals

Click connect. After it's connected to the database, go to the top menu and navigate to User Accounts... Down in the bottom right, click the + symbol to create a new account. Make the username myrobogals and password to something. Then click on schema privileges and grant myrobogals user to have access to everything, then click apply.

## Setting up Python and Django
Install Python 2.7.13 using homebrew

`brew install python`

Link python to homebrew

`brew link python`

Install virtualenv

`pip install pyenv-virtualenv`

Create a new directory for your virtual environment

`mkdir venv`

Create your virtual environment

`virtualenv venv`

Run the virtual environment

`. venv/bin/activate`

Go to the cloned myRobogals directory and type:

`pip install -r requirements.txt`

Create a copy of settings.py.sample and rename it to settings.py

Open up the file and change the ROBOGALS_DIR to your working directory. Next, scroll down to DATABASES and change the password to the same one you made it previously in Sequel Pro. Then finally type in Terminal:

`python manage.py runserver`

The development server will now be running on <http://127.0.0.1:8000/> - click there and you'll see your very own local copy of myRobogals.

## Troubleshooting
### Insufficient Permissions in Folder
Sometimes there might be permissions issue with the mySQL database. When trying to start up mySQL for the first time. To check if this is the case, change the directory to where mysql is installed.

`cd /usr/local/var/mysql/`

Check permissions in that folder.

`ls -la`

If _mysql doesn't own everything in that folder, use the following commands to change ownership:

`chown -R _mysql .`

`sudo chown -R _mysql .`