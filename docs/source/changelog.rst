.. _`changelog`:

=========
Changelog
=========

``django-todo`` issues are filed on `GitHub <https://github.com/kevinbowen777/django-todo/issues>`_, and each ticket number here corresponds to a closed GitHub issue.

All notable changes to this project will be documented in this file.

The format is based on `Keep a Changelog <https://keepachangelog.com/en/1.0.0/>`_, and this project adheres to `Semantic Versioning <https://semver.org/spec/v2.0.0.html>`_.

This project uses `towncrier <https://towncrier.readthedocs.io/>`_ for keeping
the changelog. DO NOT commit any changes to this file.

Backward incompatible (breaking) changes should only be introduced in major versions
with advance notice in the **Deprecations** section of releases.


..
    You should *NOT* be adding new change log entries to this file, this
    file is managed by towncrier. You *may* edit previous change logs to
    fix problems like typo corrections or such.
    To add a new change log entry, please see
    https://pip.pypa.io/en/latest/development/contributing/#news-entries
    but note that in toolbox the "news/" directory is named "changelog/".

.. towncrier release notes start

django-todo 0.3.11 (2026-12-08)
===============================

New features
------------

-  (`#664 <https://github.com/kevinbowen777/django-todo/664>`_): Add support for Python 3.15

-  (`#664 <https://github.com/kevinbowen777/django-todo/664>`_): Upgrade Django to 6.1.4


Security updated
----------------

- : Update django-allauth to 65.23.0

- : Update psycopg to 3.3.9


Contributor-facing changes
--------------------------

- : Update coverage to 7.17.5

- : Update djlint to 1.54.2

django-todo 0.3.10 (2026-11-11)
===============================

Security updated
----------------

-  (`#658 <https://github.com/kevinbowen777/django-todo/658>`_): Update django-allauth to 65.22.0

-  (`#658 <https://github.com/kevinbowen777/django-todo/658>`_): Update Django to 6.1.3

-  (`#658 <https://github.com/kevinbowen777/django-todo/658>`_): Update pip to 26.3

-  (`#658 <https://github.com/kevinbowen777/django-todo/658>`_): Update psycopg to 3.3.8


Contributor-facing changes
--------------------------

-  (`#658 <https://github.com/kevinbowen777/django-todo/658>`_): Update djlint to 1.50.0

-  (`#658 <https://github.com/kevinbowen777/django-todo/658>`_): Update coverage to 7.17.2

-  (`#658 <https://github.com/kevinbowen777/django-todo/658>`_): Update gunicorn to 27.0.0

-  (`#658 <https://github.com/kevinbowen777/django-todo/658>`_): Update myst-parser to 5.2.0

django-todo 0.3.9 (2026-10-27)
==============================

Security updated
----------------

-  (`#656 <https://github.com/kevinbowen777/django-todo/656>`_): Update django-allauth to 65.20.1

-  (`#656 <https://github.com/kevinbowen777/django-todo/656>`_): Update pip to 26.2.2

-  (`#656 <https://github.com/kevinbowen777/django-todo/656>`_): Update pillow to 13.0.0

-  (`#656 <https://github.com/kevinbowen777/django-todo/656>`_): Update certifi to 2026.10.23

-  (`#656 <https://github.com/kevinbowen777/django-todo/656>`_): Update .python-version with 3.14.9, 3.13.17, 3.12.16


Improved documentation
----------------------

-  (`#656 <https://github.com/kevinbowen777/django-todo/656>`_): Remove legacy license classifier


Contributor-facing changes
--------------------------

-  (`#656 <https://github.com/kevinbowen777/django-todo/656>`_): Update nox to 2026.10.20

-  (`#656 <https://github.com/kevinbowen777/django-todo/656>`_): Update djlint to 1.47.1

-  (`#656 <https://github.com/kevinbowen777/django-todo/656>`_): Update ruff rules & fix reported errors

django-todo 0.3.8 (2026-10-11)
==============================

Security updated
----------------

-  (`#653 <https://github.com/kevinbowen777/django-todo/653>`_): Update django-allauth to 65.19.7

