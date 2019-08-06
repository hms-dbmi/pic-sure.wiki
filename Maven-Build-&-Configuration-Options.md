# Directory Structure

> The following description is simply an overview and may drift to be outdated.  The definitive standard is located in [PIC-SURE Standard Directory Structure](http://todo.this) 

The following modules are part of the larger PIC-SURE API Maven build:

1. **`/pic-sure-api-data`**

   This module contains everything related to database configuration and setup

2. **`/pic-sure-api-war`**

   This module contains the code that implements the actual PIC-SURE framework

3. **`/pic-sure-api-wildfly`**

   This module is used to stand up a preconfigured wildfly instance. It is used for integration testing.

4. **`/pic-sure-initializer`**

   This module does... ?

5. **`/pic-sure-resources`**

   This module contains several subprojects that are resources that are exposed by the PIC-SURE framework

6. **`/pic-sure-util`**

   This module contains the utility functions that are used in various parts of the PIC-SURE framework and its associated resources.

# Maven Options

### Debugging Commands

### Modular Build of Resources