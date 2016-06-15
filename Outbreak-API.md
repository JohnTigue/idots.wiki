The Outbreak API is simply a RESTful API expression of the same information that the [[Outbreak Time Series Specification]] defines, with the addition of a naming convention for files and directories (or formally, HTTP Resources and Collections) such that a collection of Outbreak Time Series can be packaged into, say, a ZIP file.

The Outbreak API is defined by a [Swagger](http://swagger.io/) definition file. (Swagger is now more formally known as [The OpenAPI Specification](https://github.com/OAI/OpenAPI-Specification).)

The Outbreak API Swagger file describes the structure of an URL tree. All endpoints are read-only HTTP GET. The URL tree is a library of Outbreak Time Series. The API simply defines, in Swagger, the same logical structure of interlinked files as found in the core Outbreak Time Series Specification, with the constraint that all linked data files are physically within the same URL tree. In this way it defines a directory structure whereby a library of Outbreak Time Series documents can be packaged as, say, a ZIP file.

The structure of the Outbreak API's URL tree mirrors the [Disease Ontology](http://disease-ontology.org/) tree. Some examples:
- Zika (aka DOID:0060478)
  - `disease/disease_by_infectious_agent/viral_infectious_disease/Zika_fever` 
  - `disease/disease_by_DOID/0060478`
- Ebola (aka DOID:4325)
  - `disease/disease_by_infectious_agent/viral_infectious_disease/Ebola_hemorrhagic_fever` 
  - `disease/disease_by_DOID/4325`
- Cholera (aka DOID:1498)
  - `disease/disease_by_infectious_agent/bacterial_infectious_disease/primary bacterial infectious disease/cholera`
  - `disease/disease_by_DOID/1498`

Note that the DIODs (as defined by the Disease Ontology) are also used as short codes within the Outbreak Time Series Specification.

For an example of such a library, see the [outbreak_time_series_data](https://github.com/JohnTigue/outbreak_time_series_data) repository.