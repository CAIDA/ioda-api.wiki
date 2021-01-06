These are some initial notes about API functions that we will need to support the new UI.

All of this functionality is provided somehow in the current charthouse API codebases (charthouse-api and charthouse), but I've tried to dumb it down as much as possible since the current charthouse API was designed for doing very flexible, powerful time series queries which we just don't need for IODA.

While we're still in the process of porting data over to Grafana+InfluxDB, we will probably want to have the high-level IODA time series APIs simply making calls to the old time series API that then makes calls to Graphite. This moves the complexity of querying from the user (the UI) to the backend and allows us to switch out (perhaps even incrementally).

## All Endpoints

 - `/entities/{entityType}/{entityCode}`
 - `/datasources/{datasource}`
 - `/outages/alerts/{entityType}/{entityCode}`
 - `/outages/events/{entityType}/{entityCode}`
 - `/outages/summary/{entityType}/{entityCode}`
 - `/signals/{entityType}/{entityCode}`
 - `/topo/{entityType}`
 - `/sym/{shortTag}`

## Response Format

All responses should have a similar structure:
```
{
  "type": // endpoint type, e.g., "entities"
  "error": null, // set to an error string (along with setting appropriate HTTP error response code)
  "pagination": null, // see next example
  "queryParameters": {
    // all possible parameters
    // with default value if unset
  },
  "data": // actual response for the query
}
```

In the case that the response is paginated,
```
{
  "page": 0,
  "size": 100,
  "totalPages": 10
}
```

## Entities

#### `/entities/{entityType}/{entityCode}`

_Method:_ GET

_Parameters:_
 - `entityType` [required]
 - `entityCode` [optional]
 - `relatedTo` [optional]
   - in the `entityType[/entityCode]` format
   - limits results to entities that are related to the given entity (type)
   - e.g., `/entities/country?relatedTo=asn/1909` gives all countries that ASN 1909 operates in.
 - `search` [optional]

_Response:_

`/entities/country/US`:
```
[
  {
    "type": "country",
    "code": "US",
    "name": "United States",
    "attrs": { 
      // empty for now. maybe population etc. one day
    }
  }
]
```

`/entities/country?relatedTo=asn/1909`:
```
[
  {
    "type": "country",
    "code": "US",
    "name": "United States",
    "attrs": { }
  }
]
```

_Current API:_ https://ioda.caida.org/metadata/lookup/country/US

## Data Sources

#### `/datasources/{datasource}`

_Method:_ GET

_Parameters:_

 - `datasource` [optional]

_Response:_

`/datasources`:
```
[
  {
    "datasource": "ucsd-nt",
    "name": "UCSD Network Telescope",
    "units": "Unique Source IPs"
  },
  {
    "datasource": "bgp",
    "name": "BGP",
    "units": "Visible /24s"
  },
  {
    "datasource": "ping-slash24",
    "name": "Active Probing",
    "units": "Up /24s"
  }
]
```

## Outages (Alerts, Events, Summary)

There's a lot of redundancy between the "alerts" and "events" endpoints, but at this stage I think it still makes sense to keep them separate since they return substantially different data.

#### `/outages/alerts/{entityType}/{entityCode}`

_Method:_ GET

_Parameters:_

 - `from` [required]
 - `until` [required]
 - `entityType` [optional]
 - `entityCode` [optional]
 - `datasource` [optional]
 - `limit` [optional]
 - `page` [optional]
 - `relatedTo` [optional]
   - entity `TYPE/CODE`, e.g. `relatedTo=country/US`

_Response:_

```
[
    {
        "datasource": "ping-slash24",
        "entity": {
            "code": "MV",
            "name": "Maldives",
            "type": "country",
            "attrs": {
                "fqid": "geo.netacuity.AS.MV"
            }
        },
        "time": 1572825600,
        "level": "warning",
        "condition": "> 10 AND < historical * 0.8",
        "value": 107,
        "historyValue": 151
    },
    {
        "datasource": "bgp",
        "entity": {
            "code": "LV",
            "name": "Latvia",
            "type": "country",
            "attrs": {
                "fqid": "geo.netacuity.EU.LV"
            }
        },
        "time": 1572827100,
        "level": "normal",
        "condition": null,
        "value": 7568,
        "historyValue": 7579
    },
    ...
]
```

_Current API:_ https://ioda.caida.org/ioda/data/alerts?from=1572824100&meta=country&until=1572921480

#### `/outages/events/{entityType}/{entityCode}`

_Method:_ GET

_Parameters:_

 - `from` [required]
 - `until` [required]
 - `entityType` [optional]
 - `entityCode` [optional]
 - `datasource` [optional]
 - `includeAlerts` [optional]
   - embed the (squashed) alerts into each event
 - `format` [optional]
   - `codf` or `ioda` (default: `codf`)
 - `limit` [optional]
 - `page` [optional]
 - `relatedTo` [optional]
   - entity `TYPE/CODE`, e.g. `relatedTo=country/US`
 - `orderBy` [optional]
   - `ATTR/[asc|desc]`, e.g. `orderBy=name/desc`
   - `ATTR` can be one of the following: `time`, `name`, `score`

