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
# Start Postgresql service
sudo service postgresql start

# Create roles and admins
sudo -u postgres createuser -s admin
sudo -u postgres psql -c "ALTER USER admin WITH PASSWORD 'password';" && \
sudo -u postgres createdb -O admin podbase
sudo -u postgres createdb -O admin podbasetest

exit # Now log out of `postgres`.
```

A great tutorial on how to set up Postgres properly, if these instructions fail, can be found here: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-14-04

### Setting up .env
```bash
$ touch .env
$ echo "PG_DB_TEST=podbasetest" >> .env
$ echo "PG_DB=podbase" >> .env
$ echo "PG_USER=admin" >> .env
```
