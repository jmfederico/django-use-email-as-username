.. :changelog:

History
-------

1.5.0 (2026-12-14)
++++++++++++++++++

* Drop support for Python 3.8, 3.9, and 3.10
* Drop support for Django 3.2, 4.0, 4.1, 4.2, 5.0, and 5.1
* Add tests for Python 3.14 and 3.15
* Add tests for Django 6.0 and 6.1
* Fix the Django 5.2 test env, which was installing Django 5.1

1.4.0
++++++++++++++++++

* Drop support for Python 3.5 and 3.6
* Compatible with Django 4.2
* Replace Poetry with PDM

1.3.0
++++++++++++++++++

* Add tests for Python 3.11
* Compatible with Django 4.1


1.2.0
++++++++++++++++++

* Add tests for Python 3.9
* Remove support for deprecated Python 3.4
* Compatible with Django 3.1
* Upgrade build system to poetry-core>=1.0.0
* Remove dependencies version ceiling
* Fix "django40 warning: django.utils.translation.ugettext_lazy() is deprecated"
* Add tests for Django 3.2
* Add tests for Django 4.0
* Add tests for Python 3.10

1.1.2
++++++++++++++++++

* Fix distributed build - remove extra unnecessary files.

1.1.1 (2020-02-10)
++++++++++++++++++

* Fix `KeyError: 'skip checks'` error `[#5] <https://github.com/jmfederico/django-use-email-as-username/issues/5>`_

1.1.0 (2020-01-15)
++++++++++++++++++

* Add tests for Python 3.8
* Compatible with Django 3.0

1.0.2 (2019-07-07)
++++++++++++++++++

* Format code with Black
* Fix tests for Django 1.11
* Add tests for Django 2.2

1.0.1 (2018-12-30)
++++++++++++++++++

* Add tests for Python 3.7
* Add tests for Django 2.1
* Remove Pipenv
* Change packaging and dependency manager to Poetry

1.0.0 (2018-02-18)
++++++++++++++++++

* First release on PyPI.