-  (`#654 <https://github.com/kevinbowen777/django-todo/654>`_): Update Django to 6.1.2


Contributor-facing changes
--------------------------

-  (`#650 <https://github.com/kevinbowen777/django-todo/650>`_): Fix Factory DeprecationWarning

-  (`#651 <https://github.com/kevinbowen777/django-todo/651>`_): Fix CentralCovContextWarning

-  (`#653 <https://github.com/kevinbowen777/django-todo/653>`_): Update werkzeug to 3.1.9

-  (`#653 <https://github.com/kevinbowen777/django-todo/653>`_): Update djlint to 1.46.4

-  (`#653 <https://github.com/kevinbowen777/django-todo/653>`_): Update testing for Python 3.14.8, 3.13.16, 3.12.15

django-todo 0.3.7 (2026-09-25)
==============================

Contributor-facing changes
--------------------------

-  (`#597 <https://github.com/kevinbowen777/django-todo/597>`_): Add myst-parser dependency

-  (`#597 <https://github.com/kevinbowen777/django-todo/597>`_): Update psycopg to 3.3.6

-  (`#597 <https://github.com/kevinbowen777/django-todo/597>`_): Update django-allauth to 65.19.4

-  (`#597 <https://github.com/kevinbowen777/django-todo/597>`_): Update djlint to 1.46.2

-  (`#650 <https://github.com/kevinbowen777/django-todo/650>`_): Fix FactoryBoy DeprecationWarning messages

-  (`#651 <https://github.com/kevinbowen777/django-todo/651>`_): Fix Coverage context warnings


Improved documentation
----------------------

-  (`#597 <https://github.com/kevinbowen777/django-todo/597>`_): Restructure documentation

-  (`#597 <https://github.com/kevinbowen777/django-todo/597>`_): Link CHANGELOG to Sphinx documentation

-  (`#597 <https://github.com/kevinbowen777/django-todo/597>`_): Add CONTRIBUTING document

django-todo 0.3.6 (2026-09-05)
==============================

Contributor-facing changes
--------------------------

-  (`#638 <https://github.com/kevinbowen777/django-todo/638>`_): Initial zizmor remediation. Pin GitHub actions to hashes.

-  (`#640 <https://github.com/kevinbowen777/django-todo/640>`_): Update testing to Python 3.14.7, 3.13.15, and 3.12.14

-  (`#640 <https://github.com/kevinbowen777/django-todo/640>`_): Update django-debug-toolbar to 7.1.1

-  (`#640 <https://github.com/kevinbowen777/django-todo/640>`_): Update gunicorn to 26.1.0

-  (`#640 <https://github.com/kevinbowen777/django-todo/640>`_),  (`#645 <https://github.com/kevinbowen777/django-todo/645>`_): Update nox to 2026.8.17

-  (`#645 <https://github.com/kevinbowen777/django-todo/645>`_): Upgrade to environs to 15.2.0

-  (`#645 <https://github.com/kevinbowen777/django-todo/645>`_): Update psycopg to 3.3.5

-  (`#645 <https://github.com/kevinbowen777/django-todo/645>`_): Update towncrier to 26.9.0

-  (`#645 <https://github.com/kevinbowen777/django-todo/645>`_): Update djlint to 1.45.2

-  (`#645 <https://github.com/kevinbowen777/django-todo/645>`_): Update django-allauth to 65.19.2

-  (`#645 <https://github.com/kevinbowen777/django-todo/645>`_): Update django-debug-toolbar to 8.0.0

-  (`#645 <https://github.com/kevinbowen777/django-todo/645>`_): Upgrade to gunicorn to 26.2.0


New features
------------

-  (`#645 <https://github.com/kevinbowen777/django-todo/645>`_): Upgrade to Django 6.1.1

django-todo 0.3.5 (2026-08-13)
==============================

Improved documentation
----------------------

-  (`#615 <https://github.com/kevinbowen777/django-todo/615>`_): Add towncrier 25.8.0.


New features
------------

