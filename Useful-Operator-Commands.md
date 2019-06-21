A list of useful command line tools/expressions for interacting with software in the stack.

## CartoDB (Rails app and resque process)

View a list of all Rake tasks and descriptions:

```bash
docker-compose exec cartodb bundle exec rake -T
```

View a list of Rake tasks starting with a prefix ('sequel' in this example):

```bash
docker-compose exec cartodb bundle exec rake -T sequel
```

## Windshaft Node application

Continuously output additions to the end of the main windshaft log file to STDOUT, until `ctrl-C`:

```bash
docker-compose exec windshaft tail -f logs/node-windshaft.log
```

## SQL API Node application

## Redis

Enter the interactive `redis-cli` tool:

```bash
docker-compose exec redis redis-cli
```

## PostgreSQL

Start a `psql` session against the `carto_db_development` database:

```bash
docker-compose exec postgis psql -U postgres carto_db_development
```

## Nginx

## Varnish

Attach STDOUT to varnish logs until `ctrl-C`:

```bash
docker-compose exec varnish /opt/varnish/bin/varnishlog
```


