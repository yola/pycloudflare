pycloudflare
============


|Build Status|

A Python client for CloudFlare API v4.

It provides two levels of integration against the CloudFlare API:

#. A low level API, with one method per API endpoint
   (``pycloudflare.services``).
#. A high level ORM API (``pycloudflare.models``).

Only a subset of the CloudFlare API is currently supported:

* Users
* Zones
* Zone Settings
* DNS Records
* Page Rules
* User creation & authentication through CloudFlare's partner-facing
  Host API.

Usage
-----

Get all our zones at CloudFlare

.. code:: python

    >>> cf = CloudFlareService(api_key, email)
    >>> for domain in cf.get_zones():
    >>>     print domain['name'], domain['id']


Testing
-------

Install development requirements::

    pip install -r requirements.txt

Tests can then be run by doing::

    pytest

.. |Build Status| image:: https://travis-ci.org/yola/pycloudflare.svg?branch=master
   :target: https://travis-ci.org/yola/pycloudflare
