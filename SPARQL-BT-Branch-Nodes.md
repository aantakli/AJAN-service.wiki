## SPARQL-BT Executor

**Implementation:** https://github.com/aantakli/AJAN-service/blob/master/behaviour/src/main/java/de/dfki/asr/ajan/behaviour/nodes/branch/Executor.java

**States:** SUCCEEDED || RUNNING || FAILED depending on child state.

**Description:** *A SBT Executor composite node can have multiple child nodes, where only one child node is executed per Executor call, depending on the agent knowledge. The selection of the next child node to execute is done by a SPARQL 1.1 SELECT query. The complete SPARQL 1.1 language space with regard to SELECT operations can be used for this purpose. Here an integer value representing the position or index of the respective child, starting with 0, is defined through the WHERE clause of the query and bound to a specified SPARQL 1.1 variable (?intValue). If multiple values are bound to this variable, one is selected randomly. A SBT Executor node returns the status of the executed child node (SUCCEEDED, FAILED or RUNNING) or FAILED if the selected child node does not exist.*

### Properties

| Property (RDF)            | Value (RDF) |
|---------------------------|-------------|
| Namespace (@prefix bt:)   | URL (<http://www.ajan.de/behavior/bt-ns#>) |
| Type (rdf:type)           | Executor Node (bt:Executor) |
| Class (rdfs:subClassOf)   | Composite Node (bt:Composite) |
| Label (rdfs:label)        | \<string\> (\"some label\"^^xsd:string) |
| Selection (bt:selectChild)| Int Value as a SELECT Query (bt:IntValue) |
| Children (bt:hasChildren) | List of SBT-Nodes (bt:Task) |

### Example in [Turtle/RDF] (comments strat with: #)

```rdf
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix bt: <http://www.ajan.de/behavior/bt-ns#> .
@prefix ajan: <http://www.ajan.de/ajan-ns#> .

_:ExecutorX # Instance URI
	a bt:Executor ;
	rdfs:label "some executor"^^xsd:string ;
	bt:selectChild [
		a bt:IntValue ;
		bt:query [
			a bt:SelectQuery ;
			bt:originBase ajan:AgentKnowledge ;
			bt:sparql """
				PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
				PREFIX mosim: <http://www.dfki.de/mosim-ns#>

				SELECT ?intValue
				WHERE {
					?task rdf:type mosim:Task .
					?task mosim:operation ?operation .
					BIND (IF ( CONTAINS(?operation,"Rough"), 1, 
						  IF ( CONTAINS(?operation,"Exact"), 1, 
						  IF ( CONTAINS(?operation,"Stick"), 1,
						  IF ( CONTAINS(?operation,"Remove"), 1, 
						  IF ( CONTAINS(?operation,"Loose"), 2,
						  IF ( CONTAINS(?operation,"Fully"), 2,
						  IF ( CONTAINS(?operation,"Torque"), 2,
						  IF ( CONTAINS(?operation,"Untighten"), 2,
						  IF ( CONTAINS(?operation,"Visual"), 3,
						  IF ( CONTAINS(?operation,"Manual"), 3,
						  IF ( CONTAINS(?operation,"Adapt"), 3,
						  0))))))))))) as ?intValue)
					{ SELECT ?task
					WHERE {
						?running mosim:runningTask ?task .
					}}
				}"""^^xsd:string ;
		]
	] ;
	bt:hasChildren (
		# all executable child nodes
		_:SomeNode1
		_:SomeNode2
		_:SomeNode3
	) .
```

<hr>

## SPARQL-BT Repeater

**Implementation:** https://github.com/aantakli/AJAN-service/blob/master/behaviour/src/main/java/de/dfki/asr/ajan/behaviour/nodes/branch/Repeater.java

**States:** SUCCEEDED || RUNNING || FAILED depending on child state.

**Description:** *The SBT repeater decorator node can have only one child node. This child node is executed several times per repeater call, depending on the agent knowledge. The definition of the iterations is done by a SPARQL 1.1 SELECT query. The complete SPARQL 1.1 language space with regard to SELECT operations can be used for this purpose. A specified SPARQL 1.1 variable (?intValue) is used to bind a positive integer value, defined by the WHERE clause of the query, that represents the number of rounds, starting with 0. If multiple values are bound to this variable, one is selected randomly. A SBT Repeater node returns three states after execution: SUCCEEDED, if all iterations are executed; FAILED if a malformed iteration number is defined; and RUNNING while the decorator is running.*

### Properties

| Property (RDF)            | Value (RDF) |
|---------------------------|-------------|
| Namespace (@prefix bt:)   | URL (<http://www.ajan.de/behavior/bt-ns#>) |
| Type (rdf:type)           | Repeater Node (bt:Repeater) |
| Class (rdfs:subClassOf)   | Decorator Node (bt:Decorator) |
| Label (rdfs:label)        | \<string\> (\"some label\"^^xsd:string) |
| Times (bt:setTimes)       | \<int\> (\"123\"^^xsd:integer) or URL (bt:IntValue) |
| Child (bt:hasChild)       | SBT-Node to execute (bt:Task) |

### Example in [Turtle/RDF] (comments strat with: #)

```rdf
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix bt: <http://www.ajan.de/behavior/bt-ns#> .
@prefix ajan: <http://www.ajan.de/ajan-ns#> .

_:RepeaterX # Instance URI
	a bt:Repeater ;
	bt:setTimes [
		a bt:IntValue ;
		bt:query [
			a bt:SelectQuery ;
			bt:originBase ajan:AgentKnowledge ;
			bt:sparql """
				PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
				PREFIX mosim: <http://www.dfki.de/mosim-ns#>
			
				SELECT (count(?task) as ?intValue)
				WHERE {
					?task rdf:type mosim:Task .
					?some mosim:runningTask ?running .
					FILTER (?task != ?running)
				}"""^^xsd:string ;
			]
		] ;
	bt:hasChild :someSubTree # some SBT node .
```

<hr>

## SPARQL-BT Load Behavior

**Implementation:** https://github.com/aantakli/AJAN-service/blob/master/behaviour/src/main/java/de/dfki/asr/ajan/behaviour/nodes/branch/LoadBehavior.java

**States:** SUCCEEDED || FAILED depending on the loaded and executed child state

**Description:** *A SBT Load Behavior node is a SBT branch node that loads and executes RDF defined SBTs. It returns two states after execution: SUCCEEDED and FAILED. The parameter bt:resetBehavior is used to decide whether the defined SBT is reloaded with each execution of this Load Behavior  node. This node type can be used to execute predefined SBTs but also SBTs generated dynamically by the agent itself (e.g. by a planner). Thereby, it performs one SPARQL 1.1 Construct query on a defined RDF dataset, to get the URI of the SBT (from http://www.w3.org/1999/02/22-rdf-syntax-ns#type http://www.ajan.de/behavior/bt-ns#BehaviorTree) to be loaded. In the constructed graph, the desired URI MUST be marked with the predicate http://www.ajan.de/ajan-ns#bt. The dataset can be a default graph or a named graph and is represented by its SPARQL endpoint URI. To define a SPARQL Construct query, the complete language space of the SPARQL 1.1 language with regard to Construct operations can be used.*

### Properties

| Property (RDF)           | Value (RDF) |
|--------------------------|-------------|
| Namespace (@prefix bt:)  | URL (<http://www.ajan.de/behavior/bt-ns#>) |
| Type (rdf:type)          | Load Behavior Node (bt:LoadBehavior) |
| Class (rdfs:subClassOf)  | Branch Node (bt:Branch) |
| Label (rdfs:label)       | \<string\> (\"some label\"^^xsd:string) |
| Reset (bt:resetBehavior) | boolean (true or false) |
| Query (bt:behaviorUri)   | Construct query (bt:ConstructQuery) |

### Example in [Turtle/RDF] (comments strat with: #)

```rdf
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix bt: <http://www.ajan.de/behavior/bt-ns#> .
@prefix ajan: <http://www.ajan.de/ajan-ns#> .

:LoadDynamicBehavior
	a bt:LoadBehavior ;
	rdfs:label "load(DynamicBehavior)" ;
	bt:resetBehavior true ;
	bt:behaviorUri [
		a bt:ConstructQuery ;
		bt:originBase ajan:BehaviorKnowledge ;
		bt:sparql """
			PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
			PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
			PREFIX bt: <http://www.ajan.de/behavior/bt-ns#>
		
			CONSTRUCT {
				<http://ajan/some> <http://www.ajan.de/ajan-ns#bt> ?behavior .
			}
			WHERE {
				?behavior rdf:type bt:BehaviorTree .
				?behavior rdfs:label "DynamicBehavior" .
			}"""^^xsd:string ;
		] .
```

<hr>

## SPARQL-BT Sequence (StandardBTNodes Plugin)

**Implementation:** https://github.com/aantakli/AJAN-service/blob/master/pluginsystem/plugins/StandardBTNodes/src/main/java/de/dfki/asr/ajan/pluginsystem/standardbtnodes/extensions/Sequence.java

**States:** SUCCEEDED || RUNNING || FAILED depending on child state.

**Description:** Please visit for an node description: [https://github.com/libgdx/gdx-ai/wiki/Behavior-Trees#sequence]

### Properties

| Property (RDF)            | Value (RDF) |
|---------------------------|-------------|
| Namespace (@prefix bt:)   | URL (<http://www.ajan.de/behavior/bt-ns#>) |
| Type (rdf:type)           | Sequence Node (bt:Sequence) |
| Class (rdfs:subClassOf)   | Composite Node (bt:Composite) |
| Label (rdfs:label)        | \<string\> (\"some label\"^^xsd:string) |
| Children (bt:hasChildren) | List of SBT-Nodes (bt:Task) |

### Example in [Turtle/RDF] (comments strat with: #)

```rdf
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix bt: <http://www.ajan.de/behavior/bt-ns#> .

_:SequenceX # Instance URI
	a bt:Sequence ;
	rdfs:label "some sequence"^^xsd:string ;
	bt:hasChildren (
		:ReachObject # some SBT node
		:CarryObject # some SBT node
		)
	].
```

<hr>

## SPARQL-BT Priority (StandardBTNodes Plugin)

**Implementation:** https://github.com/aantakli/AJAN-service/blob/master/pluginsystem/plugins/StandardBTNodes/src/main/java/de/dfki/asr/ajan/pluginsystem/standardbtnodes/extensions/Priority.java

**States:** SUCCEEDED || RUNNING || FAILED depending on child state.

**Description:** Please visit for an node description: https://github.com/libgdx/gdx-ai/wiki/Behavior-Trees#selector

### Properties

| Property (RDF)            | Value (RDF) |
|---------------------------|-------------|
| Namespace (@prefix bt:)   | URL (<http://www.ajan.de/behavior/bt-ns#>) |
| Type (rdf:type)           | Priority Node (bt:Priority) |
| Class (rdfs:subClassOf)   | Composite Node (bt:Composite) |
| Label (rdfs:label)        | \<string\> (\"some label\"^^xsd:string) |
| Children (bt:hasChildren) | List of SBT-Nodes (bt:Task) |

### Example in [Turtle/RDF] (comments strat with: #)

```rdf
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix bt: <http://www.ajan.de/behavior/bt-ns#> .

_:PriorityX # Instance URI
	a bt:Priority ;
	rdfs:label "some priority"^^xsd:string ;
	bt:hasChildren (
		:AtTightenTarget # some SBT node
		:WalkToTightenObject # some SBT node
		)
	] .
```

<hr>

## SPARQL-BT Parallel (StandardBTNodes Plugin)

**Implementation:** https://github.com/aantakli/AJAN-service/blob/master/pluginsystem/plugins/StandardBTNodes/src/main/java/de/dfki/asr/ajan/pluginsystem/standardbtnodes/extensions/Parallel.java

**States:** SUCCEEDED || RUNNING || FAILED depending on child state.

**Description:** Please visit for an node description: https://github.com/libgdx/gdx-ai/wiki/Behavior-Trees#parallel (Sequence Policy)

### Properties

| Property (RDF)            | Value (RDF) |
|---------------------------|-------------|
| Namespace (@prefix bt:)   | URL (<http://www.ajan.de/behavior/bt-ns#>) |
| Type (rdf:type)           | Parallel Node (bt:Parallel) |
| Class (rdfs:subClassOf)   | Composite Node (bt:Composite) |
| Label (rdfs:label)        | \<string\> (\"some label\"^^xsd:string) |
| Join Status (bt:join)     | \<boolean\> (\"true\"^^xsd:boolean) |
| Children (bt:hasChildren) | List of SBT-Nodes (bt:Task) |

### Example in [Turtle/RDF] (comments strat with: #)

```rdf
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix bt: <http://www.ajan.de/behavior/bt-ns#> .

_:PriorityX # Instance URI
	a bt:Parallel;
	rdfs:label "some parallel"^^xsd:string ;
	bt:join "true"^^xsd:boolean;
	bt:hasChildren (
		# all executable child nodes
		_:SomeNode1
		_:SomeNode2
		_:SomeNode3
		)
	] .
```
<hr>

## SPARQL-BT PrioParallel (StandardBTNodes Plugin)

**Implementation:** https://github.com/aantakli/AJAN-service/blob/master/pluginsystem/plugins/StandardBTNodes/src/main/java/de/dfki/asr/ajan/pluginsystem/standardbtnodes/extensions/PrioParallel.java

**States:** SUCCEEDED || RUNNING || FAILED depending on child state.

**Description:** Please visit for an node description: https://github.com/libgdx/gdx-ai/wiki/Behavior-Trees#parallel (Selector Policy)

### Properties

| Property (RDF)            | Value (RDF) |
|---------------------------|-------------|
| Namespace (@prefix bt:)   | URL (<http://www.ajan.de/behavior/bt-ns#>) |
| Type (rdf:type)           | Parallel Node (bt:Parallel) |
| Class (rdfs:subClassOf)   | Composite Node (bt:Composite) |
| Label (rdfs:label)        | \<string\> (\"some label\"^^xsd:string) |
| Join Status (bt:join)     | \<boolean\> (\"true\"^^xsd:boolean) |
| Children (bt:hasChildren) | List of SBT-Nodes (bt:Task) |

### Example in [Turtle/RDF] (comments strat with: #)

```rdf
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix bt: <http://www.ajan.de/behavior/bt-ns#> .

_:PrioParallelX # Instance URI
	a bt:PrioParallel;
	rdfs:label "some parallel"^^xsd:string ;
	bt:join "true"^^xsd:boolean;
	bt:hasChildren (
		# all executable child nodes
		_:SomeNode1
		_:SomeNode2
		_:SomeNode3
		)
	] .
```

<hr>

## SPARQL-BT Until Fail (StandardBTNodes Plugin)

**Implementation:** https://github.com/aantakli/AJAN-service/blob/master/pluginsystem/plugins/StandardBTNodes/src/main/java/de/dfki/asr/ajan/pluginsystem/standardbtnodes/extensions/UntilFail.java

**States:** RUNNING || FAILED depending on child state.

**Description:** Please visit for an node description: https://github.com/libgdx/gdx-ai/wiki/Behavior-Trees#decorator

### Properties

| Property (RDF)            | Value (RDF) |
|---------------------------|-------------|
| Namespace (@prefix bt:)   | URL (<http://www.ajan.de/behavior/bt-ns#>) |
| Type (rdf:type)           | Repeate until Failure Node (bt:UntilFail) |
| Class (rdfs:subClassOf)   | Decorator Node (bt:Decorator) |
| Label (rdfs:label)        | \<string\> (\"some label\"^^xsd:string) |
| Child (bt:hasChild)       | SBT-Node to execute (bt:Task) |

### Example in [Turtle/RDF] (comments strat with: #)

```rdf
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix bt: <http://www.ajan.de/behavior/bt-ns#> .

_:UntilFailX # Instance URI
	a bt:UntilFail ;
	rdfs:label "some until fail"^^xsd:string ;
	bt:hasChild :AtTightenTarget # some SBT node .
```

<hr>

## SPARQL-BT Until Success (StandardBTNodes Plugin)

**Implementation:** https://github.com/aantakli/AJAN-service/blob/master/pluginsystem/plugins/StandardBTNodes/src/main/java/de/dfki/asr/ajan/pluginsystem/standardbtnodes/extensions/UntilSuccess.java

**States:** SUCCEEDED || RUNNING depending on child state.

**Description:** Please visit for an node description: https://github.com/libgdx/gdx-ai/wiki/Behavior-Trees#decorator

### Properties

| Property (RDF)            | Value (RDF) |
|---------------------------|-------------|
| Namespace (@prefix bt:)   | URL (<http://www.ajan.de/behavior/bt-ns#>) |
| Type (rdf:type)           | Repeate until success node (bt:UntilSuccess) |
| Class (rdfs:subClassOf)   | Decorator Node (bt:Decorator) |
| Label (rdfs:label)        | \<string\> (\"some label\"^^xsd:string) |
| Child (bt:hasChild)       | SBT-Node to execute (bt:Task) |

### Example in [Turtle/RDF] (comments strat with: #)

```rdf
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix bt: <http://www.ajan.de/behavior/bt-ns#> .

_:UntilSuccessX # Instance URI
	a bt:UntilSuccess ;
	rdfs:label "some until success"^^xsd:string ;
	bt:hasChild :AtTightenTarget # some SBT node .
```

<hr>

## SPARQL-BT Invert (StandardBTNodes Plugin)

**Implementation:** https://github.com/aantakli/AJAN-service/blob/master/pluginsystem/plugins/StandardBTNodes/src/main/java/de/dfki/asr/ajan/pluginsystem/standardbtnodes/extensions/Inverter.java

**States:** SUCCEEDED || RUNNING || FAILED depending on child state.

**Description:** Please visit for an node description: https://github.com/libgdx/gdx-ai/wiki/Behavior-Trees#decorator

### Properties

| Property (RDF)            | Value (RDF) |
|---------------------------|-------------|
| Namespace (@prefix bt:)   | URL (<http://www.ajan.de/behavior/bt-ns#>) |
| Type (rdf:type)           | Invert child result node (bt:Invert) |
| Class (rdfs:subClassOf)   | Decorator Node (bt:Decorator) |
| Label (rdfs:label)        | \<string\> (\"some label\"^^xsd:string) |
| Child (bt:hasChild)       | SBT-Node to execute (bt:Task) |

### Example in [Turtle/RDF] (comments strat with: #)

```rdf
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix bt: <http://www.ajan.de/behavior/bt-ns#> .

_:InvertX # Instance URI
	a bt:Invert ;
	rdfs:label "some Invert"^^xsd:string ;
	bt:hasChild :AtTightenTarget # some SBT node .
```

<hr>

## SPARQL-BT Random (StandardBTNodes Plugin)

**Implementation:** https://github.com/aantakli/AJAN-service/blob/master/pluginsystem/plugins/StandardBTNodes/src/main/java/de/dfki/asr/ajan/pluginsystem/standardbtnodes/extensions/Randomer.java

**States:** SUCCEEDED || RUNNING || FAILED will be randomly chosen.

**Description:** Please visit for an node description: https://github.com/libgdx/gdx-ai/wiki/Behavior-Trees#decorator

### Properties

| Property (RDF)            | Value (RDF) |
|---------------------------|-------------|
| Namespace (@prefix bt:)   | URL (<http://www.ajan.de/behavior/bt-ns#>) |
| Type (rdf:type)           | Random child result node (bt:Random) |
| Class (rdfs:subClassOf)   | Decorator Node (bt:Decorator) |
| Label (rdfs:label)        | \<string\> (\"some label\"^^xsd:string) |
| Child (bt:hasChild)       | SBT-Node to execute (bt:Task) |

### Example in [Turtle/RDF] (comments strat with: #)

```rdf
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix bt: <http://www.ajan.de/behavior/bt-ns#> .

_:RandomX # Instance URI
	a bt:Random ;
	rdfs:label "some Random"^^xsd:string ;
	bt:hasChild :AtTightenTarget # some SBT node .
```

<hr>

## SPARQL-BT IsFailing (StandardBTNodes Plugin)

**Implementation:** https://github.com/aantakli/AJAN-service/blob/master/pluginsystem/plugins/StandardBTNodes/src/main/java/de/dfki/asr/ajan/pluginsystem/standardbtnodes/extensions/IsFailing.java

**States:** RUNNING || FAILED depending on child state.

**Description:** Please visit for an node description: https://github.com/libgdx/gdx-ai/wiki/Behavior-Trees#decorator

### Properties

| Property (RDF)            | Value (RDF) |
|---------------------------|-------------|
| Namespace (@prefix bt:)   | URL (<http://www.ajan.de/behavior/bt-ns#>) |
| Type (rdf:type)           | Child will always fail node (bt:IsFailing) |
| Class (rdfs:subClassOf)   | Decorator Node (bt:Decorator) |
| Label (rdfs:label)        | \<string\> (\"some label\"^^xsd:string) |
| Child (bt:hasChild)       | SBT-Node to execute (bt:Task) |

### Example in [Turtle/RDF] (comments strat with: #)

```rdf
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix bt: <http://www.ajan.de/behavior/bt-ns#> .

_:FailX # Instance URI
	a bt:IsFailing ;
	rdfs:label "some Fail"^^xsd:string ;
	bt:hasChild :AtTightenTarget # some SBT node .
```

<hr>

## SPARQL-BT IsSucceeding (StandardBTNodes Plugin)

**Implementation:** https://github.com/aantakli/AJAN-service/blob/master/pluginsystem/plugins/StandardBTNodes/src/main/java/de/dfki/asr/ajan/pluginsystem/standardbtnodes/extensions/IsSucceeding.java

**States:** SUCCEEDED || RUNNING depending on child state.

**Description:** Please visit for an node description: https://github.com/libgdx/gdx-ai/wiki/Behavior-Trees#decorator

### Properties

| Property (RDF)            | Value (RDF) |
|---------------------------|-------------|
| Namespace (@prefix bt:)   | URL (<http://www.ajan.de/behavior/bt-ns#>) |
| Type (rdf:type)           | Child will always succeed node (bt:IsSucceeding) |
| Class (rdfs:subClassOf)   | Decorator Node (bt:Decorator) |
| Label (rdfs:label)        | \<string\> (\"some label\"^^xsd:string) |
| Child (bt:hasChild)       | SBT-Node to execute (bt:Task) |

### Example in [Turtle/RDF] (comments strat with: #)

```rdf
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix bt: <http://www.ajan.de/behavior/bt-ns#> .

_:SuccessX # Instance URI
	a bt:IsSucceeding ;
	rdfs:label "some Success"^^xsd:string ;
	bt:hasChild :AtTightenTarget # some SBT node .
```

[Turtle/RDF]: https://en.wikipedia.org/wiki/Turtle_(syntax)