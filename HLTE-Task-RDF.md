Basically, an **HLTE Task** resource (the RDF representation of a High Level Task Editor Task) from RDF type `mosim:Task` (where `mosim:` is the @prefix of http://www.ajan.de/mosim-ns#) has the following parameters, by using the resource URI <http://www.ajan.de/ajan-mapping-ns#Task/{$.workers.[*].tasks.[*].taskid}>: 

* `rdf:type` \<URI\> (`mosim:Task`)
* `mosim:taskId` \<xsd:int\> (JSON: {$.workers.[\*].tasks.[\*].taskid})
* `mosim:step` \<xsd:int\> (JSON: {$.workers.[\*].tasks.[\*].step})
* `mosim:operation` \<xsd:string\> (JSON: {$.workers.[\*].tasks.[\*].operation})
* `mosim:part` \<URI\> (URI: `http://www.ajan.de/ajan-mapping-ns#Part/{part.type}/{part.id}`)
* `mosim:tool` \<URI\> (URI: `http://www.ajan.de/ajan-mapping-ns#Tool/{tool.type}/{tool.id}`)

**Part** description with URI `http://www.ajan.de/ajan-mapping-ns#Part/{part.type}/{part.id}` of Task:

* `rdf:type` \<URI\> (`mosim:Part`)
* `mosim:type` \<xsd:int\> (JSON: {$.workers.[\*].tasks.[\*].part.type})
* `mosim:id` \<xsd:int\> (JSON: {$.workers.[\*].tasks.[\*].part.id})

**Tool** description with URI `http://www.ajan.de/ajan-mapping-ns#Tool/{tool.type}/{tool.id}` of Task:

* `rdf:type` \<URI\> (`mosim:Tool`)
* `mosim:type` \<xsd:int\> (JSON: {$.workers.[\*].tasks.[\*].tool.type})
* `mosim:id` \<xsd:int\> (JSON: {$.workers.[\*].tasks.[\*].tool.id})

#### Task stored in the Agent Knowledge

```rdf
@prefix mosim: <http://www.ajan.de/mosim-ns#> .

_:abce # Instance URI
	a mosim:CoSimulator ;
	mosim:host "http://localhost" ;
	mosim:port 9090 ;
	mosim:eventType "end" ;
	mosim:callback 8093 .
```