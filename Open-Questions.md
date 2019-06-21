These are questions about CartoDB architecture / operations that we don't currently have enough information to answer. We'll add more questions (and hopefully answers as well) as we go along.

* What is the definitive list of dependencies for:
    * The Windshaft tile server?
    * The SQL API server?
    * The CartoDB Rails application?
    * The CartoDB resque process?
* For those services, and the PostgreSQL extensions, what additional dependencies are required for running their test suites?
* Within the CartoDB stack, what is the function of each of the following PostgreSQL extensions:
    * cartodb-postgresql
    * crankshaft
    * data-services
    * dataservices-api
    * observatory
* What is the 'invalidation service', and how is it configured and run?
    * _2019-06-21_ 
        * It's a [Rails Service Object](https://www.toptal.com/ruby-on-rails/rails-service-objects-tutorial), with code at `lib/carto/visualization_invalidation_service.rb`. It's discussed in the [PR that introduced it](https://github.com/CartoDB/cartodb/pull/12096).
        * It invalidates multiple caches for a given visualization and its dependent visualizations, in Redis and Varnish. It then invalidates anything which was affected by the initial invalidation, before finally calling `update_or_destroy_named_map` (which triggers either `destroy` or `upsert` in `lib/carto/named_maps/api.rb`)
        * However, the `invalidation_service` settings in `app_config.yml` don't appear to relate to the Ruby service object--they're actually part of an older mechanism that's defined in `/app/models/user/db_service.rb`, and which appears to be a hybrid of Ruby logic and triggers or procedures created in Postgres at runtime.
* What configuration values are stored in PostgreSQL via the `CDB_Conf_[Set|Get]Conf` functions? What processes or functions do those values relate to?
* What combination of software versions is optimal, for both Carto packages and external dependencies?
* Is there a consistent versioning methodology across repositories, and if so, what is it? Does the HEAD of master always reflect prod deployable code, as when using git-flow, or is master the state of the next release candidate?
* What is the relationship meant to be between the metadata databases in PostgreSQL and Redis?
* What rake tasks are available via the rails application, and what do they do or manage?
* What configuration is necessary for each of the non-Carto services:
    * Redis
    * Varnish HTTP cache
    * PostgreSQL
    * Nginx (or other reverse-proxy / load balancer)
* What services need to be able to talk to each other, and what configuration parameters inform the connection parameters for those connections?
* Which inter-service connections should be proxied through Nginx?
* Which inter-service connections should be made directly?
* Which connections should have the Varnish cache server as an intermediary?
* What are 'ghost tables'? How should inter-service communications be configured to enable or otherwise support them?
* Which resource types are touched by the invalidation service?
* How and when are metrics emitted? What captures those metrics? If it is statsd, what configuration does that use?
* Can the resque process be run on a separate host from the rails application, to allow those two things to scale independently?
* What is the 'groups API', and how does it need to be configured?

## Cloud deployment questions

* Can the PostgreSQL cluster be hosted on a managed service like AWS’s RDS, or does it require operators to manage a custom instance?
* Can the Redis data store be hosted on a managed service like AWS’s ElastiCache?
* Can the resque process be hosted/scaled separately from the Rails server?
* What configuration items should be stored in a managed k/v store?
* What configuration items need to be stored in a secrets management system?