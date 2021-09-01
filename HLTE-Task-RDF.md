Basically, an **HLTE Task** resource (the RDF representation of a High Level Task Editor Task) from RDF type `mosim:Task` (where `mosim:` is the @prefix of http://www.ajan.de/mosim-ns#) has the following parameters: 

* `rdf:type` \<URI\> (`mosim:CoSimulator`)
* `mosim:host` \<xsd:string\>
* `mosim:port` \<xsd:integer\>
* `mosim:eventType` \<xsd:string\>
* `mosim:callback` \<xsd:integer\>

#### Output stored in the Target Base

```rdf
@prefix mosim: <http://www.ajan.de/mosim-ns#> .

_:abce # Instance URI
	a mosim:CoSimulator ;
	mosim:host "http://localhost" ;
	mosim:port 9090 ;
	mosim:eventType "end" ;
	mosim:callback 8093 .
```