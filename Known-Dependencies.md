Known dependencies of each component of the CartoDB stack are below. Note that these are _known_ dependencies--something should only be added to the list if it's provably required for that part of the stack.

Each service's dependencies should be broken into Build and Runtime categories. Build dependencies must be present to successfully build the service image, but can be safely removed prior to deployment. Runtime dependencies may be required during the build stage, but must be present in the deployable image. Examples: `gcc` is often a Build dependency, but rarely a Runtime dependency; `imagemagick` is rarely a Build dependency, but often a Runtime dependency. A package like `python` could easily be required during both build and runtime (which would make it a Runtime Dependency on this list).

_Note that the base OS here will be Ubuntu 18.04 unless otherwise noted. While the stack may run on other Linux flavors (the official on-premises enterprise binary is set up to run on CentOS/RHEL), it's probably beyond the scope of this project to port it to, for example, Alpine._

## CartoDB Rails Application

## CartoDB resque process

### Build Dependencies

### Runtime Dependencies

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