* Install virtualenv

<pre>
sriram@ubuntu:/space$ sudo pip install virtualenv
[sudo] password for sriram: 
Downloading/unpacking virtualenv
  Running setup.py egg_info for package virtualenv
    
    warning: no previously-included files matching '*' found under directory 'docs/_templates'
    warning: no previously-included files matching '*' found under directory 'docs/_build'
Installing collected packages: virtualenv
  Running setup.py install for virtualenv
    
    warning: no previously-included files matching '*' found under directory 'docs/_templates'
    warning: no previously-included files matching '*' found under directory 'docs/_build'
    Installing virtualenv script to /usr/local/bin
    Installing virtualenv-2.7 script to /usr/local/bin
Successfully installed virtualenv
Cleaning up...

</pre>


* Create a virtual environment

<pre>
sriram@ubuntu:/space$ virtualenv venv
New python executable in venv/bin/python
Installing setuptools, pip, wheel...done.
sriram@ubuntu:/space$ 
</pre>

* Activate the virtual environment

<pre>
sriram@ubuntu:/space$ cd venv/
sriram@ubuntu:/space/venv$ source bin/activate
(venv)sriram@ubuntu:/space/venv$ 
</pre>

* Install Django (You can also specify the version of django as `pip install django===1.8.4`)

<pre>
(venv)sriram@ubuntu:/space/venv$ pip install django
Collecting django
/space/venv/local/lib/python2.7/site-packages/pip/_vendor/requests/packages/urllib3/util/ssl_.py:90: InsecurePlatformWarning: A true SSLContext object is not available. This prevents urllib3 from configuring SSL appropriately and may cause certain SSL connections to fail. For more information, see https://urllib3.readthedocs.org/en/latest/security.html#insecureplatformwarning.
  InsecurePlatformWarning
  Downloading Django-1.8.4-py2.py3-none-any.whl (6.2MB)
    100% |████████████████████████████████| 6.2MB 26kB/s 
Installing collected packages: django
Successfully installed django-1.8.4
/space/venv/local/lib/python2.7/site-packages/pip/_vendor/requests/packages/urllib3/util/ssl_.py:90: InsecurePlatformWarning: A true SSLContext object is not available. This prevents urllib3 from configuring SSL appropriately and may cause certain SSL connections to fail. For more information, see https://urllib3.readthedocs.org/en/latest/security.html#insecureplatformwarning.
  InsecurePlatformWarning
(venv)sriram@ubuntu:/space/venv$ 
</pre>




