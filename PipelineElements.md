## Introduction
Pipeline Elements are the basis for every image processing pipeline. Each element does one specific task which can be executed in a timeslot $\Delta T$. This timeslot depends on your own needs. If you have a camera system with 20fps your timeslot is $\Delta T = 50ms$. As mentioned in [Home] it is necessary that a PipelineElements needs to be faster than a given timeslot also other pipeline elements are running in parallel. If some restricted ressources are used inside several pipeline elements (e.g. hardware accelerators like gpus or Nvidias DLA/VIC) some testing is needed to check this timing. Profiling tools are planed but not implemented yet.

FIPP provides four different kinds of pipeline elements. Each pipeline element is available with or without an own image pool. An image pool is needed if an element creates new image buffers. This could be for example an image format converter (rgb to grayscale, resize). The functionality of an image pool and why it is necessary is explained in [Image Pool]. 

### Single input single output (SISO)
The common used pipeline element implemented in *GenericPipelineElement* and *GenericPipelineElementWp*. An image comes into the element, some processing is done and the image is send to the next pipeline element.

![pe_siso](https://user-images.githubusercontent.com/32105920/189521448-72a1b708-6c60-4fc7-8d0a-783be63bb883.png)


### Mulitple input single output (MISO)
This element is used for applications like image composition (e.g. picture in picture view, image mixing). The results can be stored in a new image provided by image pool or in a keyframe provided by one of the inputs.

![pe_miso](https://user-images.githubusercontent.com/32105920/189521529-6602fcfc-f17e-465c-a290-d227a4ad77a6.png)

### Single input multiple output (SIMO)

Used by applications like T-elements to provide multiple pipeline elements with the output of a single source. The pipeline will be splitted into two ore more sub-pipelines. MISO-Plugins could combine these subpipelines into one pipeline based on image container meta data.


![pe_simo](https://user-images.githubusercontent.com/32105920/189521804-168efa6c-e9ae-4b7f-a986-a503ec910ebe.png)






