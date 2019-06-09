This is an aggregate list of all the dependencies that appear to be required to run CartoDB, Windshaft, and SQL API on a single host. Not all of them are definitively required--some may have gotten into the dependency list by accident at some point. The goal should be to eventually disaggregate this list by service, copying items to the [Known Dependencies](Known-Dependencies) page.

# Ubuntu system packages, via `apt`

## Build and system config tools

* `apt-utils`
* `software-properties-common`
* `locales`
* `build-essential`
* `autoconf`
* `automake`
* `libtool`
* `checkinstall`
* `ca-certificates`
* `pkg-config`
* `gnupg`
* `net-tools`
* `bison`

## Compression tools / libs

* `unp`
* `zip`
* `unzip`
* `xz-utils`
* `zlib1g`

## Network and version control

* `git-core`
* `git`
* `subversion`
* `curl`
* `wget`
* `openssl`
* `libcrypto++-dev`
* `libssl1.0.0`

## Development libraries

* `libreadline7`
* `libgeos-dev`
* `libgeos-c1v5`
* `libjson-c-dev`
* `libproj-dev`
* `libgdal-dev`
* `postgresql-server-dev-10`
* `python2.7-dev`
* `libmapnik-dev`
* `python-all-dev`
* `zlib1g-dev`
* `libssl-dev`
* `libyaml-dev`
* `libsqlite3-dev`
* `libxml2-dev`
* `libxslt-dev`
* `libc6-dev`
* `ncurses-dev`
* `libpq-dev`
* `libcurl4-gnutls-dev`
* `libffi-dev`
* `libgdbm-dev`
* `libreadline6-dev`
* `libcairo2-dev`
* `libjpeg8-dev`
* `libpango1.0-dev`
* `libgif-dev`
* `libgmp-dev`
* `ruby2.5-dev`

## Programming languages and their dependencies

* `ruby2.5`
* `python-simplejson`
* `python-setuptools`
* `python-mapnik`
* `python-argparse`
* `python-gdal`
* `python-chardet`
* `python-docutils`
* `python-pip`

## Additional third party packages

* `nginx-light`
* `imagemagick`

## Geospatial packages

* `proj-bin`
* `proj-data`
* `gdal-bin`
* `mapnik-utils`

## Database packages

* `libpq5`
* `postgresql-10`
* `postgresql-client-10`
* `postgresql-contrib-10`
* `postgresql-plpython-10`
* `postgresql-10-plproxy`
* `postgresql-10-postgis-2.4`
* `postgresql-10-postgis-scripts`
* `postgis`
* `liblwgeom-2.4-0`
* `redis-server`
* `sqlite3`

# Packages from source or binary

* NodeJS, 10.15.3, via [this tarball](https://nodejs.org/dist/v10.15.3/node-v10.15.3-linux-x64.tar.xz)

# Globally installed Node packages, via `npm`

* `grunt-cli`
* `npm@6`
* `yarn`