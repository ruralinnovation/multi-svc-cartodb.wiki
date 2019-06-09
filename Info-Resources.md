The following lists focus on the architecture and operations of open-source CartoDB. There's a lot of _user_ level documentation out there, but at present (2019-06-08) a real dearth of _operator_ level info. 

## Official CARTO sources

* [Talks / slide decks by CARTO employees](https://github.com/CartoDB/talks). _Note that in order to view some of the content, you may need to run it through a webserver. The simplest way to do that is probably to use `python3 -m http.server` in the directory of one of the talks (where there is an index.html page)._
* [Official 'CartoDB Platform Documentation'](https://cartodb.readthedocs.io/en/latest/index.html). _Explicitly focused on a single-host installation, and potentially somewhat out of date._
* [Public developer documentation for on-premises CartoDB](https://carto.com/developers/on-premises/guides/builder/architecture/). _Has only very high-level information about architecture / ops, focuses on a single-host solution via a pre-built CentOS/RHEL package._
* [Section of the CARTO Getting Started guide about open-source vs. on-premises](https://carto.com/help/getting-started/os-vs-commercial-onprem/). _Their documentation is again very high-level, and largely discourages using the open-source versions of their software._

## Third-party sources

* [Notes from an installation of the on-premises version of the CartoDB stack](https://github.com/alexsroth/pet-projs/blob/master/onprem_install.md)
* [Michael Minn’s instructions for a single container AWS deploy](http://michaelminn.net/tutorials/carto-aws/)
* [The CartoDB Google Group](https://groups.google.com/forum/#!forum/cartodb). _To date (2019-06-08) I have not seen much traffic on this list, but it is a place where actual Carto developers have been known to interact with folks with questions._