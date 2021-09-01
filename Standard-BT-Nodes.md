# Leaf Nodes

## SPARQL-BT Success (StandardBTNodes Plugin)

**Implementation:** https://github.com/aantakli/AJAN-service/blob/master/pluginsystem/plugins/StandardBTNodes/src/main/java/de/dfki/asr/ajan/pluginsystem/standardbtnodes/extensions/Success.java

**States:** SUCCEEDED

**Description:** Please visit for an node description: https://github.com/libgdx/gdx-ai/wiki/Behavior-Trees#leaf-tasks

### Properties

| Property (RDF)            | Value (RDF) |
|---------------------------|-------------|
| Namespace (@prefix bt:)   | URL (<http://www.ajan.de/behavior/bt-ns#>) |
| Type (rdf:type)           | Child will always succeed node (bt:Succeess) |
| Class (rdfs:subClassOf)   | Leaf Node (bt:Leaf) |
| Label (rdfs:label)        | \<string\> (\"some label\"^^xsd:string) |

### Example in [Turtle/RDF] (comments strat with: #)

```rdf
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix bt: <http://www.ajan.de/behavior/bt-ns#> .

_:SuccessX # Instance URI
	a bt:Succeess ;
	rdfs:label "some Success"^^xsd:string .
```

<hr>

## SPARQL-BT Fail (StandardBTNodes Plugin)

**Implementation:** https://github.com/aantakli/AJAN-service/blob/master/pluginsystem/plugins/StandardBTNodes/src/main/java/de/dfki/asr/ajan/pluginsystem/standardbtnodes/extensions/Fail.java

**States:** FAILED

**Description:** Please visit for an node description: https://github.com/libgdx/gdx-ai/wiki/Behavior-Trees#leaf-tasks

### Properties

| Property (RDF)            | Value (RDF) |
|---------------------------|-------------|
| Namespace (@prefix bt:)   | URL (<http://www.ajan.de/behavior/bt-ns#>) |
| Type (rdf:type)           | Will always fail node (bt:Fail) |
| Class (rdfs:subClassOf)   | Leaf Node (bt:Leaf) |
| Label (rdfs:label)        | \<string\> (\"some label\"^^xsd:string) |

### Example in [Turtle/RDF] (comments strat with: #)

```rdf
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix bt: <http://www.ajan.de/behavior/bt-ns#> .

_:FailX # Instance URI
	a bt:Fail ;
	rdfs:label "some Fail"^^xsd:string .
```

<hr>

## SPARQL-BT Wait (StandardBTNodes Plugin)

**Implementation:** https://github.com/aantakli/AJAN-service/blob/master/pluginsystem/plugins/StandardBTNodes/src/main/java/de/dfki/asr/ajan/pluginsystem/standardbtnodes/extensions/Wait.java

**States:** SUCCEEDED || RUNNING

**Description:** Please visit for an node description: https://github.com/libgdx/gdx-ai/wiki/Behavior-Trees#leaf-tasks

### Properties

| Property (RDF)            | Value (RDF) |
|---------------------------|-------------|
| Namespace (@prefix bt:)   | URL (<http://www.ajan.de/behavior/bt-ns#>) |
| Type (rdf:type)           | Will wait node (bt:Wait) |
| Class (rdfs:subClassOf)   | Leaf Node (bt:Leaf) |
| Label (rdfs:label)        | \<string\> (\"some label\"^^xsd:string) |
| Time (bt:milliseconds)   | \<integer\> (\"123\"^^xsd:integer) |

### Example in [Turtle/RDF] (comments strat with: #)

```rdf
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix bt: <http://www.ajan.de/behavior/bt-ns#> .

_:WaitX # Instance URI
	a bt:Wait ;
	rdfs:label "some Wait"^^xsd:string ;
	bt:milliseconds "12345"^^xsd:integer .
```

[1]: https://github.com/libgdx/gdx-ai/wiki/Behavior-Trees
[2]: https://www.w3.org/TR/sparql11-query/
[Turtle/RDF]: https://en.wikipedia.org/wiki/Turtle_(syntax)