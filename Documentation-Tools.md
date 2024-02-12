we decided to use Javadoc
# JavaDoc

### Description

Javadoc is the official documentation tool for Java. It comes bundled with the Java Development Kit (JDK) and is widely used for generating API documentation in HTML format.Before using JavaDoc tool, you must include JavaDoc comments 
`/** 
 JavaDoc comment
*/`

### JavaDoc Format
Some Integrated Development Environments (IDE) automatically generate the JavaDoc file like NetBeans, IntelliJ IDEA, Eclipse, etc.

### Generation of JavaDoc
To create a JavaDoc you do not need to compile the java file. To create the Java documentation API, you need to write Javadoc followed by file name. `javadoc file_name or javadoc package_name.`

### Usage
Developers can add special comments to their Java code using the Javadoc syntax, and then Javadoc can process these comments to generate comprehensive documentation.

### Advantages
* The process of creating documentation from code comments is automated by Javadoc.
* Promotes a uniform and consistent style for documentation.
* Well-liked integrated development environments provide support (IDEs).
* Produces documentation in HTML for simple navigation and accessibility.

### Disadvantages 
* Only useful for describing Java code; not appropriate for multi-language applications.
* Produces documentation primarily in HTML, offering minimal adaptability for alternative output formats.
* Mainly geared for documenting APIs and classes, may not cover broader elements of the codebase.
* If documentation is not regularly updated in response to changes in the code, it may become out of date.

# Doxygen

### Description
The executable doxygen is the main program that parses the sources and generates the documentation.while Doxygen is not specific to Java, it supports multiple programming languages, including Java. It can generate documentation in various formats, such as HTML, LaTeX, and XML.

### Usage 
Developers need to add special comments to their code in a format recognized by Doxygen. It can then parse the code and generate documentation with various features, including class hierarchies and collaboration diagrams.
To generate a manual for our project, we typically need to follow these steps:
1. We document our source code with special documentation blocks
2. We generate a configuration file by calling doxygen with the -g option `doxygen -g <config_file>`
3. We edit the configuration file so it matches our project. In the configuration file we can specify the input files and a lot of optional information.
4. We let doxygen generate the documentation, based on the settings in the configuration file `doxygen <config_file>`
If we have a configuration file generated with an older version of doxygen, we can upgrade it to the current version by running doxygen with the -u option. `doxygen -u <config_file>`

### Advantages 
* Supports multiple programming languages, making it versatile for projects with diverse codebases.
* Can generate documentation in formats such as HTML, LaTeX, and XML, offering flexibility in documentation presentation.
* Has an active community and is well-maintained, ensuring ongoing support and updates.

### Disadvantages 
* Configuring and understanding Doxygen may have a steeper learning curve compared to simpler documentation tools.
*  Like other documentation tools, it requires developers to add specific comments (Doxygen-style) to the code.

# Swagger/OpenAPI

### Description 
OpenAPI and OpenAPI are specifications and tools that enable the generation of documentation for RESTful APIs. While Swagger is the original project name, it has been donated to the OpenAPI Initiative.

### Usage 
Developers can annotate their Java code with Swagger/OpenAPI annotations to describe the API endpoints, request/response models, and other details. Tools like Swagger UI can then generate interactive documentation.
OpenAPI Specification is an API description format for REST APIs. An OpenAPI file allows you to describe your entire API, including:

* Available endpoints (/users) and operations on each endpoint (GET /users, POST /users)
* Operation parameters Input and output for each operation
* Authentication methods
* Contact information, license, terms of use and other information.

API specifications can be written in YAML or JSON. The format is easy to learn and readable to both humans and machines.

### Advantages 
* Swagger/OpenAPI provides a standardized way to document RESTful APIs.
* Generates interactive API documentation, making it easy for developers to explore and test APIs.
* Can be used to document APIs across various programming languages, promoting interoperability.
### Disadvantages 
* There can be a learning curve associated with understanding and writing Swagger/OpenAPI specifications.
* Primarily designed for API documentation, and may not cover broader aspects of software documentation.
