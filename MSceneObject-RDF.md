Basically, an **MSceneObject Description** resource from RDF type `mosim:MSceneObject` (where `mosim:` is the @prefix of http://www.ajan.de/mosim-ns#) has the following parameters: 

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
* `mosim:transfrom` \<BLANK_Tr\> (RDF Blank Node)
* \<BLANK_Tr\> `rdf:type` \<URI\> (`mosim:MTransform`)
* \<BLANK_Tr\> `mosim:id` \<xsd:string\> (MTransform.ID)
* \<BLANK_Tr\> `mosim:object` \<xsd:string\> (Base64 encoded MTransform Representation)

Optional **MSceneObject.Collider**:
* `mosim:collider` \<BLANK_Cl\> (RDF Blank Node)
* \<BLANK_Cl\> `rdf:type` \<URI\> (`bt-mosim:MCollider`)
* \<BLANK_Cl\> `mosim:id` \<xsd:string\> (MCollider.ID)
* \<BLANK_Cl\> `mosim:object` \<xsd:string\> (Base64 encoded MCollider Representation)

Optional **MSceneObject.Constraints**:
* `mosim:constraint` \<BLANK_Cs\> (RDF Blank Node)
* \<BLANK_Cs\> `rdf:type` \<URI\> (`bt-mosim:MConstraint`)
* \<BLANK_Cs\> `mosim:id` \<xsd:string\> (MConstraint.ID)
* \<BLANK_Cs\> `mosim:object` \<xsd:string\> (Base64 encoded MConstraint Representation)

#### MSceneObject resource example stored in the Agent Knowledge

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