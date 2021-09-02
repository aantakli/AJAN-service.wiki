An **Instruction Description** resource is the result of a executed MMU as described in chapter [MOSIM Plugin Action Definitions](https://github.com/aantakli/AJAN-service/wiki/Action-Definitions).

Basically, an **Instruction Description** resource from RDF type `mosim:Instruction` (where `mosim:` is the @prefix of http://www.ajan.de/mosim-ns#) has the following parameters: 

* `rdf:type` \<URI\> (`mosim:Instruction`)
* `mosim:mmu` \<xsd:string\> (Motion Type; e.g. "Pose/Idle")
* `mosim:actionName` \<xsd:string\> (Action Name; e.g. "IdleX")
* `mosim:instructionID` \<xsd:string\> (UUID of the Instruction; e.g. "wwwfsdfsf-dfh44-adsdvy65-fe61")
* `mosim:actionURL` \<xsd:string\> (URL of the SBT Action Node; e.g. http://localhost:8090/rdf4j/repositories/behaviors#IdleTest)
* `mosim:actionID` \<xsd:string\> (UUID of the SBT Action Node; e.g. "sfsf-dfh444-adsdsvy65-66612fas")
* `mosim:timestamp` \<xsd:string\> (Timestamp in the form of "yyyy-MM-dd'T'HH:mm:ss.SSSZ")

Optional **Instruction Definition**:
* `mosim:pathLength` \<xsd:double\> (Length of the Path to that MWalkPoint)

#### MWalkPoint resource example stored in the Agent Knowledge

```rdf
@prefix mosim: <http://www.ajan.de/mosim-ns#> .

_:abce # MWalkPoint Instance URI
	rdf:type mosim:MWalkPoint ;
	mosim:transfrom [
		rdf:type mosim:MTransform ;
		mosim:id "1" ;
		mosim:object "asfafasffe4bl33333jnfoipn8824eo1oiri8035351..." ] ;
	mosim:pathLength "2.0"^^xsd:double . # Optional

```