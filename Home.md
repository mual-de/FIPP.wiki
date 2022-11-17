FIPP (Fast Image Processing Pipeline) is a framework for image processing using multithreading and gpu acceleration.


```mermaid
classDiagram
   class IGenericPipelineElement{
     <<abstract>>
     +startElement() bool
     +stopElement() bool
     +getState() ElemenState
     +getName() string
     +getId() int
     +getElementType() ElementTypes
   }

   class IGenericSink{
    <<abstract>>
     +connectPredecessor(int elemId) void
     +addImageToInputPipeline(img::ImageContainer img) void
     +interogateConnection(img::ImageContainerConfig imgConfig, int predecessor id) bool
   }

   IGenericPipelineElement <|-- IGenericSink

   class IGenericSource{
    <<abstract>>
     +connectSuccesor(IGenericSink successor) void
     +interogateConnection() bool
   }
   IGenericPipelineElement <| -- IGenericSource

   class IGenericPlugin{
    <<abstract>>
     +connectSuccesor(IGenericSink successor) void
     +testInternalFunction(ImageContainerPtr img) ImageContainerPtr
   }
   IGenericSink <|-- IGenericPlugin

   IGenericSink <|-- GenericSink
   IGenericPlugin <|-- GenericPlugin
   IGenericSource <|-- GenericSource
   GenericPlugin <|-- GenericPluginSiSo
   GenericPlugin <|-- GenericPluginSiSoWP



```