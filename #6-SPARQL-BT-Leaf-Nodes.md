## SPARQL-BT Condition

<img width="200" alt="SBT_Condition" src="uploads/00f095a2880d51d48d655965943c7f8c/Condition.PNG"> 

*A SBT Condition is a BT leaf node that makes a binary statement about the presence of a graph-pattern in an RDF dataset. It returns two states after execution: SUCCEEDED and FAILED and can be used to formulate state conditions of an agent. Thereby, it performs one SPARQL 1.1 ASK query on a defined RDF dataset. The dataset can be a default graph or a named graph and is represented by its SPARQL endpoint URI. To define a SPARQL ASK query, the complete language space of the SPARQL 1.1 language with regard to ASK operations can be used.*

| Property (RDF)          | Value (RDF) |
|-------------------------|-------------|
| Namespace (@prefix bt:) | URL (<http://www.ajan.de/behavior/bt-ns#>) |
| Type (rdf:type)         | Condition Node (bt:Update) |
| Class (rdfs:subClassOf) | Leaf Node (bt:Leaf) |
| Label (rdfs:label)      | \<string\> (\"some label\"^^xsd:string) |
| Query (bt:query)        | ASK Query (bt:AskQuery) |

**States:** {+SUCCEEDED+} || {-FAILED-}

### Example in [Turtle/RDF] (comments strat with: #)

```rdf
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix bt: <http://www.ajan.de/behavior/bt-ns#> .
@prefix ajan: <http://www.ajan.de/ajan-ns#> .

:CheckHandNeeded # Instance URI
	a bt:Condition;
	rdfs:label "CheckHandNeeded"^^xsd:string ;
	bt:query [
		a bt:AskQuery ;
		bt:originBase ajan:AgentKnowledge ;
		bt:sparql """
			PREFIX test: <http://test/>
			PREFIX mosim: <http://www.dfki.de/mosim-ns#>
			PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
			ASK
			WHERE {
				test:TightenGoalTool rdf:value ?tool .
				?tool mosim:type ?toolName .
				FILTER CONTAINS(STR(?toolName), "Hand" )
		}"""^^xsd:string ;
	] .
```

<hr>

## SPARQL-BT Update

<img width="200" alt="SBT_Condition" src="uploads/9249188589b6d869124ab001c4b021d4/Update.PNG">

*This leaf node returns two states after execution: SUCCEEDED and FAILED and can be used to create, delete or update RDF data. Thereby, it performs one SPARQL 1.1 UPDATE query on a defined RDF dataset. The dataset can be a default graph or a named graph and is represented by its SPARQL endpoint URI. To define a SPARQL UPDATE query, the complete language space of the SPARQL 1.1 UPDATE language can be used.*

| Property (RDF)          | Value (RDF) |
|-------------------------|-------------|
| Namespace (@prefix bt:) | URL (<http://www.ajan.de/behavior/bt-ns#>) |
| Type (rdf:type)         | Update Node (bt:Update) |
| Class (rdfs:subClassOf) | Leaf Node (bt:Leaf) |
| Label (rdfs:label)      | \<string\> (\"some label\"^^xsd:string) |
| Query (bt:query)        | UPDATE Query (bt:UpdateQuery) |

**States:** {+SUCCEEDED+} || {-FAILED-} 

### Example in [Turtle/RDF] (comments strat with: #)

```rdf
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix bt: <http://www.ajan.de/behavior/bt-ns#> .
@prefix ajan: <http://www.ajan.de/ajan-ns#> .

:SetFocus # Instance URI
	a bt:Update ;
	rdfs:label "SetFocus?!"^^xsd:string ;
	bt:query [
		a bt:UpdateQuery ;
		bt:originBase ajan:AgentKnowledge ;
		bt:sparql """
			PREFIX mosim: <http://www.dfki.de/mosim-ns#>

			DELETE { ?running mosim:runningTask ?task . }
			INSERT { ?running mosim:runningTask ?newTask . }
			WHERE {
				?running mosim:runningTask ?task .
				?task mosim:step ?step .
				?newTask a mosim:Task .
				?newTask mosim:step ?newStep .
			
				FILTER (?newStep = ?step+1)
				FILTER (?newTask != ?task)
			}"""^^xsd:string ;
	] .
```

<hr>

## SPARQL-BT Succeess (StandardBTNodes Plugin)

Please visit for an node description: https://github.com/libgdx/gdx-ai/wiki/Behavior-Trees#leaf-tasks

| Property (RDF)            | Value (RDF) |
|---------------------------|-------------|
| Namespace (@prefix bt:)   | URL (<http://www.ajan.de/behavior/bt-ns#>) |
| Type (rdf:type)           | Child will always succeed node (bt:Succeess) |
| Class (rdfs:subClassOf)   | Leaf Node (bt:Leaf) |
| Label (rdfs:label)        | \<string\> (\"some label\"^^xsd:string) |

**States:** {+SUCCEEDED+}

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

Please visit for an node description: https://github.com/libgdx/gdx-ai/wiki/Behavior-Trees#leaf-tasks

| Property (RDF)            | Value (RDF) |
|---------------------------|-------------|
| Namespace (@prefix bt:)   | URL (<http://www.ajan.de/behavior/bt-ns#>) |
| Type (rdf:type)           | Will always fail node (bt:Fail) |
| Class (rdfs:subClassOf)   | Leaf Node (bt:Leaf) |
| Label (rdfs:label)        | \<string\> (\"some label\"^^xsd:string) |

**States:** {-FAILED-}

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

<img width="200" alt="SBT_Fail" src="uploads/a5b4804c94ff520f4dff8eb8f175abf1/Wait.PNG">

Please visit for an node description: https://github.com/libgdx/gdx-ai/wiki/Behavior-Trees#leaf-tasks

| Property (RDF)            | Value (RDF) |
|---------------------------|-------------|
| Namespace (@prefix bt:)   | URL (<http://www.ajan.de/behavior/bt-ns#>) |
| Type (rdf:type)           | Will wait node (bt:Wait) |
| Class (rdfs:subClassOf)   | Leaf Node (bt:Leaf) |
| Label (rdfs:label)        | \<string\> (\"some label\"^^xsd:string) |
| Time (bt:milliseconds)   | \<integer\> (\"123\"^^xsd:integer) |

**States:** {+SUCCEEDED+}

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