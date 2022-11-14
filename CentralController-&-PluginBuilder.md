The central controller creates a pipeline by using the pluginBuilder class. The configuration of this pipeline is given by a yaml configuration file. In this file every plugin and its predecessor/successor is described with all its features. 

The process of creating a pipeline is defined as:
```mermaid
graph LR;
a[parsing yaml file] --> b[creating plugins]
b --> c[conneting plugins]
c --> d[interrogate]
d --> | if success | e[start pipeline]
e --> g[send images until stop]
d --> | if failed | j[stop]
```

## phases of creation

### connecting

### interrogate

The interrogation process is inspired by gstreamer. After connecting the plugins (src to sink) we need to check if these plugins are compatible. Therefor each plugin can have input filters to check if the incomming imageContainerConfig is compatible to the plugins capabilities.

The interrogation process is described in the following flowchart.
```mermaid
graph TD
a{filter input?}
a --> |yes| b{is input compatible?}
b --> |yes| c
b --> |no| b1[stop interrogation]
a --> |no| c{is output different from input?}
c --> |yes| d[configure imagePool]
c --> |no| e[interrogate successors]
d --> f[interrogate sucessors with output config]
```

It is possible to filter imageContainerConfigs on fixed values (e.g. except only images with a resolution of 1080p) or on value ranges (except every image size as input). For a color conversion the output resolution will be derived from the incomming resolution during the interrogation. During the start phase of every plugin the corresponding imagePools get filled with imageContainers.