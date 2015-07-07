# Installation on OS X
Mac OS X includes many BSD tools, making it a great environment for software development.  [Homebrew](http://brew.sh/) provides the stuff Apple doesn't.

## Prerequisites

Development on OS X requires the command-line tools from [Xcode](https://developer.apple.com/xcode/), Apple's free toolset for building apps.  You can start installing them by running ``xcode-select --install`` in Terminal.

[Homebrew](http://brew.sh/) is useful for installing additional packages, such as a later version of ``git`` and Python 3.4.  See the [Homebrew homepage](http://brew.sh/) for the one-line Homebrew installer.  ``brew doctor`` is useful for diagnosing issues.

Python 2.7 can be installed with ``brew install python``, and Python 3.4 with ``brew install python3``.  The python packages include pip (``pip3`` with Python 3.4), which then can be used to install [virtualenv](https://virtualenv.pypa.io/en/latest/) (``pip install virtualenv``) and [virtualenvwrapper](http://virtualenvwrapper.readthedocs.org/en/latest/) (``pip install virtualenvwrapper``).

[PostgreSQL](http://www.postgresql.org) can be tricky to install and configure.   The [PostgreSQL OS X page](http://www.postgresql.org/download/macosx/) documents installation methods. Homebrew can install the latest PostgreSQL with ``brew install postgres``, which includes the server, client, and libraries needed by the project.  There are additional steps needed to get PostgreSQL running.  Read the instructions printed after installation, or run ``brew info postgres`` to print them again.

You'll need to be careful when upgrading between major versions - you'll need to export databases with tools from the old version, install the new tools, then import databases with the new tools.  You may want to ``brew pin postgres`` to avoid unexpected upgrades, or install a slightly older version (``brew tap homebrew/versions; brew install postgres93``).  

[Memcached](http://memcached.org) server and libraries can be installed with ``brew install libmemcached memcached``.  If you have trouble install pylibmc, you may need to specify the homebrew folder, such as ``LIBMEMCACHED=/usr/local pip install pylibmc``.

## Sample installation

Here's the output from a sample installation of the project:

```bash
$ cd ~/src
$ git clone git@github.com:jwhitlock/web-platform-compat.git
Cloning into 'web-platform-compat'...
...
Checking connectivity... done.
$ cd web-platform-compat
$ mkvirtualenv wpc
New python executable in wpc/bin/python2.7
Also creating executable in wpc/bin/python
Installing setuptools, pip...done.
(wpc)$ pip install -r requirements.txt -r requirements.dev.txt
Downloading/unpacking https://github.com/jwhitlock/drf-json-api/archive/v0.1d.zip (from -r requirements.txt (line 21))
...
Successfully installed Django MarkupSafe Jinja2 jingo djangorestframework Markdown django-filter six django-extensions django-simple-history dj-database-url nose django-nose mock gunicorn psycopg2 static3 dj-static pytz pylibmc django-pylibmc django-pylibmc-sasl billiard amqp anyjson kombu celery django-mptt django-sortedm2m drf-cached-instances requests django-cors-headers Pygments Sphinx docutils py virtualenv tox mccabe pep8 pyflakes flake8 pep257 flake8-docstrings check-manifest pyroma Werkzeug gnureadline ipython ipdb sqlparse django-debug-toolbar coverage docopt PyYAML coveralls drf-json-api
Cleaning up...
(wpc)$ export DJANGO_DEBUG=1
(wpc)$ ./manage.py syncdb
Operations to perform:
  Synchronize unmigrated apps: sortedm2m, mptt, corsheaders, simple_history, debug_toolbar, django_extensions, rest_framework
...
You have installed Django's auth system, and don't have any superusers defined.
Would you like to create one now? (yes/no): yes
Username (leave blank to use 'john'): john
Email address: john@factorialfive.com
Password: 
Password (again): 
Superuser created successfully.
(wpc)$  ./manage.py runserver
Performing system checks...

System check identified no issues (0 silenced).
February 13, 2015 - 21:12:01
Django version 1.7.1, using settings 'wpcsite.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CONTROL-C.
...
(CTRL-C to cancel)
(wpc)$ make qa
flake8 .
coverage erase
coverage run --source webplatformcompat,tools setup.py test
running test
running egg_info
...
webplatformcompat/static/js/browse.js is OK.

webplatformcompat/static/js/webplatformcompat.js is OK.
(wpc)$ make test # to just run tests