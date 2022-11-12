ImageContainers are the basic elements used by the pipeline elements to exchange image data. ImageContainers are platform independent. Contemporary implementations for standard (cpu accessible memory), CUDA (GPU, Zero Copy and Unified Memory) and OpenCL are planed.
An image container consists of an image memory (uchar array to store raw data), some standard information (memory alignment, image resolution, bit depth etc.) and a MetaDataSection.

ImageContainers are created by their corresponding ImagePools. 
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
   ImagePool "many"  --* ImageContainer 

```

### Lifecycle
ImageContainers are always created by an ImagePool. ImagePools are handling the recycling process. PipelineElements with an integrated ImagePool will receive an unbound ImageContainer from their pool. In this container all image informations and the image memory (as an raw array) are stored. After some plugins the ImageContainer get unbound. That means all data inside the container isn't needed any more. MetaData will be destroyed but the image memory will not be deleted. Allocating memory is very time consuming. So an unbound image will be reused by the PipelineElement with pool. The image memory will be overwritten with a new image and the container will run another loop through the pipeline until it gets unbound by another PipelineElement.
```mermaid
sequenceDiagram
    participant ImageContainer
    Note over ImageContainer: one of many ImageContainers created by imagePool
    participant ImagePool
    participant PipelineElementSrc
    participant PipelineElementSink
    activate ImagePool
    activate PipelineElementSrc
    PipelineElementSrc ->>+ ImagePool: Please provide free ImageContainer
    activate ImageContainer
    ImagePool ->>+ ImageContainer: Are you unbound?
    alt is currently unbound
    ImageContainer ->>+ ImagePool: available
    ImagePool ->>+ ImageContainer: Set as bound.
    ImagePool ->>+ PipelineElementSrc: You'll get ImageContainer
    deactivate ImagePool
    PipelineElementSrc --> ImageContainer: Update Image Memory
    activate PipelineElementSink
    PipelineElementSrc --> PipelineElementSink: Next ImageContainer
    deactivate PipelineElementSrc
    PipelineElementSink ->>+ ImageContainer: Provide Image Memory
    ImageContainer ->>- PipelineElementSink: Provides Image Memory
    PipelineElementSink ->>+ ImageContainer: Set unbound
    deactivate PipelineElementSink
    deactivate ImageContainer
    else is currently bound
    ImageContainer ->>+ ImagePool: not available
    end
```

## MetaDataSystem
Next to storing image data MetaDataSystem is one of the biggest benefits of ImageContainers. Several Plugins/PipelineELements are doing processing on the image data and needs to provide their results to another Plugin in the pipeline. For example a object detection plugin needs to provide its detections to a plugin which will draw the results into the image. For this usecase the MetaDataSystem has been integrated. 