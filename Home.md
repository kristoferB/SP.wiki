# REST API

Här bör vi lägga in vårt REST API

### Condition:
    conditions: ...
    attributes {
      group: String
      kind: "preconditon" | "postcondition" | "resetcondition" 
    }

### Things (We should probably change this)
    statevariable: {
      domain: [elements]  
      range: {start: Int, end: Int, step: Int}  
      boolean: Boolean
    }


#Backend

### Services
    // To request a response from the service
    case class Request(service: String,
                   attributes: SPAttributes,
                   ids: List[IDAble] = List())

    // The final answer from the service
    case class Response(ids: List[IDAble],
                   attributes: SPAttributes)

    // If the service takes longer time to answer, it should return these messages
    // will probably incl some kind of response id for 
    case class Progress(attributes: SPAttributes)

Predefined attributes in Request:

    val model: ID // The model id
    val toModel: Boolean // if the result from the service should update the model
    val toBus: Boolean // if the result from the service should be forwarded out on the message bus
    val onlyResponse: Boolean // replies to the asker only when done (used when asking with ? )
    val fillIDs: List[ID] // if exists and ids is empty, the items with these ids will be added 
                          // to the request.ids instead of the complete model