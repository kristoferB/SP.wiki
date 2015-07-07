# Getting Started
Use a REST client plugin for your browser, e.g. Advanced REST Client for Chrome.
Set the correct target URL depending on what object you want to GET or POST.
Set HTTP method to GET or POST depending on if you want to get or send (and get) information.
Set the Content-Type header to application/json.
If you're about to do a POST, copy and paste the payload JSON object (including the curly braces) into the payload section of the REST client.
Then press SEND!
Examples of responses are listed below, so you know briefly what response to expect on each call.

# API Reference
## Models
### Get a List of Models
path: /api/models
method: GET
response:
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

### Create a New Model
path: /api/models
method: POST
payload:
{
    "name": "m2"
}
response:
{
    "id": "5ccdc932-438d-4c45-b947-6dd208e31e31"
    "name": "m2"
    "version": 1
    "attributes": {
        "time": "2015-07-07T15:10:16.970+0200"
    }
}


## Condition:
    conditions: ...
    attributes {
      group: String
      kind: "preconditon" | "postcondition" | "resetcondition" 
    }

## Things 
(We should probably change this)
    statevariable: {
      domain: [elements]  
      range: {start: Int, end: Int, step: Int}  
      boolean: Boolean
    }