-  (`#639 <https://github.com/kevinbowen777/django-todo/639>`_): Upgrade to Django 6.0.8

django-todo 0.3.4 (2026-07-27)
==============================

Contributor-facing changes
--------------------------

- : Add Python 3.14 support.

-  (`#633 <https://github.com/kevinbowen777/django-todo/633>`_): Update with Python 3.14.6 & 3.13.14.

-  (`#635 <https://github.com/kevinbowen777/django-todo/635>`_): Rename default branch to main.


Deprecations (removal in next major release)
--------------------------------------------

-  (`#629 <https://github.com/kevinbowen777/django-todo/629>`_): Drop support for Python 3.11.


New features
------------

-  (`#631 <https://github.com/kevinbowen777/django-todo/631>`_): Upgrade Django to 5.2.15.

django-todo 0.3.3 (2025-04-03)
==============================

Contributor-facing changes
--------------------------

-  (`#544 <https://github.com/kevinbowen777/django-todo/544>`_): Update Poetry to 2.1.2.


Deprecations (removal in next major release)
--------------------------------------------

-  (`#340 <https://github.com/kevinbowen777/django-todo/340>`_): Drop Python 3.10 support.


Improved documentation
----------------------

- : Update Sphinx to 8.2.3.


New features
------------

-  (`#545 <https://github.com/kevinbowen777/django-todo/545>`_): Upgrade Django to 5.2.


Security updated
----------------

-  (`#548 <https://github.com/kevinbowen777/django-todo/548>`_): Replace safety package with pip-audit.

django-todo 0.3.2 (2025-01-15)
==============================

Contributor-facing changes
--------------------------

-  (`#479 <https://github.com/kevinbowen777/django-todo/479>`_): Add support for Python 3.13

-  (`#522 <https://github.com/kevinbowen777/django-todo/522>`_): Re-build pyproject for Poetry 2.0.


New features
------------

-  (`#513 <https://github.com/kevinbowen777/django-todo/513>`_): Upgrade Django to 5.1.4

django-todo 0.3.0 (2023-12-30)
==============================

Contributor-facing changes
--------------------------

- : Upgrade Poetry to 1.7.1.

-  (`#210 <https://github.com/kevinbowen777/django-todo/210>`_): Migrate to non-root Docker user & venv.

-  (`#214 <https://github.com/kevinbowen777/django-todo/214>`_): Update Python to 3.12.0.


Deprecations (removal in next major release)
--------------------------------------------

-  (`#362 <https://github.com/kevinbowen777/django-todo/362>`_): Drop support for Python 3.9.


Improved documentation
----------------------

- : Update Sphinx theme to Furo


New features
------------

-  (`#386 <https://github.com/kevinbowen777/django-todo/386>`_): Upgrade to Django 5.0.

django-todo 0.2.0 (2023-05-12)
==============================

Contributor-facing changes
--------------------------

-  (`#246 <https://github.com/kevinbowen777/django-todo/246>`_): Install ruff. Drop flake8-* packages.

django-todo 0.1.0 (2023-05-08)
==============================

Contributor-facing changes
--------------------------

- : Implement nox for testing

- : Mirror to GitLab.

-  (`#219 <https://github.com/kevinbowen777/django-todo/219>`_): Add support for Python 3.12.

-  (`#225 <https://github.com/kevinbowen777/django-todo/225>`_): Re-write for compatibility with Poetry 1.4.1.

-  (`#230 <https://github.com/kevinbowen777/django-todo/230>`_): Upgrade PostgreSQL to 15.2


Improved documentation
----------------------

-  (`#30 <https://github.com/kevinbowen777/django-todo/30>`_): Add Sphinx for documentation


New features
------------

-  (`#227 <https://github.com/kevinbowen777/django-todo/227>`_): Upgrade to Django 4.2.

django-todo 0.0.1 (2022-03-08)
==============================

Contributor-facing changes
--------------------------

- : Add support for Python 3.10


New features
------------

- : Support Django 4.0.4


Miscellaneous internal changes
------------------------------

- : Initial commit
