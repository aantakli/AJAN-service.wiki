The AJAN SBT node extensions described in this section (https://github.com/aantakli/AJAN-service/tree/master/pluginsystem/plugins/MOSIMPlugin) were developed in the EU project MOSIM. For more information visit the MOSIM [website](https://mosim.eu/).

# Leaf Nodes

## SPARQL-BT MOSIM Create Callback Server

**Implementation:** https://github.com/aantakli/AJAN-service/blob/master/pluginsystem/plugins/MOSIMPlugin/src/main/java/de/dfki/asr/ajan/pluginsystem/mosimplugin/extensions/CreateCallbackServer.java

**States:** SUCCEEDED || FAILED

**Description:** *A SBT MOSIM Create Callback Server is a BT leaf node that creates a AJAN Thrift endpoint with a specified Port to receive MOSIM specific events. These events mostly come from the so-called CoSimulator and indicate the status of an MInstruction. This node fails if a port that is already in use for the endpoint to be created. To specify a port a SPARQL 1.1 SELECT query is used which contains **?port** in the SELECT part. This node reads out ?port to create said endpoint. If more than one integer data is bound with **?port**, the first entry is used for the port. If no data is bound with ?port or the value is not an integer this node returns FAILED.*

### Properties

| Property (RDF)          | Value (RDF) |
|-------------------------|-------------|
| Namespace (@prefix bt-mosim:) | URL (<http://www.ajan.de/behavior/mosim-ns#>) |
| Type (rdf:type)         | Condition Node (bt-mosim:CreateCallbackServer) |
| Class (rdfs:subClassOf) | Leaf Node (bt:Leaf) |
| Label (rdfs:label)      | \<string\> (\"some label\"^^xsd:string) |
| Query (bt-mosim:callback) | SELECT Query (bt:SelectQuery) |

### Example in [Turtle/RDF] (comments strat with: #)

```rdf
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix bt: <http://www.ajan.de/behavior/bt-ns#> .
@prefix ajan: <http://www.ajan.de/ajan-ns#> .
@prefix bt-mosim: <http://www.ajan.de/behavior/mosim-ns#> .

:CreateCallbackServerX # Instance URI
	a bt-mosim:CreateCallbackServer;
	rdfs:label "CreateCallbackServerX"^^xsd:string ;
	bt-mosim:callback [
		a bt:SelectQuery ;
		bt:originBase ajan:AgentKnowledge ;
		bt:sparql """
			SELECT ?port
			WHERE {
				VALUES ?port {8093}
		}"""^^xsd:string ;
	] .
```

<hr>

## SPARQL-BT MOSIM Create Callback Server

**Implementation:** https://github.com/aantakli/AJAN-service/blob/master/pluginsystem/plugins/MOSIMPlugin/src/main/java/de/dfki/asr/ajan/pluginsystem/mosimplugin/extensions/DeleteCallbackServer.java

**States:** SUCCEEDED || FAILED

**Description:** *A SBT MOSIM Delete Callback Server is a BT leaf node that deletes a AJAN Thrift endpoint with a specified Port. This node fails if the selected port does not exist. To specify a port a SPARQL 1.1 SELECT query is used which contains **?port** in the SELECT part. This node reads out ?port to create said endpoint. If more than one integer data is bound with **?port**, the first entry is used for the port. If no data is bound with ?port or the value is not an integer this node returns FAILED.*

### Properties

| Property (RDF)          | Value (RDF) |
|-------------------------|-------------|
| Namespace (@prefix bt-mosim:) | URL (<http://www.ajan.de/behavior/mosim-ns#>) |
| Type (rdf:type)         | Condition Node (bt-mosim:DeleteCallbackServer) |
| Class (rdfs:subClassOf) | Leaf Node (bt:Leaf) |
| Label (rdfs:label)      | \<string\> (\"some label\"^^xsd:string) |
| Query (bt-mosim:callback) | SELECT Query (bt:SelectQuery) |

### Example in [Turtle/RDF] (comments strat with: #)

```rdf
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix bt: <http://www.ajan.de/behavior/bt-ns#> .
@prefix ajan: <http://www.ajan.de/ajan-ns#> .
@prefix bt-mosim: <http://www.ajan.de/behavior/mosim-ns#> .

:DeleteCallbackServerX # Instance URI
	a bt-mosim:DeleteCallbackServer;
	rdfs:label "DeleteCallbackServerX"^^xsd:string ;
	bt-mosim:callback [
		a bt:SelectQuery ;
		bt:originBase ajan:AgentKnowledge ;
		bt:sparql """
			SELECT ?port
			WHERE {
				VALUES ?port {8093}
		}"""^^xsd:string ;
	] .
```

<hr>