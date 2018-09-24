![](https://drive.google.com/file/d/1UmM-E39HLscMHCxGixsG7DxjRKMJnzwL/view?usp=sharing)The PIC-SURE 2.0 project consists of the following modules:

* [pic-sure-api-data](https://github.com/hms-dbmi/pic-sure/wiki/pic-sure-api-data)

     This is where the models for the entities and repositories for those entities are defined.

* [pic-sure-api-war](https://github.com/hms-dbmi/pic-sure/wiki/pic-sure-api-war)
    
    The PIC-SURE service endpoints are defined here.
    
* [pic-sure-api-wildfly](https://github.com/hms-dbmi/pic-sure/wiki/pic-sure-api-wildfly)

     This is for testing and development purposes.

* [pic-sure-api-resources](https://github.com/hms-dbmi/pic-sure/wiki/pic-sure-api-resources)

     Each resource that PIC-SURE can access has a resource interface to transform the general query to the form the resource requires.

* [pic-sure-util](https://github.com/hms-dbmi/pic-sure/wiki/pic-sure-util)

     Utility classes.


A call to PICSURE goes through the following sequence:

![PICSURE-2.0 Diagram](https://github.com/hms-dbmi/pic-sure/blob/2c6baff6addcfa59b5ba757574c711a7ef70189b/picsure2.jpeg)