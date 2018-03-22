# Purpose

This document outlines the specification for Health Check APIs for monitoring health of APIs and internal services. Using the health check across systems (for each of the services) will make:

1. monitoring standardised
2. load balancing more reliable

# Specification

Health check API will perform necessary health checks and return 

1. a response indicating the current health of the system. This API could be invoked, periodically, to continuously monitor the health of the system.
2. give enough information to quickly find out the root cause of poor/failed health.

## Request

**GET** ``{service}/health``

where ```{service}``` is the name of service for whom health check is required.

## Response  
```javascript
{
  "id": "ekstep.ecosystem-api.health", // unique API ID
  "ver": "1.0", // API version
  "ets": 1466361000000, //timestamp in epoch format
  "params": {
    "resmsgid": "b1fc615fda07a6bef1c5179d3cf7e0eb638425d9", // id of the requester ( e.g :  minotoring system id) 
    "msgid": "", // unique request message id, UUID, for handling API idempotency
    "status": "successful", // status of request e.g: successful, failed etc
    "err": "", // error code if any
    "errmsg": "" // default English error message
  },
  "result": {
    "name": "ecosystem-platform-api", // name of the API
    "healthy": false, // overall health of the API (true or false)
    "checks": [
      {
        "name": "", // name of the health check
        "healthy": true, // result of the health check
        "err": "", // error code, if any
        "errmsg": "" // default English error message 
      }
    ]
  }
}
```

### Response Overall

Health check result is explained in more detail below:

```javascript
"result": {
    "name": "ecosystem-platform-api", // name of the API
    "healthy": false, // overall health of the API (true or false)
    "checks": ...
}
```
* **name**: Name of the API whose health is being checked.
* **healthy**: Overall health of the API. If all the checks pass this is set to true, otherwise it is set to false.

### Response Detailed

```javascript
"checks": [
      {
        "name": "", // name of the health check
        "healthy": true, // result of the health check
        "err": "", // error code, if any
        "errmsg": "" // default English error message 
      }
    ]
```

* **checks**: This is an array of health checks, each giving more details about the check:
   * **name**: service checked
   * **healthy**: true/false
   * **err**: pre-published Error Code, in case the check failed.
   * **errmsg**: english error message, in case the check failed.

# Example
For reference, below is a sample response from Ecosystem Platform API Health Check API:
```javascript
{
  "id": "ekstep.ecosystem-api.health",
  "ver": "1.0",
  "ets": "1467613229",
  "params": {
    "resmsgid": "6bdc22f082f2b4cbe8fd39a3c0b0089f46f57fa7",
    "msgid": "",
    "status": "successful",
    "err": "",
    "errmsg": ""
  },
  "result": {
    "name": "ecosystem-platform-api",
    "healthy": true,
    "checks": [
      {
        "name": "Database",
        "healthy": true,
        "err": "",
        "errmsg": ""
      },
      {
        "name": "ekstep.composite-search.search",
        "healthy": true,
        "err": "",
        "errmsg": ""
      },
      {
        "name": "S3",
        "healthy": true,
        "err": "",
        "errmsg": ""
      }
    ]
  }
}
```