Outbreak API is simply a RESTful API expression of the same information that the [[Outbreak Time Series Specification]] defines, with the additional constraint that the information can be accessed over HTTP and packaged as, say, a ZIP file.

The Outbreak API is defined by a [Swagger](http://swagger.io/) definition file. (Swagger is more formally known as [The OpenAPI Specification](https://github.com/OAI/OpenAPI-Specification).)

The Outbreak API Swagger file describes the structure of an URL tree. Everything thing is read-only HTTP GET. The URL tree is a library of Outbreak Time Series. The API simply defines, in Swagger, the same logical structure of interlinked files as found in the core Outbreak Time Series Specification, with the constraint that all linked data files are physically within the same URL tree. In this way it defines a directory structure whereby a library of Outbreak Time Series documents can be packaged as, say, a ZIP file.

The structure of the URL mirrors the [Disease Ontology](http://disease-ontology.org/) tree.