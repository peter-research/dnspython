.. _installation:

Installation
============

Requirements
------------

Python 3.11 or newer.

Installation
------------

Many free operating system distributions have dnspython packaged for
you, so you should check there first.

The next easiest option is to use ``pip``::

        pip install dnspython

To install from a source distribution, download and unpack it from
`PyPI <https://pypi.org/project/dnspython/>`_. From the unpacked source
directory, run::

        python -m pip install .

You can also install directly from the dnspython source repository::

        git clone https://github.com/rthalley/dnspython.git
        cd dnspython
        python -m pip install .

Please be aware that the main branch of dnspython on github is under
active development and may not always be stable.


Optional Modules
----------------

The following modules are optional, but recommended for full functionality.

If ``httpx2`` is installed, then DNS-over-HTTPS will be available.

If ``cryptography`` is installed, then dnspython will be
able to do low-level DNSSEC signature generation and validation.

If ``idna`` is installed, then IDNA 2008 will be available.

If ``aioquic`` is installed, the DNS-over-QUIC will be available.
