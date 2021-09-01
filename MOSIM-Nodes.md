The AJAN SBT node extensions described in this section (https://github.com/aantakli/AJAN-service/tree/master/pluginsystem/plugins/MOSIMPlugin) were developed in the EU project MOSIM. For more information visit the MOSIM [website](https://mosim.eu/).

# Leaf Nodes

## SPARQL-BT MOSIM Create Callback Server

**Implementation:** https://github.com/aantakli/AJAN-service/blob/master/pluginsystem/plugins/MOSIMPlugin/src/main/java/de/dfki/asr/ajan/pluginsystem/mosimplugin/extensions/CreateCallbackServer.java

**States:** SUCCEEDED || FAILED

**Description:** *A SBT MOSIM Create Callback Server is a BT leaf node that creates a AJAN Thrift endpoint with a specified Port to receive MOSIM specific events. These events mostly come from the so-called **CoSimulator** and indicate the status of an MInstruction. This node fails if a port that is already in use for the endpoint to be created. To specify a port a SPARQL 1.1 SELECT query is used which contains **?port** in the SELECT part. This node reads out ?port to create said endpoint. If more than one integer data is bound with **?port**, the first entry is used for the port. If no data is bound with ?port or the value is not an integer this node returns FAILED.*

### Properties

| Property (RDF)          | Value (RDF) |
|-------------------------|-------------|
| Namespace (@prefix bt-mosim:) | URL (<http://www.ajan.de/behavior/mosim-ns#>) |
| Type (rdf:type)         | Create Callback Server Node (bt-mosim:CreateCallbackServer) |
| Class (rdfs:subClassOf) | Leaf Node (bt:Leaf) |
| Label (rdfs:label)      | \<string\> (\"some label\"^^xsd:string) |
| Callback (bt-mosim:callback) | SELECT Query (bt:SelectQuery); Variables: ?port |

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

## SPARQL-BT MOSIM Delete Callback Server (opposite of: SPARQL-BT MOSIM Create Callback Server)

**Implementation:** https://github.com/aantakli/AJAN-service/blob/master/pluginsystem/plugins/MOSIMPlugin/src/main/java/de/dfki/asr/ajan/pluginsystem/mosimplugin/extensions/DeleteCallbackServer.java

**States:** SUCCEEDED || FAILED

**Description:** *A SBT MOSIM Delete Callback Server is a BT leaf node that deletes a AJAN Thrift endpoint with a specified Port. This node fails if the selected port does not exist. To specify a port a SPARQL 1.1 SELECT query is used which contains **?port** in the SELECT part. This node reads out ?port to create said endpoint. If more than one integer data is bound with **?port**, the first entry is used for the port. If no data is bound with ?port or the value is not an integer this node returns FAILED.*

### Properties

| Property (RDF)          | Value (RDF) |
|-------------------------|-------------|
| Namespace (@prefix bt-mosim:) | URL (<http://www.ajan.de/behavior/mosim-ns#>) |
| Type (rdf:type)         | Delete Callback Server Node (bt-mosim:DeleteCallbackServer) |
| Class (rdfs:subClassOf) | Leaf Node (bt:Leaf) |
| Label (rdfs:label)      | \<string\> (\"some label\"^^xsd:string) |
| Callback (bt-mosim:callback) | SELECT Query (bt:SelectQuery); Variables: ?port |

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

## SPARQL-BT MOSIM Register Listener

**Implementation:** https://github.com/aantakli/AJAN-service/blob/master/pluginsystem/plugins/MOSIMPlugin/src/main/java/de/dfki/asr/ajan/pluginsystem/mosimplugin/extensions/RegisterListener.java

**States:** SUCCEEDED || FAILED

**Description:** *A SBT MOSIM Register Listener node registers an AJAN Thrift endpoint created with an SBT Create Callback Server node with a specified MOSIM **CoSimulator**, binding a MOSIM event type with that endpoint. For this several parameters of the node have to be set: (1) the MOSIM event type `bt-mosim:eventType` as <string>; (2) the AJAN Thrift endpoint port `bt-mosim:callback` to bind (via SPARQL 1.1 SELECT query with variable: **?port** <integer>); (3) the location `bt-mosim:host` of the **CoSimulator** to use (via SPARQL 1.1 SELECT query with variables: **?host** <string>, **?port** <integer>); and a target base `bt:targetBase` of the agent must be specified. This node fails, thus it returns FAILED, if: the used SPARQL 1.1 SELECT queries do not output tables with the requested variables and data types; if no event type has been defined; or no connection to the selected **CoSimulator** can be established. Otherwise it returns SUCCEEDED. The target base is used to store the specified information about the event and the used **CoSimulator** in the agent knowledge.*

### Properties

| Property (RDF)          | Value (RDF) |
|-------------------------|-------------|
| Namespace (@prefix bt-mosim:) | URL (<http://www.ajan.de/behavior/mosim-ns#>) |
| Type (rdf:type)         | Register Listener Node (bt-mosim:RegisterListener) |
| Class (rdfs:subClassOf) | Leaf Node (bt:Leaf) |
| Label (rdfs:label)      | \<string\> (\"some label\"^^xsd:string) |
| Event Type (bt-mosim:eventType) | \<string\> (\"some label\"^^xsd:string |
| Host (bt-mosim:host) | SELECT Query (bt:SelectQuery); Variables: ?host ?port |
| Callback (bt-mosim:callback) | SELECT Query (bt:SelectQuery); Variables: ?port |
| Target Base (bt:targetBase) | \<URI\> (\"http://...\"^^xsd:anyUri) |

### Example in [Turtle/RDF] (comments strat with: #)

```rdf
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix bt: <http://www.ajan.de/behavior/bt-ns#> .
@prefix ajan: <http://www.ajan.de/ajan-ns#> .
@prefix bt-mosim: <http://www.ajan.de/behavior/mosim-ns#> .

:RegisterListenerX # Instance URI
	a bt-mosim:RegisterListener;
	rdfs:label "RegisterListenerX"^^xsd:string ;
	bt-mosim:eventType "end" ;
	bt-mosim:host [
		a bt:SelectQuery ;
		bt:originBase ajan:AgentKnowledge ;
		bt:sparql """
			SELECT ?host ?port
			WHERE {
				VALUES (?host ?port) { ("http://localhost", 9090) }
		}"""^^xsd:string ;
	] ;
	bt-mosim:callback [
		a bt:SelectQuery ;
		bt:originBase ajan:AgentKnowledge ;
		bt:sparql """
			SELECT ?port
			WHERE {
				VALUES ?port {8093}
		}"""^^xsd:string ;
	] ;
	bt:targetBase ajan:AgentKnowledge .
```

### SBT Node output in [Turtle/RDF] (comments strat with: #)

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

```

<hr>

## SPARQL-BT MOSIM Unregister Listener (opposite of: SPARQL-BT MOSIM Register Listener)

**Implementation:** https://github.com/aantakli/AJAN-service/blob/master/pluginsystem/plugins/MOSIMPlugin/src/main/java/de/dfki/asr/ajan/pluginsystem/mosimplugin/extensions/UnregisterListener.java

**States:** SUCCEEDED || FAILED

**Description:** *A SBT MOSIM Unregister Listener node unregisters an AJAN Thrift endpoint registered with an SBT Register Listener node at a specified MOSIM **CoSimulator**. For this several parameters of the node have to be set: (1) the MOSIM previously restistered event type `bt-mosim:eventType` as <string>; (2) the previously restistered AJAN Thrift endpoint port `bt-mosim:callback` to unbind (via SPARQL 1.1 SELECT query with variable: **?port** <integer>); (3) the location `bt-mosim:host` of the targeted **CoSimulator** (via SPARQL 1.1 SELECT query with variables: **?host** <string>, **?port** <integer>); and a target base `bt:targetBase` of the agent must be specified. This node fails, thus it returns FAILED, if: the used SPARQL 1.1 SELECT queries do not output tables with the requested variables and data types; if no event type has been defined; or no connection to the selected **CoSimulator** can be established. Otherwise it returns SUCCEEDED. The target base is used to delete previously stored information about the event and the used **CoSimulator** in the agent knowledge.*

### Properties

| Property (RDF)          | Value (RDF) |
|-------------------------|-------------|
| Namespace (@prefix bt-mosim:) | URL (<http://www.ajan.de/behavior/mosim-ns#>) |
| Type (rdf:type)         | Register Listener Node (bt-mosim:UnregisterListener) |
| Class (rdfs:subClassOf) | Leaf Node (bt:Leaf) |
| Label (rdfs:label)      | \<string\> (\"some label\"^^xsd:string) |
| Event Type (bt-mosim:eventType) | \<string\> (\"some label\"^^xsd:string |
| Host (bt-mosim:host) | SELECT Query (bt:SelectQuery); Variables: ?host ?port |
| Callback (bt-mosim:callback) | SELECT Query (bt:SelectQuery); Variables: ?port |
| Target Base (bt:targetBase) | \<URI\> (\"http://...\"^^xsd:anyUri) |

### Example in [Turtle/RDF] (comments strat with: #)

```rdf
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix bt: <http://www.ajan.de/behavior/bt-ns#> .
@prefix ajan: <http://www.ajan.de/ajan-ns#> .
@prefix bt-mosim: <http://www.ajan.de/behavior/mosim-ns#> .

:UnregisterListenerX # Instance URI
	a bt-mosim:UnregisterListener;
	rdfs:label "UnregisterListenerX"^^xsd:string ;
	bt-mosim:eventType "end" ;
	bt-mosim:host [
		a bt:SelectQuery ;
		bt:originBase ajan:AgentKnowledge ;
		bt:sparql """
			SELECT ?host ?port
			WHERE {
				VALUES (?host ?port) { ("http://localhost", 9090) }
		}"""^^xsd:string ;
	] ;
	bt-mosim:callback [
		a bt:SelectQuery ;
		bt:originBase ajan:AgentKnowledge ;
		bt:sparql """
			SELECT ?port
			WHERE {
				VALUES ?port {8093}
		}"""^^xsd:string ;
	] ;
	bt:targetBase ajan:AgentKnowledge .
```

<hr>

## SPARQL-BT MOSIM Get Available MMUs

**Implementation:** https://github.com/aantakli/AJAN-service/blob/master/pluginsystem/plugins/MOSIMPlugin/src/main/java/de/dfki/asr/ajan/pluginsystem/mosimplugin/extensions/GetAvailableMMUs.java

**States:** SUCCEEDED || FAILED

**Description:** *A SBT MOSIM Get Available MMUs node This node reads available MMUs from a specified MOSIM **Register Service** (Launcher) and stores their description in the form of RDF into the agent's knowledge base (bt:targetBase). For this, the address of the MOSIM **Register Service** must be specified (via SPARQL 1.1 SELECT query with variables: **?host** <string>, **?port** <integer>), as well as the location of the read **MMU Descriptions**. If the result of said query is empty, the query itself is incorrect, or no connection can be made to the **Register Service**, this node is missing and has the status FAILED, otherwise SUCCEEDED. The structure of an **MMU Description** in AJAN is shown below using the **UnityLocomotionMMU**.*

### Properties

| Property (RDF)          | Value (RDF) |
|-------------------------|-------------|
| Namespace (@prefix bt-mosim:) | URL (<http://www.ajan.de/behavior/mosim-ns#>) |
| Type (rdf:type)         | Register Listener Node (bt-mosim:GetAvailableMMUs) |
| Class (rdfs:subClassOf) | Leaf Node (bt:Leaf) |
| Label (rdfs:label)      | \<string\> (\"some label\"^^xsd:string) |
| Host (bt-mosim:host) | SELECT Query (bt:SelectQuery); Variables: ?host ?port |
| Target Base (bt:targetBase) | \<URI\> (\"http://...\"^^xsd:anyUri) |

### Example in [Turtle/RDF] (comments strat with: #)

```rdf
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix bt: <http://www.ajan.de/behavior/bt-ns#> .
@prefix ajan: <http://www.ajan.de/ajan-ns#> .
@prefix bt-mosim: <http://www.ajan.de/behavior/mosim-ns#> .

:GetAvailableMMUsX # Instance URI
	a bt-mosim:GetAvailableMMUs;
	rdfs:label "GetAvailableMMUsX"^^xsd:string ;
	bt-mosim:host [
		a bt:SelectQuery ;
		bt:originBase ajan:AgentKnowledge ;
		bt:sparql """
			SELECT ?host ?port
			WHERE {
				VALUES (?host ?port) { ("http://localhost", 9090) }
		}"""^^xsd:string ;
	] ;
	bt:targetBase ajan:AgentKnowledge .
```

### SBT Node output in [Turtle/RDF] (comments strat with: #)

Basically, an **MMU Description** resource from RDF type `mosim:MMUDescription` (where `mosim:` is the @prefix of http://www.dfki.de/mosim-ns#) created by this node has the following parameters: 

* `rdf:type` \<URI\> (`bt-mosim:MMUDescription`)
* `mosim:order` \<xsd:integer\> (MMUDescription.Order)
* `mosim:id` \<xsd:string\> (MMUDescription.ID)
* `mosim:name` \<xsd:string\> (MMUDescription.Name)
* `mosim:motionType` \<xsd:string\> (MMUDescription.MotionType)
* `mosim:parameter` \<xsd:string\> (MParameter.Name --> MParameter.Required true)
* `mosim:optionalParameter` \<xsd:string\> (MParameter.Name --> MParameter.Required false)

#### MMU Description of the UnityLocomotionMMU MMU visualized in the MOSIM Launcher

![](https://github.com/aantakli/AJAN-service/blob/master/images/WalkMMU.png)

#### MMU Description of the UnityLocomotionMMU MMU stored in the Target Base

```rdf

_:abce # MMU Description Instance URI
	a mosim:MMUDescription ;
	mosim:order 1 ;
	mosim:id "4b8e33c0-2db1-424a-96a8-ca9fdcbcb56a" ;
	mosim:name "UnityLocomotionMMU" ;
	mosim:motionType "Locomotion/Walk" ;
	mosim:parameter "TargetID", "TargetName" ;
	mosim:optionalParameter "ReplanningTime", "Velocity", "TransitionModeling", "Trajectory" .

```

<hr>

## SPARQL-BT MOSIM Get Scene

**Implementation:** https://github.com/aantakli/AJAN-service/blob/master/pluginsystem/plugins/MOSIMPlugin/src/main/java/de/dfki/asr/ajan/pluginsystem/mosimplugin/extensions/GetScene.java

**States:** SUCCEEDED || FAILED

**Description:** *A SBT MOSIM Get Available MMUs node This node reads available MMUs from a specified MOSIM **Register Service** (Launcher) and stores their description in the form of RDF into the agent's knowledge base (bt:targetBase). For this, the address of the MOSIM **Register Service** must be specified (via SPARQL 1.1 SELECT query with variables: **?host** <string>, **?port** <integer>), as well as the location of the read **MMU Descriptions**. If the result of said query is empty, the query itself is incorrect, or no connection can be made to the **Register Service**, this node is missing and has the status FAILED, otherwise SUCCEEDED. The structure of an **MMU Description** in AJAN is shown below using the **UnityLocomotionMMU**.*

### Properties

| Property (RDF)          | Value (RDF) |
|-------------------------|-------------|
| Namespace (@prefix bt-mosim:) | URL (<http://www.ajan.de/behavior/mosim-ns#>) |
| Type (rdf:type)         | Register Listener Node (bt-mosim:GetScene) |
| Class (rdfs:subClassOf) | Leaf Node (bt:Leaf) |
| Label (rdfs:label)      | \<string\> (\"some label\"^^xsd:string) |
| Host (bt-mosim:host) | SELECT Query (bt:SelectQuery); Variables: ?host ?port |
| Target Base (bt:targetBase) | \<URI\> (\"http://...\"^^xsd:anyUri) |

### Example in [Turtle/RDF] (comments strat with: #)

```rdf
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix bt: <http://www.ajan.de/behavior/bt-ns#> .
@prefix ajan: <http://www.ajan.de/ajan-ns#> .
@prefix bt-mosim: <http://www.ajan.de/behavior/mosim-ns#> .

:GetSceneX # Instance URI
	a bt-mosim:GetScene;
	rdfs:label "GetSceneX"^^xsd:string ;
	bt-mosim:host [
		a bt:SelectQuery ;
		bt:originBase ajan:AgentKnowledge ;
		bt:sparql """
			SELECT ?host ?port
			WHERE {
				VALUES (?host ?port) { ("http://localhost", 9090) }
		}"""^^xsd:string ;
	] ;
	bt:targetBase ajan:AgentKnowledge .
```

### SBT Node output in [Turtle/RDF] (comments strat with: #)

Basically, an **MSceneObject Description** resource from RDF type `mosim:MSceneObject` (where `mosim:` is the @prefix of http://www.ajan.de/mosim-ns#) created by this node has the following parameters: 

* `rdf:type` \<URI\> (`mosim:MSceneObject`)
* `mosim:id` \<xsd:string\> (MSceneObject.ID)
* `rdfs:label` \<xsd:string\> (MSceneObject.Name)
* `mosim:object` \<xsd:string\> (Base64 encoded MSceneObject Representation)

Optional **MSceneObject.Properties**:
* `rdf:type` \<URI\> (Properties["type"]: http://www.dfki.de/mosim-ns + "type"-value)
* `mosim:contains` \<xsd:string\> (Properties["contains"]: "tcp://" + host + ":" + port + "/" + MSceneObject.ID)
* `mosim:initialLocation` \<URI\> (Properties["initialLocation"]: "tcp://" + host + ":" + port + "/" + MSceneObject.ID)
* `mosim:isLocatedAt` \<URI\> (Properties["isLocatedAt"]: "tcp://" + host + ":" + port + "/" + MSceneObject.ID)
* `mosim:finalLocation` \<URI\> (Properties["finalLocation"]: "tcp://" + host + ":" + port + "/" + MSceneObject.ID)
* `mosim:hasChild` \<URI\> (Properties["hasChildren"]: "tcp://" + host + ":" + port + "/" + MSceneObject.ID)
* \<URI\> \<Literal\> (Properties["RDF"]: additional RDF statements about this `http://www.dfki.de/mosim-ns#This` MSceneObject)

Optional **MSceneObject.Transfrom**:
* `mosim:transfrom` \<BLANK\> (RDF Blank Node)
* \<BLANK\> `rdf:type` \<URI\> (`mosim:MTransform`)
* \<BLANK\> `mosim:id` \<xsd:string\> (MTransform.ID)
* \<BLANK\> `mosim:object` \<xsd:string\> (Base64 encoded MTransform Representation)

Optional **MSceneObject.Collider**:
* `mosim:collider` \<BLANK\> (RDF Blank Node)
* \<BLANK\> `rdf:type` \<URI\> (`bt-mosim:MCollider`)
* \<BLANK\> `mosim:id` \<xsd:string\> (MCollider.ID)
* \<BLANK\> `mosim:object` \<xsd:string\> (Base64 encoded MCollider Representation)

Optional **MSceneObject.Constraints**:
* `mosim:constraint` \<BLANK\> (RDF Blank Node)
* \<BLANK\> `rdf:type` \<URI\> (`bt-mosim:MConstraint`)
* \<BLANK\> `mosim:id` \<xsd:string\> (MConstraint.ID)
* \<BLANK\> `mosim:object` \<xsd:string\> (Base64 encoded MConstraint Representation)

#### MSceneObject resource example stored in the Target Base

```rdf
@prefix mosim: <http://www.ajan.de/mosim-ns#> .

_:abce # MSceneObject Instance URI
	rdf:type mosim:MSceneObject ;
	mosim:id "12" ;
	rdfs:label "Wrench" ;
	mosim:object "asfninlnbafubbu324lbljnfoipn8824eo1oiri801..." ;
	rdf:type <http://www.dfki.de/mosim-ns#Tool> ;
	mosim:initialLocation <tcp://localhost:9009/14> ;
	mosim:finalLocation <tcp://localhost:9009/15> ;
	mosim:hasChild <tcp://localhost:9009/13> ;
	test:angle 60 ; # Additional RDF based on RDF MSceneObject.Property["RDF"]
	mosim:transfrom [
		rdf:type mosim:MTransform ;
		mosim:id "1" ;
		mosim:object "asfafasffe4bl33333jnfoipn8824eo1oiri8035351..." ] ;
	mosim:constraint [
		rdf:type mosim:MConstraint ;
		mosim:id "1" ;
		mosim:object "lllll2342e4bl33333jnfoip556454577jfgh446hj4..." ] .

```

<hr>