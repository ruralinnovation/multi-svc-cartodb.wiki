Known dependencies of each component of the CartoDB stack are below. Note that these are _known_ dependencies--something should only be added to the list if it's provably required for that part of the stack.

## CartoDB Rails Application

* **OS**: Presumably any Linux, install documentation gives preference to Ubuntu. Worth noting that the on-premises binary package is compiled for CentoOS/RHEL.
* **System Packages** (Ubuntu):
    * `software-properties-common`

## CartoDB resque process

## Windshaft Tile Server (Node app)

## SQL API Server (Node app)

## PostgreSQL / PostGIS

## PostgreSQL Extensions

### `cartodb-postgresql` Extension

### `crankshaft` Extension

### `data-services` Extension

### `dataservices-api` (client) Extension

### `dataservices-api` (server) Extension

### `observatory` Extension

### `odbc_fdw` Extension

## Redis

## Varnish HTTP Cache