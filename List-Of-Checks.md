Notation:

IDF = Investigation Design Format

SDRF = Sample and Data Relationship Format

Type = experiment type to apply to (A - all, HTS - high throughput sequencing, MA - microarray) 

## General Checks

|Ref |Modality|Type|Title|Explanation|
|----|--------|----|-----|-----------|
|G01 | **error** |A| Title (of an experiment) must be specified |`Investigation Title` field in IDF must be non empty |
|G02 | **error** |A| Description (of an experiment) must be specified | `Experiment Description` field in IDF must non empty |
|G03 | warning | A| Date (of an experiment) should be specified |`Date of Experiment` field in IDF should be non empty | 
|G04 | **error** |A| Date (of an experiment) must be properly formatted | If `Date of Experiment` field in IDF is not empty then its value must be in 'YYYY-MM-DD' format|
|G05 | **error** |A|Public release date (of an experiment) must be specified | `Public Release Date` field in IDF must be non empty|
|G06 | **error** |A| Public release date (of an experiment) must be properly formatted | If `Public Release Date` field in IDF is not empty then its value must be in 'YYYY-MM-DD' format|
|G07 | **error** |A| Reference to the data description file must be specified | `SDRF File` field in IDF must be a valid file location (relative or full path to a local file or an URL) |

## Term Source Checks 
### Known Term Sources
| Name | URL |
|------|-----|
|ArrayExpress| [http://www.ebi.ac.uk/arrayexpress](http://www.ebi.ac.uk/arrayexpress)|
|EFO|[http://www.ebi.ac.uk/efo/](http://www.ebi.ac.uk/efo/)|  
|NCBI Taxonomy| [http://www.ncbi.nlm.nih.gov/taxonomy](http://www.ncbi.nlm.nih.gov/taxonomy)|

|Ref |Modality|Type|Title|Explanation|
|----|--------|----|-----|-----------|
|TS01| **error** |A| Name of a term source must be specified | `Term Source Name` field in IDF must be non empty|
|TS02| **error** |A| Name of a term source must be unique | `Term Source Name` filed in IDF must have unique value (no duplicates are allowed in term source list)|
|TS03| warning |A| URL/File of a term source should be specified | `Term Source File` field in IDF should be non empty|
|TS04| warning |A| Version of a term source should be specified | `Term Source Version` field in IDF  should be non empty|

## Protocol Checks 
TBA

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







