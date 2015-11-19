# Installation

If your system is already setup for development with:
* [Python](https://www.python.org) 2.7 or 3.4,
* [Django](https://www.djangoproject.com) 1.8,
* [PostgreSQL](http://www.postgresql.org) 9.2 or later, and
* [Memcached](http://memcached.org)

then the [basic installation docs](http://web-platform-compat.readthedocs.org/en/latest/installation.html) might be enough.  These pages are for the rest of us.

## OS-specific installation notes
* [Installation on OS X](Installation on OS X)
* [Installation on Ubuntu](Installation on Ubuntu)

## Python, Django, and other Python packages
Ideally, you should install:

- Python 2.7 and 3.4, with development packages
- pip, virtualenv, and virtualenvwrapper as system packages
- Production and development Python packages inside a virtualenv

The code is written for Python 2.7 and 3.4, using [Django's Python 3 porting strategy](https://docs.djangoproject.com/en/1.7/topics/python3/).  Production uses Python 2.7, but 3.4 appears to be the first 3.x version that is widely supported by 3rd-party software developers, and may become the only supported version.  We test Python 2.7 and 3.4 compatibility with [tox](http://tox.readthedocs.org/en/latest/), which can be run locally with ``tox``.  When commits are pushed to the GitHub repository, [TravisCI](https://travis-ci.org/jwhitlock/web-platform-compat) runs the tests using tox as well.

Linux distributions often split the runtime and development packages.  For example, there will be a ``python`` package that includes the Python executable and the standard library, and a ``python-dev`` package that includes the header files and linking libraries needed to build C-based Python libraries.  You'll need the development packages to build some of the packages used by the project.

[virtualenv](https://virtualenv.pypa.io/en/latest/) is recommended for this project, and Python development in general.  It creates a Python "virtual environment" that installs packages and executable
in a separate structure, keeping your base operating system clear of cruft and avoiding versions collisions between projects.  It is even possible to install non-Python code, such as [Node.js](https://nodejs.org/) into the virtual environment, to allow use of the growing ecosystem of node-based tools (such as [JSLint](https://www.npmjs.com/package/jslint)) without colliding with other projects.  It may also be useful to have two environments, a Python 2.7 and a Python 3.4 variant, to ease working on Python2/3 issues.

[virtualenvwrapper](https://bitbucket.org/dhellmann/virtualenvwrapper/) adds some scripts, such as `mkvirtualenv wpc` and `workon wpc`, that make it easy to work with virtualenv.

[pip](https://pip.pypa.io/en/latest/index.html) makes it easy to install Python packages.  When used normally, it install system-level packages.  Inside a virtualenv, it installs packages to the virtualenv.  The project uses the standard convention of a ``requirements.txt`` for required package definitions, which can be installed with ``pip install -r requirements.txt``.  Additional packages used for project development are installed with ``pip install -r requirements.dev.txt``.

## PostgreSQL and other database notes
Although the [Django ORM](https://docs.djangoproject.com/en/1.7/topics/db/models/) abstracts away most differences between database engines, there are some unavoidable differences that will cause Django using one database to behave slightly differently than another database.  If possible, you should use the same database in development as in production, and avoid many subtle bugs.

The beta server at https://browsercompat.herokuapp.com runs against [PostgreSQL](http://www.postgresql.org), version 9.3.3.  This version or later is recommended for local development.

## Memcached
[memcached](http://memcached.org/) is an in-memory cache that used to speed up sessions and read-access to the API.  It is fairly easy to run in the development environment as well.  [Django's cache framework](https://docs.djangoproject.com/en/1.7/topics/cache/) is used to provide an abstract cache interface, so an alternate cache engine like Redis could be substituted, with less side effects than using a different database engine.

## Redis
[Redis](http://redis.io/) is a newer caching engine, that adds support for richer data structures such as lists and sets.  It can be used as the Django cache, and is also suitable as the broker and results backend for Celery.

## Celery
[celery](http://www.celeryproject.org/) is a asynchronous task queue system, which the project uses for long-running tasks and to make web requests more responsive.  In production, we plan to add additional components, such as [RabbitMQ](http://www.rabbitmq.com/), to make celery run tasks asynchronously. In beta, we run Celery using Redis as the backend broker and result engine.  When running async, operations such as importing an MDN page will return faster, but won't be complete until a few seconds later.

In development, we default to "eager" mode, meaning that tasks run synchronously.  In eager mode, some operations will take longer, and the browser will wait until the operation is complete.