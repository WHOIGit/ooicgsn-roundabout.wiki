## Using the Roundabout REST API

### Current Version: v1

The RDB Rest API is versioned, all requests to the API follow this structure:
`https://your-rdb-domain.com/api/v1/`

### Schema

All API access is over HTTPS, and all data is sent and received as JSON.

### Authorization

There are two ways to authenticate to the RDB API. 
1. Basic authentication using your username/password. This is generally useful for browsing the API via web browser, and is not recommended for production use.
2. Token authentication. All registered RDB users can get a Token to access the API. You can access this token through your user profile in the RDB web site, or by making a direct request to the server. The API will return a JSON response with your token when valid `username` and `password` fields are POSTed to this endpoint using form data or JSON:
`https://your-rdb-domain.com/api/v1/api-token-auth/`

### Root endpoint
You can issue a GET request to the root endpoint to get links to all the resource categories that the API supports:

`$ curl https://your-rdb-domain.com/api/v1/`

### Hyperlinked resources
The RDB API is a "hypermedia" API. This means that all resources will have a `url` property that contains the URL for its endpoint, and all related fields will also contain a `url` property with links to all related resources. These are meant to provide explicit URLs so that API clients don't need to construct URLs on their own, and to make the API much easier to navigate and use.

Example of standard resource response:

```json
{
    "id": 1035,
    "url": "http://your-rdb-domain.com:8000/api/v1/inventory/1035/",
    "serial_number": "12991-03",
    "old_serial_number": "12991-03",
    "part": "http://localhost:8000/api/v1/part-templates/parts/936/",
    "location": "http://your-rdb-domain.com:8000/api/v1/locations/77/",
    "revision": "http://your-rdb-domain.com:8000/api/v1/part-templates/revisions/832/",
    "parent": null,
    "children": [],
    "build": null,
    "assembly_part": null,
    "assigned_destination_root": null,
    "created_at": "2020-03-18T21:19:09.146301Z",
    "updated_at": "2020-03-18T21:23:39.147358Z",
    "test_result": null,
    "test_type": null,
    "flag": false,
    "time_in_field": "0 days 0 hours 0 min",
    "calibration_events": [],
    "actions": [
        "http://your-rdb-domain.com:8000/api/v1/actions/4041/",
        "http://your-rdb-domain.com:8000/api/v1/actions/4040/"
    ],
    "fieldvalues": [
        "http://your-rdb-domain.com:8000/api/v1/user-defined-fields/field-values/784/"
    ],
    "inventory_deployments": []
}
```
### Dynamic loading of related resources
By default, the RDB API doesn't load any nested data for related resources. This improves speed of API requests and eases the load on the RDB server as some of the tree structures in RDB can be especially resource intensive to retrieve. However, if a API user prefers to retrieve related data for a resource in a single request, they can user the `expand` query parameter to request the API to load specific nested data structures. For example:

`https://your-rdb-domain.com/api/v1/inventory/?expand=part`

```json
{
    "id": 1035,
    "url": "http://localhost:8000/api/v1/inventory/1035/",
    "serial_number": "12991-03",
    "old_serial_number": "12991-03",
    "part": {
        "id": 936,
        "url": "http://localhost:8000/api/v1/part-templates/parts/936/",
        "name": "CE MMP Extended Version (MMP-7-EXT)",
        "revisions": [
            "http://localhost:8000/api/v1/part-templates/revisions/832/"
        ],
        "part_type": "http://localhost:8000/api/v1/part-templates/part-types/4/",
        "friendly_name": "CE McLane MMP",
        "part_number": "3310-0003-00005",
        "unit_cost": "0.00",
        "refurbishment_cost": "0.00",
        "note": "",
        "user_defined_fields": [
            "http://localhost:8000/api/v1/user-defined-fields/fields/18/",
            "http://localhost:8000/api/v1/user-defined-fields/fields/20/",
            "http://localhost:8000/api/v1/user-defined-fields/fields/21/",
            "http://localhost:8000/api/v1/user-defined-fields/fields/17/",
            "http://localhost:8000/api/v1/user-defined-fields/fields/13/",
            "http://localhost:8000/api/v1/user-defined-fields/fields/22/",
            "http://localhost:8000/api/v1/user-defined-fields/fields/19/",
            "http://localhost:8000/api/v1/user-defined-fields/fields/4/",
            "http://localhost:8000/api/v1/user-defined-fields/fields/6/",
            "http://localhost:8000/api/v1/user-defined-fields/fields/5/",
            "http://localhost:8000/api/v1/user-defined-fields/fields/12/",
            "http://localhost:8000/api/v1/user-defined-fields/fields/14/",
            "http://localhost:8000/api/v1/user-defined-fields/fields/25/",
            "http://localhost:8000/api/v1/user-defined-fields/fields/24/",
            "http://localhost:8000/api/v1/user-defined-fields/fields/23/",
            "http://localhost:8000/api/v1/user-defined-fields/fields/26/",
            "http://localhost:8000/api/v1/user-defined-fields/fields/28/",
            "http://localhost:8000/api/v1/user-defined-fields/fields/15/",
            "http://localhost:8000/api/v1/user-defined-fields/fields/10/",
            "http://localhost:8000/api/v1/user-defined-fields/fields/11/"
        ],
        "cal_dec_places": 0,
        "coefficient_name_events": [],
        "coefficient_names": []
    },
    "location": "http://localhost:8000/api/v1/locations/77/",
    "revision": "http://localhost:8000/api/v1/part-templates/revisions/832/",
    "parent": null,
    "children": [],
    "build": null,
    "assembly_part": null,
    "assigned_destination_root": null,
    "created_at": "2020-03-18T21:19:09.146301Z",
    "updated_at": "2020-03-18T21:23:39.147358Z",
    "test_result": null,
    "test_type": null,
    "flag": false,
    "time_in_field": "0 days 0 hours 0 min",
    "calibration_events": [],
    "actions": [
        "http://localhost:8000/api/v1/actions/4041/",
        "http://localhost:8000/api/v1/actions/4040/"
    ],
    "fieldvalues": [
        "http://localhost:8000/api/v1/user-defined-fields/field-values/784/"
    ],
    "inventory_deployments": []
}
```

You can use dot notation to expand deeply nested resources as well:

`https://your-rdb-domain.com/api/v1/inventory/?expand=part.part_type`

```json
{
    "id": 1035,
    "url": "http://localhost:8000/api/v1/inventory/1035/",
    "serial_number": "12991-03",
    "old_serial_number": "12991-03",
    "part": {
        "id": 936,
        "url": "http://localhost:8000/api/v1/part-templates/parts/936/",
        "name": "CE MMP Extended Version (MMP-7-EXT)",
        "revisions": [
            "http://localhost:8000/api/v1/part-templates/revisions/832/"
        ],
        "part_type": {
            "id": 4,
            "url": "http://localhost:8000/api/v1/part-templates/part-types/4/",
            "name": "Instrument",
            "parent": null,
            "children": [
                "http://localhost:8000/api/v1/part-templates/part-types/6/"
            ],
       }....
```