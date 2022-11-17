## Introduction
Pipeline Elements are the basis for every image processing pipeline. Each element does one specific task which can be executed in a timeslot $\Delta T$. This timeslot depends on your own needs. If you have a camera system with 20fps your timeslot is $\Delta T = 50ms$. It is necessary that a PipelineElements needs to be faster than a given timeslot also other pipeline elements are running in parallel. If some restricted ressources are used inside several pipeline elements (e.g. hardware accelerators like gpus or Nvidias DLA/VIC) some testing is needed to check this timing. Profiling tools are planed but not implemented yet.

All PipelineElements are derived from IGenericPipelineElement (as shown in the class diagramm below). Three subtypes of these IGenericPipelineELement exists: IGenericSource, IGenericSink and IGenericPlugin.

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

## IGenericSource and GenericSource
IGenericSource is the abstract subclass of IGenericPipelineElement for all Sources. Sources are elements which creates new images. For example an camera interface can be a source. Also the central controller can act as a source element.
Derived from IGenericSource is GenericSource as a basic implementation:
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

class IGenericSource{
    <<abstract>>
     +connectSuccesor(IGenericSink successor) void
     +interogateConnection() bool
   }
   IGenericPipelineElement <| -- IGenericSource

class GenericSource{
+GenericSource(string elemName, int elemId, ILoggerPtr log)
+startElement(int predecessorId) bool
+stopElement() bool
+getName() string
+getId() int
+getElementType() ElementType
+getState() ElementState
+connectSuccesor(IGenericSinkPtr elem) void
+interrogateConnection() bool
#m_elementName string
#m_elemId int
#m_log ILoggerPtr
#m_frameNumber unsigned long long int
#m_inputLockMutex mutex
#m_stop atomic_bool
#m_state ElementState
#m_workerThread thread
#m_successor IGenericSinkPtr
#m_sourceConfig ImageContainerConfig
#doCalculation(ImageContainerPtr img)
#startThread() void
#stopThread() bool
#initializeInterfaces() bool
#closeInterfaces() bool
-run() void
}
IGenericSource <|-- GenericSource

```
If you derive your own source element from GenericSource you need only implement your own doCalculation method. This method is called periodically by the run method of GenericSource with a given fps count. To initialize your own interface (e.g. V4L2) use the initializeInterfaces method. Shutdown of the interfaces is handled inside closeInterfaces


