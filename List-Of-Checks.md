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
|PR04| warning | All | Term/Accession of a protocol should have term source specified | A `Protocol Term Source REF` field in IDF should be non empty |
|PR05| warning | All | Description of a protocol should be specified | A `Protocol Description` value should be non empty |
|PR06| warning | All | Description of a protocol should be over 50 characters long | If a `Protocol Description` field in IDF is not empty then its value should be over 50 characters long |
|PR07| warning | All | A protocol should have parameters | A `Protocol Parameters` field in IDF should be non empty |
|PR08| **error** | HTS | 'Library construction' protocol is required | + A `Protocol Type` field in IDF must be the name of [[EFO Library Construction Protocols| http://bioportal.bioontology.org/ontologies/49470/?p=terms&conceptid=efo%3AEFO_0004184 ]] class or one of its children; <br/> + `Protocol Term Source REF` must be the name of "EFO" term source; </br> (or use a "standard" protocol [issue #1](https://github.com/arrayexpress/magetabcheck/issues/1)) |
|PR09| **error** | HTS |'Sequencing' protocol is required | + A `Protocol Type` field in IDF must be the name of [[EFO Sequencing Protocols | http://bioportal.bioontology.org/ontologies/49470/?p=terms&conceptid=efo%3AEFO_0004170]] class or one of its children;<br/> + `Protocol Term Source REF` must be the name of "EFO" term source declared in IDF;<br/> + `Protocol Hardware` field in IDF must contain comma separated list of protocol hardware (see the list of hardware below);<br/>(or use a "standard" protocol see [issue #1](https://github.com/arrayexpress/magetabcheck/issues/1)) |  

### List Of Known Protocol Hardware
* Illumina Genome Analyzer,
* Illumina Genome Analyzer II,
* Illumina Genome Analyzer IIx,
* Illumina HiSeq 2000,
* Illumina HiSeq 1000,
* Illumina MiSeq,
* 454 GS,
* 454 GS 20,
* 454 GS FLX,
* 454 GS FLX Titanium,
* 454 GS Junior,
* AB SOLiD System,
* AB SOLiD System 2.0,
* AB SOLiD System 3.0,
* AB SOLiD 4 System,
* AB SOLiD 4hq System,
* AB SOLiD PI System,
* AB SOLiD 5500,
* AB SOLiD 5500xl,
* Complete Genomics

## Publication Checks
|Ref |Modality|Type|Title|Explanation|
|----|--------|----|-----|-----------|
|PB01| warning |All| A publication should have at least one of PubMed ID or Publication DOI specified | At least one field `PubMed ID` or `Publication DOI` in IDF should be non empty |
|PB02| **error** |All| PubMed Id must be numeric | If a value of `PubMed ID` field in IDF is not empty then  it must be numeric |
|PB03| warning |All| A publication should have a list of authors | A `Publication Author List` field in IDF should be non empty |
|PB04| warning |All| A publication should have a title | A `Publication Title` field in IDF should be non empty |
|PB05| warning |All| A publication status should be specified | A `Publication Status` field in IDF should be non empty |
|PB06| warning |All| A publication status should have term source specified | A `Publication Status Term Source REF` field in IDF should be non empty |

## Contact Checks 
|Ref |Modality|Type|Title|Explanation|
|----|--------|----|-----|-----------|
|C01 |**error**|All| At least one contact must be specified | An IDF file must contain contact details for at least one person |
|C02 |**error**|All| Person's last name must be specified | A `Person Last Name` field in IDF must be non empty |
|C03 |**error**|All| At least one contact must have email specified |`Person Email` filed in IDF must be non empty for at least one contact |
|C04 |**error**|All| At least one contact must have a role specified | `Person Roles` field in IDF must be non empty for at least one contact|
|C05 |**error**|All| At least one contact must have 'submitter' role specified | `Person Roles` field in IDF must be equal to 'submitter' for at least one contact |
|С06 |**error**|HTS| A contact with 'submitter' role must have affiliation specified | `Person Affiliation` field in IDF must be non empty for a contact with 'submitter' role |
|С07 | **error**|All| At least one contact with 'submitter' role must have an email specified | `Person Email` field in IDF must be non empty for at least one contact with 'submitter' role |
|С08 | warning |All| A contact should have name specified |A `Person First Name` field in IDF should be non empty |
|С09 | warning |All| A contact should have an affiliation specified |A `Person Affiliation` field in IDF should be non empty |
|С10 | warning |All| A contact role(s) should have a term source specified | A `Person Roles Term Source REF` field in IDF should be non empty |  

## Experimental Factor Checks
|Ref |Modality|Type|Title|Explanation|
|----|--------|----|-----|-----------|
|EF01| **error** |All| An experiment must have at least one experimental factor specified | An IDF file must have description for at least one experimental factor |
|EF02|warning|All| An experimental factor should have a term specified | An `Experimental Factor Type` field in IDF should be non empty |
|EF03|warning|All| An experimental factor term should have term source specified | An `Experimental Factor Term Source REF` field in IDF should be non empty |
|EF04|warning|All| An experimental factor should have name specified (to refer it from SDRF file) |An `Experimental Factor Name` field in IDF must be non empty |

## Experimental Design Checks
|Ref |Modality|Type|Title|Explanation|
|----|--------|----|-----|-----------|
|ED01|warning|MA|Microarray experiment must have at least one experimental design specified |List of experiment designs should be non empty |
|ED02|warning|MA| An experimental design should be defined by a term | An `Experimental Design` field in IDF should be non empty |
|ED03|warning|MA| An experimental design term should have a term source |An `Experimental Design Term Source REF` field in IDF should be non empty |
|ED04|**error**|HTS|HTS experiments must not use any array designs |An IDF file must not contain any array design definitions |

## Quality Control Type Checks
|Ref |Modality|Type|Title|Explanation|
|----|--------|----|-----|-----------|
|QC01|warning|All| An experiment should have at least one quality control type specified |An IDF file should have at least one quality control type declaration |
|QC02|warning|All| A quality control type should be defined by a term |A `Quality Control Type` value should be non empty |
|QC03|warning|All| A quality control type term should have term source specified |A `Quality Control Term Source REF` field in IDF should be non empty |

## Normalization Type Checks
|Ref |Modality|Type|Title|Explanation|
|----|--------|----|-----|-----------|
|NT01|warning|All| An experiment should have at least one normalization type specified | An IDF file should have at least one normalization type declaration |
|NT02|warning|All| A normalization type should be defined by a term |A `Normalization Type` field in IDF should be non empty |
|NT03|warning|All| A normalization type term should have term source specified |A `Normalization Term Source REF` field in IDF should be non empty |







