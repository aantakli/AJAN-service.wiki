Basically, an **MWalkPoint Description** resource from RDF type `mosim:MWalkPoint` (where `mosim:` is the @prefix of http://www.ajan.de/mosim-ns#) has the following parameters: 

* `rdf:type` \<URI\> (`mosim:MWalkPoint`)
* `mosim:transfrom` \<BLANK_Tr\> (RDF Blank Node)
* \<BLANK_Tr\> `rdf:type` \<URI\> (`mosim:MTransform`)
* \<BLANK_Tr\> `mosim:id` \<xsd:string\> (MTransform.ID)
* \<BLANK_Tr\> `mosim:object` \<xsd:string\> (Base64 encoded MTransform Representation)

Optional **Path Length**, created by the [MOSIM Path Available Node](https://github.com/aantakli/AJAN-service/wiki/MOSIM-Nodes):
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