_Response:_

`/outages/events?from=X&until=Y&format=codf`
```
[
  {
    "datasource": "ping-slash24",
    "location": "country/MV",
    "start": 1572825600,
    "duration": 12600,
    "uncertainty": null,
    "status": 0,
    "fraction": null,
    "score": 6119.2052980132,
    "location_name": "Maldives",
    "overlaps_window": false
  },
  {
    "datasource": "bgp",
    "location": "country/SO",
    "start": 1572829200,
    "duration": 3000,
    "uncertainty": null,
    "status": 0,
    "fraction": null,
    "score": 263.15789473684,
    "location_name": "Somalia",
    "overlaps_window": false
  },
 ...
]
```

`/outages/events?from=X&until=Y&format=ioda`
```
[
  {
    "datasource": "ping-slash24",
    "entityType": "country",
    "entityCode": "MV",
    "from": 1572825600,
    "until": 1572838200,
    "score": 6119.2052980132
  },
  {
    "datasource": "bgp",
    "entityType": "country",
    "entityCode": "SO",
    "from": 1572829200,
    "until": 1572832200,
    "score": 263.15789473684
  },
 ...
]
```

#### `/outages/summary/{entityType}/{entityCode}`

_Method:_ GET

_Parameters:_

 - `from` [required]
 - `until` [required]
 - `entityType` [optional]
 - `entityCode` [optional]
 - `limit` [optional]
 - `page` [optional]
 - `relatedTo` [optional]
   - entity `TYPE/CODE`, e.g. `relatedTo=country/US`
 - `orderBy` [optional]
   - `ATTR/[asc|desc]`, e.g. `orderBy=name/desc`
   - `ATTR` can be one of the following: `time`, `name`, `score`

`/outages/summary?from=X&until=Y`
```
[
  {
    "entityType": "country",
    "entityCode": "MV",
    "scores": {
      "overall": 6119.2052980132,
      "ping-slash24": xxx,
      "bgp": yyy
    }
  },
  {
    "entityType": "country",
    "entityCode": "SO",
    "scores": {
      "overall": 263.15789473684,
      "ping-slash24": xxx,
      "bgp": yyy
    }
  },
 ...
]
```

_Current API:_ 

 - Score only: https://ioda.caida.org/ioda/data/alerts/metadata/country?from=1592934925&until=1593021325&statsOnly=true&limit=30&orderByAttr=score
 - CODF: https://ioda.caida.org/ioda/data/events?from=1572824100&meta=country&until=1572921480

## Raw Signals

#### `/signals/{entityType}/{entityCode}`

_Method:_ GET

_Parameters:_

 - `entityType` [required]
 - `entityCode` [required]
 - `from` [required]
 - `until` [required]
 - `datasource` [optional]
 - `maxPoints`
   - this is not needed now, but when tranisitioning to grafana might be needed

_Response:_

`/signals/country/GP?from=x&until=y`
```
[
  {
    "entityType": "country",
    "entityCode": "GP",
    "datasource": "bgp",
    "from": 1593019740,
    "until": 1593023400,
    "nativeStep": 60,
    "step": 60,
    "values": [
      4.83,
      4.83,
      4.83,
      ...
  },
  {
    "entityType": "country",
    "entityCode": "GP",
    "datasource": "ping-slash24",
    "from": 1593019740,
    "until": 1593023400,
    "nativeStep": 60,
    "step": 60,
    "values": [
      4.83,
      4.83,
      4.83,
      ...
  },
  ... // other datasources
]
```

## Misc

#### `/topo/{entityType}`

_Method:_ GET

_Parameters:_

  - `entityType` [required]

_Response:_

`/topo/country`
```
{
  "entityType": country,
  "idField": "usercode", // specific to the entityType/topojson, see below
  "topology": // raw topojson object as retrieved from file
}
```

EntityType -> ID Field mapping:

 - continent: `usercode`
 - country: `usercode`
 - region: `id`
 - county: `id` // currently unused in ioda

_Current API:_ https://ioda.caida.org/topo/json?db=natural-earth&table=ne_10m_admin_0.countries.v3.1.0

#### `/sym/{shortTag}`

_Method:_ GET/POST

_Parameters:_
 - `shortTag` [GET:required, POST:optional]
 - `noStats` [GET:optional, POST:invalid]
 - `longUrl` [POST:required]

_Response:_

GET `/sym/xyz`
```
{
  "shortTag": "xyz",
  "longUrl": "https://ioda.caida.org/foo/bar",
  "useCount": 12,
  "dateCreated": XXX,
  "dateLastUsed": YYY
}
```

POST `/sym` body: `{"shortTag": "my-special-tag", "longUrl": "https://ioda.caida.org/foo/bar"}`
```
{
  "shortTag": "my-special-tag",
  "longUrl": "https://ioda.caida.org/foo/bar",
  "useCount": 0,
  "dateCreated": XXX,
  "dateLastUsed": null
}
```

## Initial Notes (ignore)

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
