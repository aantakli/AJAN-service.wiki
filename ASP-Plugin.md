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

## ASP Domain Information

## ASP Rule Set Location

## ASP Write

**Description:** *This configuration object defines where and how the result of the used solver should be stored in the agent knowledge base. For example, `asp:saveString` can be used to specify whether the result should be saved as a string in addition to an RDF-based representation. With `asp:contextBase` you have to specify under which URIs the respective stable models (in form of a named graph) are stored. With `asp:random` you can specify whether only one stable model should be selected and stored randomly. Finally, the storage location must be specified with `bt:targetBase`.*

### Properties

| Property (RDF)          | Value (RDF) |
|-------------------------|-------------|
| Namespace (@prefix asp:) | URL (<http://www.ajan.de/behavior/asp-ns#>) |
| Type (rdf:type)         | Problem Node (asp:Write) |
| Save as String (asp:saveString) | \<boolean\> (\"true/false\"^^xsd:boolean) |
| Result Graph Name (asp:contextBase) | \<URI\> (\"some URI\"^^xsd:anyUri) |
| Save Random Result (asp:random) | \<boolean\> (\"true/false\"^^xsd:boolean) |
| Target Base (bt:targetBase) | \<URI\> (\"some URI\"^^xsd:anyUri) |
