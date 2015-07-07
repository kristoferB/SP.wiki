# Getting Started
1. Use a REST client plugin for your browser, e.g. Advanced REST Client for Chrome.  
2. Set the correct target URL depending on what object you want to GET or POST.  
3. Set HTTP method to GET or POST depending on if you want to get or send (and get) information.  
4. Set the Content-Type header to application/json.  
5. If you're about to do a POST, copy and paste the payload JSON object (including the curly braces) into the payload section of the REST client.  
6. Press SEND.

Examples of responses are listed below, so you know briefly what response to expect on each call.

# API Reference
## Models
### Get a List of Models
path: /api/models  
method: GET  
response:  
```
[
    {
        "id": "5ccdc932-438d-4c45-b947-6dd208e31e31",
        "name": "m2",
        "version": 1,
        "attributes": {
            "time": "2015-07-07T15:10:16.970+0200"
        }
    }
]
```
### Create a New Model
path: /api/models  
method: POST  
payload:  
```
{
    "name": "m2"
}
```
response:  
```
{
    "id": "5ccdc932-438d-4c45-b947-6dd208e31e31"
    "name": "m2"
    "version": 1
    "attributes": {
        "time": "2015-07-07T15:10:16.970+0200"
    }
}
```
## Condition:
```
    "conditions": ...
    "attributes" {
      "group": String
      "kind": "precondition" | "postcondition" | "resetcondition" 
    }
```
## Things 
(We should probably change this)  
```
    "statevariable": {
      "domain": [elements]  
      "range": {"start": Int, "end": Int, "step": Int}  
      "boolean": Boolean
    }
```