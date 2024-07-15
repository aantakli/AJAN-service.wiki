Vision Language Plugin
======================

This plugin reads an image and converts it to RDF triples using the help of Image-to-Text models and LLMs.
The plugin uses [Ollama](https://ollama.com/) framework to run the models and convert the image to RDF triples.
The plugin uses a local version of the Ollama framework, so ensure the Ollama framework is installed on your system.
Also, enough space should be ensured inorder to download the models and run the plugin.
There is two ways to run Ollama, using docker file provided and downloading the platform specific version of the tool.
The docker file is identified with issues such as slow start, inefficient GPU usage etc.
So, it is recommended to download the platform specific version of the tool.

# Prerequisites
## Installation
### Platform Specific Version
1. Navigate to the [Ollama Downloads page](https://ollama.com/download) and download the platform specific version of the tool.
2. Depending on your platform, download the tool and install it.
3. Ensure the 'OLLAMA_MODELS' environment variable is set if you would like to change the default path.
    - We recommend to set the path to the models folder (<AJAN-Service Path>/pluginsystem/plugins/VisionNLPPlugin/ollama/models).
### Docker Version
1. Ensure that the Docker Engine is installed on your system and running.
2. Ensure that the port number `11434` is free to use.
2. Run the provided docker compose file (docker_compose.yml) to run the Ollama tool.
    - `docker-compose -f docker_compose.yml up`

## Download Models
1. Download the models according to the [Ollama Library page](https://ollama.com/library).
    - We recommend downloading the [Llama3](https://ollama.com/library/llama3) and [Llava](https://ollama.com/library/llava) Models
    - For example, to run llama3 the command `ollama run llama3` can be used. This automatically downloads the model to the models directory (mentioned in OLLAMA_MODELS environment variable) and runs the model.
2. Ensure the models are downloaded and the Ollama tool is installed properly before using the plugin.

# Leaf Nodes
## SPARQL-BT Vision-NLP InitializeVisionLanguageModels
**Implementation:** https://github.com/aantakli/AJAN-service/blob/feature/Vision-NLP-Plugin/pluginsystem/plugins/VisionNLPPlugin/src/main/java/de/dfki/asr/ajan/pluginsystem/visionnlpplugin/extensions/InitializeVisionLanguageModels.java

**States:** SUCCEEDED || FAILED

**Description:** *The Leaf node initializes the corresponding models in Ollama framework. The plugin always needs a language and vision plugin to get insights from the image.*

### Properties

| Property (RDF)                                     | Value (RDF)                                                                        |
|----------------------------------------------------|------------------------------------------------------------------------------------|
| Namespace (@prefix vision-nlp:)                    | URL (<http://www.ajan.de/behavior/vision-nlp-ns#>)                                 |
| Type (rdf:type)                                    | Initialize Vision Language Models Node (vision-nlp:InitializeVisionLanguageModels) |
| Class (rdfs:subClassOf)                            | Leaf Node (bt:Leaf)                                                                |
| Label (rdfs:label)                                 | \<string\> (\"some label\"^^xsd:string)                                            |
| Language Model Name (vision-nlp:languageModelName) | \<string\> (\"some model name\"^^xsd:string)                                       |
| Vision Model Name (vision-nlp:visionModelName)     | \<string\> (\"some model name\"^^xsd:string)                                       |
| Model Base URL (vision-nlp:modelBaseUrl)           | \<URI\> (\"Ollama model URI\"^^xsd:anyUri)                                         |


## SPARQL-BT Vision-NLP PerceiveImage
**Implementation:** https://github.com/aantakli/AJAN-service/blob/feature/Vision-NLP-Plugin/pluginsystem/plugins/VisionNLPPlugin/src/main/java/de/dfki/asr/ajan/pluginsystem/visionnlpplugin/extensions/PerceiveImage.java

**States:** SUCCEEDED || FAILED

**Description:** *The PerceiveImage Leaf node receives the image as a base64 string which is then used by the Ollama based models to answer questions of the user about the image.*

### Properties

| Property (RDF)                          | Value (RDF)                                                                        |
|-----------------------------------------|------------------------------------------------------------------------------------|
| Namespace (@prefix vision-nlp:)         | URL (<http://www.ajan.de/behavior/vision-nlp-ns#>)                                 |
| Type (rdf:type)                         | Initialize Vision Language Models Node (vision-nlp:InitializeVisionLanguageModels) |
| Class (rdfs:subClassOf)                 | Leaf Node (bt:Leaf)                                                                |
| Label (rdfs:label)                      | \<string\> (\"some label\"^^xsd:string)                                            |
| Image Data (vision-nlp:imageData)       | SELECT Query (bt:SelectQuery); Variables: ?imageData                               |
| User Question (vision-nlp:userQuestion) | \<string\> (\"some image question\"^^xsd:string)                                   |
| Mapping (bt:mapping)                    | \<URI\> (\"domain mapping URI\"^^xsd:anyUri)                                       |

# Usage
## Behavior Tree Creation
1. Initialize the required models using the InitializeVisionLanguageModels Node
   - We recommend using Llava for the vision model (understanding the image and answering questions) and Llama3 for tha language model (converting to RDF).
2. Receive the image as Base64 String from the Knowledge Base and answer the questions about it using the previously initialized models.
   - Use the Image Data field to SELECT the image in the base64String
   - The user question can be filled with any question the user asks about the image
   - The Mapping URI field specifies domain specific mappings that can be used for mapping the response of the model to an RDF Graph

## Agent Creation
1. Create an agent template from the behavior tree that is just created (For ease of access, use Create -> Generate Agent)
2. Create an agent instance from the created template (Navigate to the Agents Tab -> Instances -> +)
3. Once the agent is created, send the Base64 image string (as an RDF Triple in trig format) as message to the agent. 
   - Use the [AJAN-Perception Service](https://github.com/buvnswrn/AJAN-Perception-Service) to convert any image to base64 string
     - Follow the instructions mentioned in the tool repository to launch it and select an image to convert which is automatically copied to the clipboard as an RDF Triple
4. Click Execute button to execute the agent.
5. Now the image is perceived and the corresponding response will be stored as an RDF Triple according to the domain mapping.