# PostgreSQL in CartoDB

This page has information about:

* The structure of the PostgreSQL databases that back the Carto application
* The various PostgreSQL extensions that enable specific functionality within the application

## Overview

Carto uses several kinds of databases within PostgreSQL:

* The metadata database, typically named `carto_db_<ENVIRONMENT>`, such as `carto_db_development`
* User databases, which isolate user data tables
* The geocoding database, typically named `dataservices_db`

## Metadata Database

### Tables

* `account_types`
    * Description: static lookup table for account types
    * Columns:
        * `account_type` - text, values are `[DEDICATED]`, `enterprise`, `FREE` and `ORGANIZATION USER`
        * `rate_limit_id` - uuid, FK &rarr; `rate_limits.id`
        * `created_at` - timestamp without time zone
        * `updated_at` - timestamp without time zone
* `analyses`
* `api_keys`
* `assets`
* `automatic_geocodings`
* `client_applications`
* `connector_configurations`
* `connector_providers`
* `data_imports`
* `external_data_imports`
* `external_sources`
* `feature_flags`
* `feature_flags_users`
* `geocodings`
* `groups`
* `invitations`
* `layer_node_styles`
    * Description: style information for a layer
    * Columns:
        * `id` - uuid, PK
        * `layer_id` - uuid, FK &rarr; `layers.id`
        * `source_id` - text, name of the layer in the builder interface
        * `options` - json, styling properties
        * `infowindow` - json, ???
        * `tooltip` - json, ???
* `layers` 
    * Description: a single layer in a visualization
    * Columns:
        * `id` - uuid, PK
        * `options` - text, appears to contain mostly or all JSON, some layer config data
        * `kind` - text, values include
            * `tiled` - these have a url template and params for fetching data from a static source like the carto CDN
            * `carto` - these are for local datasources via the Windshaft tiler, and have both style options and connection info for making requests to the tiler
        * `infowindow` - text
        * `order` - integer, stack order of the layer within the visualization
        * `updated_at` - timestamp with time zone
        * `tooltip` - text
* `layers_maps`
* `layers_user_tables`
* `layers_users`
* `ldap_configurations`
* `legends`
* `likes`
* `logs`
* `mapcaps`
* `maps`
* `notifications`
* `oauth_access_tokens`
* `oauth_app_organizations`
* `oauth_app_users`
* `oauth_apps`
* `oauth_authorization_codes`
* `oauth_nonces`
* `oauth_refresh_tokens`
* `oauth_tokens`
* `organizations`
* `overlays`
* `permissions`
    * Description: access control lists for individual visualizations, one row per visualization
* `rate_limits`
* `received_notifications`
* `schema_migrations`
    * Description: tracks implementation of db migration files from the Rails app
* `search_tweets`
* `shared_entities`
* `snapshots`
* `spatial_ref_sys`
    * Description: static list of datums with text and proj4text metadata
* `states`
* `synchronization_oauths`
* `synchronizations`
* `tags`
* `templates`
* `user_creations`
* `user_migration_exports`
* `user_migration_imports`
* `user_multifactor_auths`
* `user_notifications`
* `user_tables`
* `users`
* `users_groups`
* `visualization_backups`
* `visualization_exports`
* `visualizations` - 
* `widgets`


## User Databases

## Geocoding Database