## Welcome to the ksqlDB wiki!

The documentation of ingesting JSON document into ksqlDB stream is over here instead of the main page.

With JSON data, you can determine which key you want it ingest into ksqlDB stream instead of ingesting all fields. When you create the stream, you can define which of the interested JSON key field. Special syntax is required if your JSON contains array or a struct.

Example of JSON struct <br>
```
"chunk-header": { 
        "timestamp": 1688299607, 
        "engine-type": "avenger", 
        "engine-version": "0.0.3.1", 
        "node-id": "xxxxxx3b-be74-57f2-91cd-50609364yyyy" 
    }, 
```

Example of JSON array <br>
```
 "dns-message": { 
        "id": 33018,
        "rcode": "noerror", 
        "opcode": "query",  
        "flags": ["qr", "rd", "ra"], 
        "question": [ 
            {
                "name": "www.akamai.com.", 
                "rdclass": "IN",
                "rdtype": "A" 
            } 
        ], 
```

To have key field within JSON struct, you will define it with `chunk-header`<STRUCT<timestamp. The same rule applies, "-" hyphen is a reserved word in kafka, to use it you need back quote `` 
