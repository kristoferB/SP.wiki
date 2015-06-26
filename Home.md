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

Här bör vi lägga in hur man jobbar på scala sidan och mot bussen