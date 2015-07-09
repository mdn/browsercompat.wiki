# Installation on OS X
Mac OS X includes many BSD tools, making it a great environment for software development.  [Homebrew](http://brew.sh/) provides the stuff Apple doesn't.

## Prerequisites

Development on OS X requires the command-line tools from [Xcode](https://developer.apple.com/xcode/), Apple's free toolset for building apps.  You can start installing them by running ``xcode-select --install`` in Terminal.

[Homebrew](http://brew.sh/) is useful for installing additional packages, such as a later version of ``git`` and Python 3.4.  See the [Homebrew homepage](http://brew.sh/) for the one-line Homebrew installer.  ``brew doctor`` is useful for diagnosing issues.

Python 2.7 can be installed with ``brew install python``, and Python 3.4 with ``brew install python3``.  The python packages include pip (``pip3`` with Python 3.4), which then can be used to install [virtualenv](https://virtualenv.pypa.io/en/latest/) (``pip install virtualenv``) and [virtualenvwrapper](http://virtualenvwrapper.readthedocs.org/en/latest/) (``pip install virtualenvwrapper``).

[PostgreSQL](http://www.postgresql.org) can be tricky to install and configure.   The [PostgreSQL OS X page](http://www.postgresql.org/download/macosx/) documents installation methods. Homebrew can install the latest PostgreSQL with ``brew install postgres``, which includes the server, client, and libraries needed by the project.  There are additional steps needed to get PostgreSQL running.  Read the instructions printed after installation, or run ``brew info postgres`` to print them again.

You'll need to be careful when upgrading between major versions - you'll need to export databases with tools from the old version, install the new tools, then import databases with the new tools.  You may want to ``brew pin postgres`` to avoid unexpected upgrades, or install a slightly older version (``brew tap homebrew/versions; brew install postgres93``).  

[Memcached](http://memcached.org) server and libraries can be installed with ``brew install libmemcached memcached``.  If you have trouble install pylibmc, you may need to specify the homebrew folder, such as ``LIBMEMCACHED=/usr/local pip install pylibmc``.

[jslint](https://www.npmjs.com/package/jslint) is used to optionally check javascript for quality issues.  If you are an [npm](https://www.npmjs.com) user, then you can install jslint yourself.  If not, `make install-jslint` will install it in your virtualenv without corrupting the rest of your system.

## Sample installation

Here's the output from a sample installation of the project, where Xcode and Homebrew have already been installed:

```bash
$ mkdir -p ~/src
$ cd ~/src
$ xcode-select --install
xcode-select: error: command line tools are already installed, use "Software Update" to install updates
$ brew doctor
Your system is ready to brew.
$ brew list  # Only showing important ones
git
libmemcached
memcached
postgresql
python
$ git clone git@github.com:jwhitlock/web-platform-compat.git
Cloning into 'web-platform-compat'...
...
Checking connectivity... done.
$ cd web-platform-compat
$ mkvirtualenv wpc
New python executable in wpc/bin/python2.7
Also creating executable in wpc/bin/python
Installing setuptools, pip...done.
(wpc)$ LIBMEMCACHED=/usr/local pip install `grep "^pylibmc" requirements.txt`
Collecting pylibmc==1.4.1
...
Successfully installed pylibmc-1.4.1
(wpc)$ pip install -r requirements.txt -r requirements-dev.txt
Collecting Django==1.7.7 (from -r requirements.txt (line 1))
...
Successfully installed Babel-1.3 PyYAML-3.11 Pygments-2.0.2 Sphinx-1.3.1 Werkzeug-0.10.4 alabaster-0.7.3 amqp-1.4.6 anyjson-0.3.3 billiard-3.3.0.19 celery-3.1.17 check-manifest-0.24 coverage-3.7.1 coveralls-0.5 django-allauth-0.19.1 django-cors-headers-1.0.0 django-debug-toolbar-1.3.0 django-mptt-0.7.1 django-pylibmc-0.6.0 django-pylibmc-sasl-0.2.4 django-sortedm2m-0.9.4 docopt-0.6.2 docutils-0.12 drf-cached-instances-0.3.0 flake8-2.4.0 flake8-docstrings-0.2.1.post1 gnureadline-6.3.3 ipdb-0.8 ipython-3.1.0 kombu-3.0.24 mccabe-0.3 oauthlib-0.7.2 parsimonious-0.6.2 pep257-0.5.0 pep8-1.5.7 py-1.4.26 pyflakes-0.8.1 pyroma-1.7 python-openid-2.2.5 requests-2.6.0 requests-oauthlib-0.4.2 snowballstemmer-1.2.0 sphinx-rtd-theme-0.1.7 sqlparse-0.1.14 tox-1.9.2 virtualenv-12.1.1
(wpc)$ export DJANGO_DEBUG=1
(wpc)$ ./manage.py syncdb
Operations to perform:
  Synchronize unmigrated apps: sortedm2m, mptt, corsheaders, simple_history, allauth, debug_toolbar, django_extensions, bcauth, rest_framework
...
You have installed Django's auth system, and don't have any superusers defined.
Would you like to create one now? (yes/no): yes
Username (leave blank to use 'john'): john
Email address: jwhitlock@mozilla.com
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
(wpc)$ make install-jslint  # Installs node and jslint in virtualenv
if [ -z "$VIRTUAL_ENV" ]; then echo "Run inside a virtualenv"; exit 1; fi
mkdir -p .node_src_tmp
...
npm install -g jslint
/Users/john/.virtualenvs/web-platform-compat/bin/jslint -> /Users/john/.virtualenvs/web-platform-compat/lib/node_modules/jslint/bin/jslint.js
jslint@0.9.1 /Users/john/.virtualenvs/web-platform-compat/lib/node_modules/jslint
├── exit@0.1.2
├── nopt@3.0.3 (abbrev@1.0.7)
├── readable-stream@1.0.33 (isarray@0.0.1, inherits@2.0.1, string_decoder@0.10.31, core-util-is@1.0.1)
└── glob@4.5.3 (inherits@2.0.1, inflight@1.0.4, once@1.3.2, minimatch@2.0.8)
(wpc)$ make qa
flake8 .
coverage erase
coverage run --source bcauth,mdn,webplatformcompat,tools setup.py test
running test
...
webplatformcompat/static/js/browse.js is OK.

webplatformcompat/static/js/webplatformcompat.js is OK.
(wpc)$ make test # to just run tests
nosetest --verbosity=1
...
Ran 547 tests in 39.455s

OK
Destroying test database for alias 'default'...
```