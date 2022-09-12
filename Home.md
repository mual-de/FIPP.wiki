FIPP (Fast Image Processing Pipeline) is a framework for image processing using multithreading and gpu acceleration.


```mermaid
classDiagram

   class Backend{
    <<enumeration>>
     CPU
     CUDA
     OPENCL
   }

   class ImageType{
    <<enumeration>>
    RGB
    RGBA
    GRAY
    }
   class ImageFormat{
   + ImageType type
   + uint8 bitDepthPerPixel
   + uint8 bytesPerPixel
   }
   
   ImageFormat --* ImageType
   

   class ImageContainer{
    - Point dimension
    - long long int frameNumber
    - Backend backend
    - uint32 flags
    - bool active_bound
    - ImageFormat img_format
    - int32 memory_pitch
    - mutex mutex
    + getDims() Point
    + getFrameNumber() long long int
    + updateMemory(uchar* dataPtr, Backend backend, ImageFormat imgFmt, int32 memoryPitch)
    + getConstPtr() uchar*
    + getPtr() uchar*
    + lock() bool
    + unlock() bool
    + boundImg() bool
    + unboundImg() bool
    + isBound() bool
   }
   ImageContainer --* ImageFormat
   ImageContainer --* Backend
   class ImageContainerCuda{
     - uchar* hstPtr
     + getHostPtr() uchar*
     + getConstHostPtr() const uchar*
   }
   ImageContainer <|-- ImageContainerCuda
   class ImagePool
   ImageContainer"many"  --* ImagePool 

   class GenericPipelineElement{
     <<abstract>>
     +String elementName
     +int32  elementId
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

  class GenericPipelineElementSiSo{
     -GenericPipelineElementPtr predecessor
     -GenericPipelineElementPtr successor
     -sendImageToSuccessors(GenericImageContainerPtr img)
     +connectPredecessor(GenericPipelineElementPtr elem)
     +connectSuccessor(GenericPipelineElementPtr elem)
     -doCalculation()
    }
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


   GenericPipelineElement <|-- GenericPipelineElementSiSo
   GenericPipelineElement <|-- GenericPipelineElementMiMo
   GenericPipelineElement <|-- GenericPipelineElementSiMo
   GenericPipelineElement <|-- GenericPipelineElementMiSo
   GenericPipelineElementWithPool <| -- GenericPipelineElementMiMoWp
   GenericPipelineElementWithPool <| -- GenericPipelineElementSiMoWp
   GenericPipelineElementWithPool <| -- GenericPipelineElementMiSoWp

```