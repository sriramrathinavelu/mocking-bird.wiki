This covers setting up the workstation for Debian based machine like ubuntu.

## Database

* Apache Cassandra

### Install Apache Cassandra



## Setting Up Python Components

* Install virtualenv

<pre>
sriram@ubuntu:/space$ sudo pip install virtualenv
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

## Check out the code

<pre>
(venv)sriram@ubuntu:/space/venv$ git clone git@github.com:sriramrathinavelu/mocking-bird.git
</pre>


