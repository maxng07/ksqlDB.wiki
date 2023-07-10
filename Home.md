## Welcome to the ksqlDB wiki!

The documentation of ingesting JSON document into ksqlDB stream is over here instead of the main page.

With JSON, you can determine which key you want it ingest into ksqlDB stream. When you create the stream, you can define the JSON key. Special system is require if your JSON contains array or a struct.

Example of JSON struct <br>
"chunk-header": { <br>
        "timestamp": 1688299607, <br>
        "engine-type": "avenger", <br>
        "engine-version": "0.0.3.1", <br>
        "node-id": "xxxxxx3b-be74-57f2-91cd-50609364yyyy" <br>
    }, <br>

Example of JSON array <br>
"dns-message": { </br>
        "id": 33018, </br>
        "rcode": "noerror", </br>
        "opcode": "query",
        "flags": ["qr", "rd", "ra"], </br>
        "question": [ </br>
            { </br>
                "name": "www.akamai.com.", </br>
                "rdclass": "IN", </br>
                "rdtype": "A" </br>
            } </br>
        ], </br>


