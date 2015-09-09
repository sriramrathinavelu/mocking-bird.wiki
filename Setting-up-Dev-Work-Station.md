This covers setting up the workstation for Debian based machine like ubuntu.

## Database

* Apache Cassandra

### Install Apache Cassandra

* Install OpenJDK 7

<pre>
sudo apt-get install openjdk-7-jre
sudo apt-get install openjdk-7-jdk
</pre>

* Check if java is installed correctly using command

<pre>
java -version
</pre>

* For developmental setup download Datastax Cassandra Community Edition or even Apache Cassandra should suffice

* After installation check if cqlsh connects to your cluster


## Setting Up Environment

* Install Python Dev

<pre>
sudo apt-get install python-dev
</pre>


* Install virtualenv

<pre>
sriram@ubuntu:/space$ sudo pip install virtualenv
</pre>

Note: If pip is not installed in the machine, install pip using the command <pre>sudo apt-get install python-pip</pre> . This will install a old version of pip. Please update it to the latest pip version with command 

<pre>
pip install --upgrade pip
</pre>

* Create a virtual environment

<pre>
sriram@ubuntu:/space$ virtualenv venv
</pre>

* Activate the virtual environment

<pre>
sriram@ubuntu:/space$ cd venv/
sriram@ubuntu:/space/venv$ source bin/activate
(venv)sriram@ubuntu:/space/venv$ 
</pre>

## Check out the code

> Make sure you check out the code while you are in the virtual base directory.

<pre>
(venv)sriram@ubuntu:/space/venv$ git clone git@github.com:sriramrathinavelu/mocking-bird.git
</pre>

If you get an error "git command not found" please install git using the command <pre>sudo apt-get install git</pre>

If you get a permission denied error, you will have to generate public keys and update the github ssh keys or clone your own repository. you can find help on this topic online

## Installing Python Components

You can either install it the easier way or if you feel like you are having lot of time to spend on installation feel free to install it the normal way. 

### Easier way

* You can install all of the python components with a single command

<pre>
$ cd mocking-bird
$ pip install -r requirements.txt
</pre>

### Normal way

* Install Django (You can also specify the version of django as `pip install django==1.8.4`)

<pre>
(venv)sriram@ubuntu:/space/venv$ pip install django
</pre>

* We are using cassandra as our backend and django ORM needs django-cassandra package to talk with cassandra. Make sure Apache Cassandra is installed

<pre>
(venv)sriram@ubuntu:/space/venv$ pip install django-cassandra-engine
</pre>

* We are using scrapy to scrap questions from certain websites. Though not essential, it is recommended to replicate few test cases

<pre>
(venv)sriram@ubuntu:/space/venv$ pip install scrapy
</pre>

* We need Beautiful Soup to extract questions from the scraped web pages

<pre>
(venv)sriram@ubuntu:/space/venv$ pip install beautifulsoup
</pre>

* simple json to convert text to json format

<pre>
(venv)sriram@ubuntu:/space/venv$ pip install simplejson
</pre>

* We need django-websocket-redis to support websockets

<pre>
(venv)sriram@ubuntu:/space/venv$ pip install django-websocket-redis
</pre>

* Install wsaccel and hiredis which are needed django-websocket-redis
<pre>
(venv)sriram@ubuntu:/space/venv$ pip install wsaccel
(venv)sriram@ubuntu:/space/venv$ pip install hiredis
</pre>

* We use django-compressor to compress javascript in the html file

<pre>
(venv)sriram@ubuntu:/space/venv$ pip install django_compressor
</pre>

* We use pytz to infer the client's timezone
<pre>
(venv)sriram@ubuntu:/space/venv/mocking-bird$ pip install pytz
</pre>

* CQLSH - Cassandra Query Language client
<pre>
(venv)sriram@ubuntu:/space/venv/mocking-bird$ pip install cqlsh
</pre>

## Others

* Redis

<pre>
sudo apt-get install redis-server
</pre>

After installation check if redis works using the command

<pre>
redis-cli PING
</pre>

and expect the output <pre>PONG</pre>

## Preparing to Launch

* Please run devSetup.sh in mocking-bird folder to prepare the environment

<pre>
$ cd mocking-bird
$ ./devSetup.sh
$ source ~/.bashrc
</pre>

This should create a file by name bashenv.inc in the same directory

* If the database is in a clean state, then we need to create our models in the database. 

<pre>
python manage.py syncdb
python manage.py sync_cassandra
</pre>

* You can start the development server using the command

<pre>
python manage.py runserver
</pre>

This typically listens only to the loopback interface. If you want to expose it to the network use

<pre>
python manage.py runserver 0.0.0.0:8000
</pre>

## Npm

Npm is a package manager and has many utilities for making development easier. We use it mainly to build, minify, compress files like sass javascript and html. But we need nodejs before we could install npm.

* Install nodejs

<pre>
$ sudo apt-get install nodejs
</pre>

* This installs nodejs but npm expects the command node to execute nodeJs. So we create a symlink that points nodejs to node

<pre>
$ sudo ln -s /usr/bin/nodejs /usr/bin/node
</pre>

* Install npm

<pre>
$ curl -L --insecure https://www.npmjs.org/install.sh | bash
</pre>

Note: With npm installed you can update nodejs to the latest version using the commands
<pre>
sudo npm cache clean -f
sudo npm install -g n
sudo n stable
</pre>

* Install gulp and it's components

<pre>
$ sudo npm install gulp -g
$ sudo npm install node-sass -g
$ sudo npm install -g browser-sync --save-dev
</pre>

* Build

<pre>
$ cd mockingsite
$ gulp run
</pre>

You should be able to access the UI from the URL

## Uwsgi and Nginix

These are the production settings. If you are looking to just set up a development environment you can ignore these instructions

* Install nginx

<pre>
sudo apt-get install nginx
</pre>

Note: this will install a old version of nginx, so we need to update it to the version>1.5 for websockets to work. Since the debian stable distribution doesn't support nginx > 1.5 now, we will use debian backports to move to a newer version

* Updating Nginx

<pre>
$ echo "deb http://ftp.de.debian.org/debian/ wheezy-backports main contrib non-free" >> /etc/apt/sources.list
$ sudo aptitude update
$ sudo aptitude -t wheezy-backports install nginx
</pre>

Note: After upgrading make sure nginx has a version > 1.5

* Please run prodSetup.sh in mocking-bird folder to prepare the environment

<pre>
$ cd mocking-bird
$ ./prodSetup.sh
$ source ~/.bashrc
</pre>

* Set up nginx by symlinking it's config file

$ sudo ln -s $MOCKINGBIRDPATH/mockingsite/mockingsite_nginx.conf /etc/nginx/sites-enabled/

* Start nginx server

$ sudo /etc/init.d/nginx start

* Start supervisord from mockingsite folder

$ cd mockingsite
$ supervisord

## Setting up DataStax Cassandra Enterprise Edition

* Follow the link "http://docs.datastax.com/en/datastax_enterprise/4.7/datastax_enterprise/install/installDEBdse.html"