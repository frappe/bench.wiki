This short instruction explains how to get your Mac OS X machine to be a development platform for Frappe and ERPNext as well as showing how to install Frappe in Developer Mode.

Attention, this gives you more control about what is happening but is harder than the installer. However this is setting up a development framework rather than a quick test of frappe framework. So if you want to try out ERPNext development maybe consider the vagrantfile or the automated setup, if you want a real development machine, consider this tutorial. You are highly recommended to start with a fresh machine here unless you are a mac wizard in which case you won't need this instruction to begin with...

This works best with a clean setup / install.

## Install Pre-requisites

### Homebrew

Any development on a Mac starts with a [Homebrew install](https://brew.sh).

```sh
$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

(check the brew.sh homepage for the latest script). Homebrew will also install `XCode Command Line Tools`. If you are unable to install it via the homebrew script, you can download command line tools from the Apple Developer Website

[https://developer.apple.com/download/more/](https://developer.apple.com/download/more/)

### Install Python 3

MacOS (upto 10.4) comes with Python 2 as the default, so its best to install Python 3, which is the latest and greatest python

```sh
$ brew install python3
```

Troubleshooting: Homebrew Error and Installation of Python 3

Depending on if you had installed either Homebrew or Python in the past you may be missing a few folders. You'll need to create them and set their permissions.

```sh
$ sudo mkdir -p /usr/local/Frameworks /usr/local/sbin
$ sudo chown -R $(whoami) /usr/local/Frameworks /usr/local/sbin
```
Even though Python 3 may be installed, you may also need to link it properly.

```sh
$ brew link python3
```

### Install MariaDB and Redis

Frappe requires MariaDB as the default database backend and Redis for caching.

```sh
$ brew install mariadb redis
```
Start MySQL by 

```sh
$ mysql.server start
```

Setup your default MariaDB passwords using the `mysql_secure_installation` utility. Just follow the prompts to set your default root password

```sh
$ mysql_secure_installation
```

### Installing Node

Frappe (version 11) uses Node v10 so you can manage your node installs using the awesome [Node Version Manager (nvm)](https://github.com/creationix/nvm)

```sh
$ curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.11/install.sh | bash
```

Then install Node v10

```sh
$ nvm install v10
```

## Setting up Frappe Bench

#### Set up your development folder (if you haven't already):

To keep your User folder clean, it is a good practice to create a development folder first:

```sh
$ mkdir Dev
$ cd Dev
```
From inside your Dev folder we will create your Frappe project folder and clone the bench-repo into it:

```sh
$ mkdir frappe
$ cd frappe
$ git clone https://github.com/frappe/bench bench-repo
```

#### Activate Bench Inside a Python 3 Virtual Environment:

Create a virtual environment for Bench (Python 3) so that it does not interfere with the default Python install that comes with MacOS

```sh
$ virtualenv bench-env --python /usr/local/bin/python3
$ source bench-env/bin/activate
```

> Note: You will have to activate `bench-env` every time you want to use the `bench` command.

Install bench in the environment:

```sh
$ sudo pip install -e bench-repo
```

#### Create a new Bench

```sh
$ bench init frappe-bench --python /usr/local/bin/python3
```

#### Download ERPnext

Move into the frappe-bench folder and install the develop branch of ERPNext

```sh
$ cd frappe-bench
$ bench get-app erpnext
```

#### Check my.cnf

Open `my.cnf` and add or make sure there is the following required code. You can use nano or whatever editor is installed like atom.

```sh
$ nano /usr/local/etc/my.cnf 
```

Required code:

```yml

[mysqld]
character-set-client-handshake = FALSE
character-set-server = utf8mb4
collation-server = utf8mb4_unicode_ci

[mysql]
default-character-set = utf8mb4

```

## Start up bench and Install a new site

Since we are in a development (and not a production) environment we will need to start-up Bench manually:

```sh
$ bench start
```

## If all goes well, that tab will be taken over running bench. 

## NOTE: DO NOT CLOSE THE TAB RUNNING BENCH MANUALLY. 
To shut down bench properly, press `ctrl-c`. Closing the tab to try to stop bench may result in bench getting stuck and not starting back up until you restart your computer.

#### Leave the `Running Bench` tab open and open another Terminal tab `command-t`.

#### Install New Site 
With 2 tabs open, one running Bench and our new tab, we will use our new tab to create our new site. From inside our new tab in our `frappe-bench` folder

```sh
$ bench new-site site1.local
```

#### Troubleshooting: New Site Errors

If you have made a site in the past or you tried and it failed, you may get an error claiming the database already exists:

```sh
bench/apps/frappe/frappe/database/mariadb/setup_db.py”, line 43, in setup_database
   raise Exception(“Database %s already exists” % (db_name,))
Exception: Database _1bd3e0294da19198 already exists
```

To fix this, we will need to retry the command with the `--force` parameter added:

```sh
$ bench new-site site1.local --force
```

#### Edit hosts file to enable viewing your new local site in your browser:
Open your host file `/etc/hosts` and add a link so you can view your site in your local browser.

```sh
$ sudo nano /etc/hosts
```

Add the following, then save and close the file:
```
127.0.0.1 site1.local
```

#### Install ERPnext into your new site:
Next, let's install ERPnext into our default site (assuming you want ERPnext...)

```sh
$ bench install-app erpnext
```

#### Enable Developer Mode via Site Config

Open up site_config.json and enable the developer mode:

```sh
$ sudo nano sites/site1.local/site_config.json
```

Add `"developer_mode": 1` inside of the brackets and leave the other information alone. Take care to make sure your commas are in the right place and there is no trailing comma on your last entry. Here is an example of what the contents of the file should look something like this (DO NOT change your db_name or db_password):
```sh
	{
	 "db_name": "1bd3e0294d", 
	 "db_password": "jfhgsdfjgh35h34j",
	 "developer_mode": 1
	}
```

Now save and exit that file and run `bench update` for that change to take affect

```sh	
$ bench update
```

## Troubleshooting: `bench update` Errors

1. You may see an update issue and need to do a bench update reset command:

```sh	
$ bench update --reset
```
2. You may run into an error for Yarn install. Currently, your best option is to designate what branch you are on.

```sh	
$ bench switch-to-branch version-12 frappe erpnext
$ bench update --reset
```

3. If you still cannot run `bench update` without errors, chances are there is a rogue untracked file somewhere. Try this:

```sh
$ cd apps/frappe
$ git status
```

If you see an untracked file like this:

```sh
Untracked files:
  (use "git add <file>..." to include in what will be committed)

	patches.txt

nothing added to commit but untracked files present (use "git add" to track)
```

Unfortunately, neither the `bench update --reset` `git reset --hard` or `git stash` commands that they recommend seem to work. So just remove it, and try running `bench update` again:

```sh
$ rm patches.txt
$ cd ../../
$ bench update
```

## Open your browser and enjoy

Navigate to URL: `http://site1.local:8000/#login` or `localhost:8000`
