.. image:: https://github.com/wireservice/agate/workflows/CI/badge.svg
    :target: https://github.com/wireservice/agate/actions
    :alt: Build status

.. image:: https://codecov.io/github/wireservice/agate/graph/badge.svg
    :target: https://codecov.io/github/wireservice/agate
    :alt: Coverage status

.. image:: https://img.shields.io/pypi/dm/agate.svg
    :target: https://pypi.python.org/pypi/agate
    :alt: PyPI downloads

.. image:: https://img.shields.io/pypi/v/agate.svg
    :target: https://pypi.python.org/pypi/agate
    :alt: Version

.. image:: https://img.shields.io/pypi/l/agate.svg
    :target: https://pypi.python.org/pypi/agate
    :alt: License

.. image:: https://img.shields.io/pypi/pyversions/agate.svg
    :target: https://pypi.python.org/pypi/agate
    :alt: Support Python versions

agate is a Python data analysis library that is optimized for humans instead of machines. It is an alternative to numpy and pandas that solves real-world problems with readable code.

agate was previously known as journalism.

Important links:

* Documentation:    https://agate.rtfd.org
* Repository:       https://github.com/wireservice/agate
* Issues:           https://github.com/wireservice/agate/issues




Building and testing
--------------------

Requires Python 3.10 or newer.

1. Clone the repository::

    git clone https://github.com/Liamardo3/agate.git
    cd agate

2. Create and activate a virtual environment::

    python3 -m venv .venv
    source .venv/bin/activate

   On Windows, use ``.venv\Scripts\activate`` instead.

3. Install agate with its test dependencies::

    pip install -e ".[test]"

4. Run the tests from the repository root::

    pytest
