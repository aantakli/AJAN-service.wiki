Basically, an **HLTE Task** resource (the RDF representation of a High Level Task Editor (HLTE) Task) from RDF type `mosim:Task` (where `mosim:` is the @prefix of http://www.ajan.de/mosim-ns#) has the following parameters, by using the resource URI <http://www.ajan.de/ajan-mapping-ns#Task/{$.workers.[*].tasks.[*].taskid}>: 

The reference to the selected task instance in the HLTLE JSON file is: `$.workers.[\*].tasks.[\*]` and represented below as **task**.

* `rdf:type` \<URI\> (`mosim:Task`)
* `mosim:taskId` \<xsd:int\> (JSON: {task.taskid})
* `mosim:step` \<xsd:int\> (JSON: {task.step})
* `mosim:operation` \<xsd:string\> (task.operation})
* `mosim:part` \<URI\> (URI: `http://www.ajan.de/ajan-mapping-ns#Part/{task.part.type}/{task.part.id}`)
* `mosim:tool` \<URI\> (URI: `http://www.ajan.de/ajan-mapping-ns#Tool/{task.tool.type}/{task.tool.id}`)

**Part** description with URI `http://www.ajan.de/ajan-mapping-ns#Part/{task.part.type}/{task.part.id}` of Task:

* `rdf:type` \<URI\> (`mosim:Part`)
* `mosim:type` \<xsd:int\> (JSON: {task.part.type})
* `mosim:id` \<xsd:int\> (JSON: {task.part.id})

**Tool** description with URI `http://www.ajan.de/ajan-mapping-ns#Tool/{task.tool.type}/{task.tool.id}` of Task:

* `rdf:type` \<URI\> (`mosim:Tool`)
* `mosim:type` \<xsd:int\> (JSON: {task.tool.type})
* `mosim:id` \<xsd:int\> (JSON: {task.tool.id})

#### Task 2 (Tighten Loose) representation in the HLTE

![](https://github.com/aantakli/AJAN-service/blob/master/images/HLTETask.png)

#### Task 2 (Tighten Loose) representation as JSON

```json
{
  "taskid": 1,
  "step": 2,
  "operation": "Tighten Lose",
  "part": {
    "type": "DrillPoint",
    "id": "11"
  },
  "tool": {
    "type": "Wrench",
    "id": "12"
  }
}
```

#### #### Task 2 (Tighten Loose) stored in the Agent Knowledge

```rdf
@prefix mosim: <http://www.ajan.de/mosim-ns#> .

<http://www.ajan.de/ajan-mapping-ns#Task/1> # Instance URI
	a mosim:Task ;
	mosim:taskId 1 ;
	mosim:step 2 ;
	mosim:operation "Tighten Lose" ;
	mosim:part [
		a mosim:Part ;
		mosim:type "DrillPoint" ;
		mosim:id "11"
	] ;
	mosim:tool [
		a mosim:Tool ;
		mosim:type "Wrench" ;
		mosim:id "12"
	] .
```