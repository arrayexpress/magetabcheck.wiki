Notation:

IDF = Investigation Design Format

SDRF = Sample and Data Relationship Format

Type = experiment type to apply to (All - all, HTS - high throughput sequencing, MA - microarray) 

## General Checks

|Ref |Modality|Type|Title|Explanation|
|----|--------|----|-----|-----------|
|G01 | **error** |All| Title (of an experiment) must be specified |`Investigation Title` field in IDF must be non empty |
|G02 | **error** |All| Description (of an experiment) must be specified | `Experiment Description` field in IDF must non empty |
|G03 | warning | All| Date (of an experiment) should be specified |`Date of Experiment` field in IDF should be non empty | 
|G04 | **error** |All| Date (of an experiment) must be properly formatted | If `Date of Experiment` field in IDF is not empty then its value must be in 'YYYY-MM-DD' format|
|G05 | **error** |All|Public release date (of an experiment) must be specified | `Public Release Date` field in IDF must be non empty|
|G06 | **error** |All| Public release date (of an experiment) must be properly formatted | If `Public Release Date` field in IDF is not empty then its value must be in 'YYYY-MM-DD' format|
|G07 | **error** |All| Reference to the data description file must be specified | `SDRF File` field in IDF must be a valid file location (relative or full path to a local file or an URL) |

## Term Source Checks 
### Known Term Sources
| Name | URL |
|------|-----|
|ArrayExpress| [http://www.ebi.ac.uk/arrayexpress](http://www.ebi.ac.uk/arrayexpress)|
|EFO|[http://www.ebi.ac.uk/efo/](http://www.ebi.ac.uk/efo/)|  
|NCBI Taxonomy| [http://www.ncbi.nlm.nih.gov/taxonomy](http://www.ncbi.nlm.nih.gov/taxonomy)|

|Ref |Modality|Type|Title|Explanation|
|----|--------|----|-----|-----------|
|TS01| **error** |All| Name of a term source must be specified | `Term Source Name` field in IDF must be non empty|
|TS02| **error** |All| Name of a term source must be unique | `Term Source Name` filed in IDF must have unique value (no duplicates are allowed in term source list)|
|TS03| warning |All| URL/File of a term source should be specified | `Term Source File` field in IDF should be non empty|
|TS04| warning |All| Version of a term source should be specified | `Term Source Version` field in IDF  should be non empty|

## Protocol Checks 
|Ref |Modality|Type|Title|Explanation|
|----|--------|----|-----|-----------|
|PR01| **error** | All | At least one protocol must be used in an experiment | An IDF file must contain at least one protocol declaration ([issue #1](https://github.com/arrayexpress/magetabcheck/issues/1))  |
|PR02| **error** | All | Name of a protocol must be specified (to refer it from SDRF file) | A `Protocol Name` field in IDF must be non empty |
|PR03| **error** | All | Term/Accession of a protocol must be specified | A `Protocol Type` field in IDF must be non empty |
|PR04| warning | All | Description of a protocol should be specified | A `Protocol Description` value should be non empty |
|PR19| warning | All | Description of a protocol should be over 50 characters long | If a `Protocol Description` field in IDF is not empty then its value should be over 50 characters long |
|PR08| warning | All | A protocol should have parameters | A `Protocol Parameters` field in IDF should be non empty |
|PR17| warning | All | Term source of a protocol should be specified | A `Protocol Term Source REF` field in IDF should be non empty |
|PR20| **error** | HTS | 'Library construction' protocol is required | A `Protocol Type` field in IDF must be the name of [[EFO Library Construction Protocols| http://bioportal.bioontology.org/ontologies/49470/?p=terms&conceptid=efo%3AEFO_0004184 ]] class or one of its children (or see [issue #1](https://github.com/arrayexpress/magetabcheck/issues/1)) |
|PR21| **error** | HTS |'Sequencing' protocol is required | A `Protocol Type` field in IDF must be the name of [[EFO Sequencing Protocols | http://bioportal.bioontology.org/ontologies/49470/?p=terms&conceptid=efo%3AEFO_0004170]] class or one of its children (or see [issue #1](https://github.com/arrayexpress/magetabcheck/issues/1)) |  

## Publication Checks
TBA

## Contact Checks 
TBA

## Experimental Factor Checks
TBA

## Experimental Design Checks
TBA

## Quality Control Type Checks
TBA

## Normalization Type Checks
TBA







