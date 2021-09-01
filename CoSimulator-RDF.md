Basically, an **CoSimulator** resource from RDF type `mosim:CoSimulator` (where `mosim:` is the @prefix of http://www.ajan.de/mosim-ns#) created by this node has the following parameters: 

* `rdf:type` \<URI\> (`mosim:CoSimulator`)
* `mosim:host` \<xsd:string\> (Result of `bt-mosim:host`)
* `mosim:port` \<xsd:integer\> (Result of `bt-mosim:host`)
* `mosim:eventType` \<xsd:string\> (Result of `bt-mosim:eventType`)
* `mosim:callback` \<xsd:integer\> (Result of `bt-mosim:callback`)

#### Output stored in the Target Base

```rdf
@prefix mosim: <http://www.ajan.de/mosim-ns#> .

_:abce # Instance URI
	a mosim:CoSimulator ;
	mosim:host "http://localhost" ;
	mosim:port 9090 ;
	mosim:eventType "end" ;
	mosim:callback 8093 .
