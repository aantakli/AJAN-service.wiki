The AJAN SBT node extensions described in this section (https://github.com/aantakli/AJAN-service/tree/master/pluginsystem/plugins/ASPPlugin) were developed and funded in the German Federal Ministry of Education and Research (BMBF) project REACT and the EU funded AIToC.

# Leaf Nodes

## SPARQL-BT ASP Problem node

**Implementation:** https://github.com/aantakli/AJAN-service/blob/master/pluginsystem/plugins/ASPPlugin/src/main/java/de/dfki/asr/ajan/pluginsystem/aspplugin/extensions/Problem.java

**States:** SUCCEEDED || FAILED

**Description:** *A SBT MOSIM Abort Instruction is a BT leaf node aborts one or all running **MMU Instructions** at the **CoSimulator**. For this the CoSimulator needs the ID of the MMU Instruction to be aborted. If no ID is specified (the result of the used SPARQL 1.1 SELECT query is empty), all MMU Instructions are aborted with this SBT node. For this, the address `bt-mosim:host` of the MOSIM **CoSimulator** must be specified (via SPARQL 1.1 SELECT query with variables: **?host** \<string\>, **?port** \<integer\>), the target MMU Instructions `bt-mosim:instructionID` needs to be selected (each via SPARQL 1.1 SELECT query with variables: **?id** \<string\>), as well as the location `bt:targetBase` of the RDF representation of the read **MInstruction** needs to be known to update its state in the Agent Knowledge. If the queries are incorrect, no connection can be made to the **CoSimulator**, or no refered running MMU Instruction could be found, this node is failing and has the status FAILED, otherwise SUCCEEDED. Usually the needed Instruction are already available to the agent and can be queried via `mosim:Instruction` as shown in the following example. The structure of a **Instruction** in AJAN is shown in the chapter [Instruction RDF](https://github.com/aantakli/AJAN-service/wiki/Instruction-RDF).*

### Properties

| Property (RDF)          | Value (RDF) |
|-------------------------|-------------|
| Namespace (@prefix asp:) | URL (<http://www.ajan.de/behavior/asp-ns#>) |
| Namespace (@prefix clingo:) | URL (<http://www.ajan.de/behavior/clingo-ns#>) |
| Type (rdf:type)         | Problem Node (asp:Problem) |
| Class (rdfs:subClassOf) | Leaf Node (bt:Leaf) |
| Label (rdfs:label)      | \<string\> (\"some label\"^^xsd:string) |
| Solver Configuration (asp:config) | Clingo Configuration Definition (e.g. clingo:Config) |
| Domain Information (asp:domain) | CONSTRUCT Query (bt:ConstructQuery) |
| Rule Sets (asp:ruleSets) | Rule Set Location Definition (asp:RuleSetLocation) |
| Result Configuration (asp:write) | ASP Write Definition (asp:Write) |


### Example in [Turtle/RDF] (comments strat with: #)

```rdf

```


# ASP Plugin Object Definitions

## ASP Configuration

**Implementation:** https://github.com/aantakli/AJAN-service/blob/master/pluginsystem/plugins/ASPPlugin/src/main/java/de/dfki/asr/ajan/pluginsystem/aspplugin/extensions/ClingoConfig.java

**Description:** *The configuration object `asp:Config` is used to configure the used ASP solver. In the following example this configuration applies to to the used [Potassco Clingo](https://potassco.org/clingo/) solver. With `clingo:time-limit` the maximum solving time in seconds can be specified. `clingo:execution-limit` specifies how many times the solver should be executed to get a result. `clingo:models` specifies the maximum number of models to be output. `clingo:parallel-mode` specifies on how many threads the solution should be found. This can massively influence the execution time. Finally, `clingo:const` refers to a `clingo:Const` definition with which ASP constants can be specified.*

### Properties

| Property (RDF)          | Value (RDF) |
|-------------------------|-------------|
| Namespace (@prefix clingo:) | URL (<http://www.ajan.de/behavior/clingo-ns#>) |
| Type (rdf:type)         | Clingo Config (clingo:Config) |
| Time Limit (clingo:time-limit) | \<INT\> (\"10\"^^xsd:int) |
| Execution Limit (clingo:execution-limit) | \<INT\> (\"1\"^^xsd:int) |
| Models (clingo:models) | \<INT\> (\"3\"^^xsd:int) |
| Parallel Mode (clingo:parallel-mode) | \<INT\> (\"2\"^^xsd:int) |
| Constant (clingo:const) | Constant (clingo:Constant) |

### Example in [Turtle/RDF] (comments strat with: #)

```rdf
[
   a clingo:Config ;
   clingo:time-limit "10"^^xsd:int ;
   clingo:execution-limit "1"^^xsd:int ;
   clingo:models "3"^^xsd:int ;
   clingo:parallel-mode "2"^^xsd:int ;
   clingo:const (
      [ a clingo:Constant ;
        clingo:name "steps" ;
        clingo:value "4"^^xsd:string ;
      ]
   )
]
```

## ASP Domain Information

**Implementation:** https://github.com/aantakli/AJAN-service/blob/master/behaviour/src/main/java/de/dfki/asr/ajan/behaviour/nodes/query/BehaviorConstructQuery.java

**Description:** *The property `asp:domain` is used to reference an SBT CONSTRUCT query (`bt:ConstructQuery`), which is used to read the desired RDF statements from a defined repository and translate them into ASP facts. This domain information is passed to the solver together with the rule sets described below to determine possible stable models.*

### Properties

| Property (RDF)          | Value (RDF) |
|-------------------------|-------------|
| Namespace (@prefix asp:) | URL (<http://www.ajan.de/behavior/asp-ns#>) |
| Object Pointer (asp:domain)         | SBT CONSTRUCT query (bt:ConstructQuery) |

### Example in [Turtle/RDF] (comments strat with: #)

```rdf
asp:domain [ # bt:ConstructQuery ... ]
```

## ASP Rule Set Location

**Implementation:** https://github.com/aantakli/AJAN-service/blob/master/pluginsystem/plugins/ASPPlugin/src/main/java/de/dfki/asr/ajan/pluginsystem/aspplugin/extensions/RuleSetLocation.java

https://github.com/aantakli/AJAN-service/blob/master/pluginsystem/plugins/ASPPlugin/src/main/java/de/dfki/asr/ajan/pluginsystem/aspplugin/extensions/ASPRules.java

**Description:** *This configuration object is used to specify the location of a rule set. The URI of the desired rule set must be specified with `asp:ruleSet` and its location with `bt:OriginBase`. A single Rule Set is of type `asp:RuleSet` and holds native ASP rules via `asp:asRules`.*

### Properties

| Property (RDF)          | Value (RDF) |
|-------------------------|-------------|
| Namespace (@prefix asp:) | URL (<http://www.ajan.de/behavior/asp-ns#>) |
| Type (rdf:type)         | Rule Set Location (asp:RuleSetLocation) |
| Rule Set (asp:ruleSet) | Rule Set (asp:RuleSet) |
| Origin Base (bt:originBase) | \<URI\> (\"some URI\"^^xsd:anyURI) |

### Example in [Turtle/RDF] (comments strat with: #)

```rdf
[ 
   a asp:RuleSetLocation ;
   asp:ruleSet <http://localhost:8090/rdf4j/repositories/domain#Plugin_Planning_LP> ;
   bt:originBase ajan:DomainKnowledge ;
]
```

```rdf
:Plugin_Planning_LP
   a asp:RuleSet ;
   asp:asRules """
      % -----------------------------------
      % Plug-in Rules
      % -----------------------------------

      plugin_connection_start(CONN,END + 1) :- plugin_connection(CONN), END = 0 .
      plugin_connection_end(CONN,END) :- plugin_position_end(CONN,END) .
   """^^xsd:string .
```

## ASP Write

**Implementation:** https://github.com/aantakli/AJAN-service/blob/master/pluginsystem/plugins/ASPPlugin/src/main/java/de/dfki/asr/ajan/pluginsystem/aspplugin/extensions/ASPWrite.java

**Description:** *This configuration object defines where and how the result of the used solver should be stored in the agent knowledge base. For example, `asp:saveString` can be used to specify whether the result should be saved as a string in addition to an RDF-based representation. With `asp:contextBase` you have to specify under which URIs the respective stable models (in form of a named graph) are stored. With `asp:random` you can specify whether only one stable model should be selected and stored randomly. Finally, the storage location must be specified with `bt:targetBase`.*

### Properties

| Property (RDF)          | Value (RDF) |
|-------------------------|-------------|
| Namespace (@prefix asp:) | URL (<http://www.ajan.de/behavior/asp-ns#>) |
| Type (rdf:type)         | Problem Node (asp:Write) |
| Save as String (asp:saveString) | \<boolean\> (\"true/false\"^^xsd:boolean) |
| Result Graph Name (asp:contextBase) | \<URI\> (\"some URI\"^^xsd:anyURI) |
| Save Random Result (asp:random) | \<boolean\> (\"true/false\"^^xsd:boolean) |
| Target Base (bt:targetBase) | \<URI\> (\"some URI\"^^xsd:anyURI) |

### Example in [Turtle/RDF] (comments strat with: #)

```rdf
[
   a asp:Write ;
   asp:saveString "true"^^xsd:boolean ;
   asp:random "false"^^xsd:boolean ;
   asp:contextBase "http://www.ajan.de/asp/MoveToASP/stableModel/"^^xsd:anyURI ;
   bt:targetBase ajan:AgentKnowledge ;
]
```