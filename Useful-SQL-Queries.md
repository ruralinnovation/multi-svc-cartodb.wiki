This is a list of useful SQL queries against the Carto PostgreSQL database.

**List tables and row counts for all tables with at least one row**

```SQL
SELECT schemaname, relname, n_live_tup
FROM pg_stat_user_tables
WHERE n_live_tup > 0
ORDER BY n_live_tup DESC;
```
