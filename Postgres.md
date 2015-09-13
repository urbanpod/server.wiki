### Installing PostGres
Linux:
``` bash
$ sudo apt-get update
$ sudo apt-get install postgresql postgresql-contrib build-essential
$ sudo apt-get install pgadmin3 # handy GUI for beginners
```

OSX:
``` bash
$ brew doctor #Get Homebrew
$ brew update
$ brew install postgres
$ mkdir -p ~/Library/LaunchAgents
$ ln -sfv /usr/local/opt/postgresql/*.plist ~/Library/LaunchAgents
$ launchctl load ~/Library/LaunchAgents/homebrew.mxcl.postgresql.plist
```


### Setting up a database
```bash
$ USER=$(whoami)
$ sudo -u $USER createuser -s admin # Create superuser called admin
$ sudo -u $USER createdb -O admin podbase # Create database named podbase owned by admin
$ sudo -u $USER createdb -O admin podbasetest 
```

### Setting up .env
```bash
$ touch .env
$ echo "PG_DB_TEST=podbasetest" >> .env
$ echo "PG_DB=podbase" >> .env
$ echo "PG_USER=admin" >> .env
```