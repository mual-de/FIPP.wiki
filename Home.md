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
      -doCalculation()
  }
  GenericPipelineElement <|-- GenericPipelineElementWithPool
  ImagePool   --* GenericPipelineElementWithPool

   class GenericPipelineElementMiMo{
     -vector<GenericPipelineElementPtr> predecessors
     -vector<GenericPipelineElementPtr> successors
     -sendImageToSuccessors(GenericImageContainerPtr img)
     +connectPredecessor(GenericPipelineElementPtr elem)
     +connectSuccessor(GenericPipelineElementPtr elem)
     -doCalculation()
    }

    class GenericPipelineElementSiMo{
      -vector<GenericPipelineElementPtr> successors
      -sendImageToSuccessors(GenericImageContainerPtr img)
      +connectSuccessor(GenericPipelineElementPtr elem)
      -doCalculation()
    }

    class GenericPipelineElementMiSo{
      -vector<GenericPipelineElementPtr> predecessors
     +connectPredecessor(GenericPipelineElementPtr elem)
      -doCalculation()
    }

class GenericPipelineElementMiMoWp{
     -vector<GenericPipelineElementPtr> predecessors
     -vector<GenericPipelineElementPtr> successors
     -sendImageToSuccessors(GenericImageContainerPtr img)
     +connectPredecessor(GenericPipelineElementPtr elem)
     +connectSuccessor(GenericPipelineElementPtr elem)
}

class GenericPipelineElementSiMoWp{
      -vector<GenericPipelineElementPtr> successors
      -sendImageToSuccessors(GenericImageContainerPtr img)
      +connectSuccessor(GenericPipelineElementPtr elem)
      -doCalculation()
    }

    class GenericPipelineElementMiSoWp{
      -vector<GenericPipelineElementPtr> predecessors
     +connectPredecessor(GenericPipelineElementPtr elem)
      -doCalculation()
    }



   GenericPipelineElement <|-- GenericPipelineElementMiMo
   GenericPipelineElement <|-- GenericPipelineElementSiMo
   GenericPipelineElement <|-- GenericPipelineElementMiSo
   GenericPipelineElementWithPool <| -- GenericPipelineElementMiMoWp
   GenericPipelineElementWithPool <| -- GenericPipelineElementSiMoWp
   GenericPipelineElementWithPool <| -- GenericPipelineElementMiSoWp

```