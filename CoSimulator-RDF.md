Basically, an **CoSimulator** resource from RDF type `mosim:CoSimulator` (where `mosim:` is the @prefix of http://www.ajan.de/mosim-ns#) has the following parameters: 

**Subject:**

* \<CoSimulator\> is a RDF Blank Node or a URI

**Namspaces:**

* `@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>`
* `@prefix bt-mosim: <http://www.ajan.de/behavior/mosim-ns#>`

**RDF Structure:**

| Subject | Predicate | Object  | Literal Description |
|---------|-----------|---------|--------------------|
| \<CoSimulator\> | rdf:type  | mosim:CoSimulator |  |
| \<CoSimulator\> | mosim:host | \<xsd:string\> | e.g. "http://localhost" |
| \<CoSimulator\> | mosim:port | \<xsd:integer\> | e.g. 9011 |
| \<CoSimulator\> | mosim:eventType | \<xsd:string\> | e.g. "end" |
| \<CoSimulator\> | mosim:callback | \<xsd:integer\> | e.g. 8093 |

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