FIPP (Fast Image Processing Pipeline) is a framework for image processing using multithreading and gpu acceleration.


```mermaid
classDiagram
   class ImageContainer
   class ImagePool
   ImageContainer"many"  --* ImagePool 

   class GenericPipelineElement{
     +String elementName
     +int32  elementId
     -GenericPipelineElementPtr predecessor
     -GenericPipelineElementPtr successor
     +PipelineElement(String elementName, YAML::Node configuration)
     +startElement() bool
     +stopElement() bool
     +connectPredecessor(GenericPipelineElementPtr elem)
     +connectSuccessor(GenericPipelineElementPtr elem)
     +receiveImageFromPipeline(ImageContainerPtr img)
     -sendImageToSuccessors(ImageContainerPtr img)
     -doCalculation()
   }

  class GenericPipelineElementWithPool{
     -ImagePool imgPool
     - createImagePool(int size, ImageFormat format)
  }
  GenericPipelineElement <|-- GenericPipelineElementWithPool
  ImagePool   --* GenericPipelineElementWithPool

   class GenericPipelineTeeElement{
     -vector<GenericPipelineElementPtr> predecessors
     -vector<GenericPipelineElementPtr> successors
     -sendImageToSuccessors(GenericImageContainerPtr img)
     +connectPredecessor(GenericPipelineElementPtr elem)
     +connectSuccessor(GenericPipelineElementPtr elem)
}

   GenericPipelineElement <|-- GenericPipelineTeeElement

```