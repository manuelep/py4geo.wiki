# Py4geo Wiki pages

## Install optional requirements

### Uber H3 

1. Install [Uber H3 library](https://github.com/uber/h3).

    Following the [documentation](https://github.com/uber/h3#installing)

    **WARNING!** USE [THIS CODE](https://github.com/dlr-eoc/pgh3#installation) TO INSTALL H3 AS STATIC LIBRARY.

            ::bash
            cmake -DCMAKE_C_FLAGS=-fPIC .
            make
            sudo make install

1. Install [pgh3](https://github.com/dlr-eoc/pgh3) extension for PostgreSQL.

    Follow the [documentation](https://github.com/dlr-eoc/pgh3#readme)


