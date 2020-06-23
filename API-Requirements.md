These are some initial notes about API functions that we will need to support the new UI.

All of this functionality is provided somehow in the current charthouse API codebases (charthouse-api and charthouse), but I've tried to dumb it down as much as possible since the current charthouse API was designed for doing very flexible, powerful time series queries which we just don't need for IODA.

While we're still in the process of porting data over to Grafana+InfluxDB, we will probably want to have the high-level IODA time series APIs simply making calls to the old time series API that then makes calls to Graphite. This moves the complexity of querying from the user (the UI) to the backend and allows us to switch out (perhaps even incrementally).

## Endpoints [WIP]

 - `/entities/{entityType}/{entityCode}`
   - NB: add search query param
 - `/datasources/{datasourceId}`
   - NB: name, units
 - `/outages/alerts/{entityType}/{entityCode}`
   - NB: add scoreOnly param
 - `/outages/events/{entityType}/{entityCode}`
 - `/signals/{entityType}/{entityCode}`
 - `/topo/{entityType}`
 - `/sym/{short-tag}`

## Working Notes

Starting from an interface-centric view of data needed:

### Overview Dashboard

#### Alerts
 - Per-entity, datasource/overall scores
   - time range
   - entity type (type optional)
   - limit (optional)
   - pagination

#### Mapping
 - TopoJSON
   - entity type

#### Metadata
 - Entity Search
   - entity type (optional)
   - entity name (fuzzy)

#### Short URL (available on every page)
 - Identical to current charthouse-api implementation

### Entity Inspect Dashboard

#### Mapping
 - TopoJSON [As above]

#### Metadata
 - Entity Search [As above]
 - Entity Lookup (name and other metadata)
   - entity type/code
 - Entity Pivot (used to find e.g., ASNs operating in a given country)
   - pivot-to entity type
   - pivot-from entity type/code ("relatedTo")
 - Data Source List (simple table to list datasource ID and friendly names)

### Time Series
 - Raw Signals
   - time range
   - entity type/code
   - data source (optional)

### Alerts
 - Alerts
   - time range
   - entity type/code
   - data source (optional)
 - Events
   - time range
   - entity type/code
   - data source (optional)
   - format (codf or ioda)
