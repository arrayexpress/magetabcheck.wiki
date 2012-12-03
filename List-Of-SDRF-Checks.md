## Source Node Checks

|Ref |Modality|Type|Title|Details|
|----|--------|----|-----|-----------|
|SR01|**error**|All|A source node must have non empty name| |
|SR02|warning|All|A source node should have non empty `Material Type` attribute node | |
|SR03|warning|All|A source node should have non empty `Provider` attribute value | |
|SR04|**error**|All|A source node must have an `Organism` characteristic (i.e `'[oO]rganism'.matches(node.type) && node.termSource = <NCBI Taxonomy>`)| |
|SR05|warning|All|A source node should have more than 2 Characteristics | |
|SR06|warning|All|For a source node there is at least one sample node should exist | | 
|SR07|warning|All|A source node (if it's not a root node) should be described by a protocol | |
|SR08|warning|All|A value of `Organism` characteristic attribute should be a valid NCBI Taxonomy term | | 

+ Material Type Attribute Checks
+ Characteristic Attribute Checks

## Sample Node Checks

|Ref |Modality|Type|Title|Details|
|----|--------|----|-----|-----------|
|SM01|warning|All|Name of a sample node should not be empty | |
|SM02|warning|All|A sample node should have non empty `Material Type` attribute | |
|SM03|warning|All|A sample node (if it's not a root node) should be described by a protocol | |

+ Material Type Attribute Checks
+ Characteristic Attribute Checks

## Extract Node Checks

|Ref |Modality|Type|Title|Details|
|----|--------|----|-----|-----------|
|EX01|**error**|All|Name of an extract node must not be empty | |
|EX02|warning|All|An extract node should have non empty `Material Type` attribute | |
|EX03|warning|All|An extract node (if it's not a root node) should be described by a protocol | |
|EX04|**error**|HTS| An extract node must be described by a 'construction library' protocol | |

+ Material Type Attribute Checks
+ Characteristic Attribute Checks

## Labeled Extract Node Checks

|Ref |Modality|Type|Title|Details|
|----|--------|----|-----|-----------|
|LE01|warning|HTS|There are should not be any `Labeled Extract` nodes in HTS experiments | |
|LE02|**error**|MA|Name of a labeled extract node must not be empty | |
|LE03|warning|MA|A labeled extract node should have non empty `Material Type` attribute | |
|LE04|**error**|MA|A label extract node must have `Label` attribute node | |
|LE05|warning|MA|Name of `Label` attribute should not be empty | |
|LE06|warning|MA|A labeled extract node (if it's not a root node) should be described by a protocol | |
|LE07|warning|MA|Number of unique labels in a experiment should not be greater than the number of channels, where the number of channels is `max.of(number of unique incoming labels).through(all assay/hybridization nodes)` (for multi-channel microarray experiments only) | |

+ Material Type Attribute Checks
+ Characteristic Attribute Checks
+ Label Attribute Checks

## Material Type Attribute Checks

|Ref |Modality|Type|Title|Details|
|----|--------|----|-----|-----------|
|MT01|warning|All|Name of `Material Type` attribute node should not be empty | |
|MT02|warning|All|Value of `Material Type >> Term Source REF` should not be empty | |
|MT03|**error**|All|Value of `Material Type >> Term Source REF` must be a valid term source reference (declared in IDF)| | 

## Characteristic Attribute Checks

|Ref |Modality|Type|Title|Details|
|----|--------|----|-----|-----------|
|CA01|warning|All|Name of `Characteristics` attribute node should not be empty | |
|CA02|warning|All|Value of `Characteristics >> Term Source REF` should not be empty | |
|CA03|warning|All|Value of `Characteristics >> Term Source REF` should be a valid term source reference (declared in IDF) | |
|CA07|warning|All|There probably should be a corresponding `Factor Value` node for a variable characteristic | | 

+ Unit Attribute Checks

## Unit Attribute Checks
|Ref |Modality|Type|Title|Details|
|----|--------|----|-----|-----------|
|UA01|warning|All|Name of `Characteristics >> Unit` attribute node should not be empty | |
|UA02|warning|All|Value of `Characteristics >> Unit >> Term Source REF` should not be empty | |
|UA03|warning|All|Value of `Characteristics >> Unit >> Term Source REF` should be a valid term source reference (declared in IDF) | |

## Label Attribute Checks

|Ref |Modality|Type|Title|Details|
|----|--------|----|-----|-----------|
|L01|warning|MA|Value of `Label >> Term Source REF` should not be empty | |
|L02|**error**|MA|Value of `Label >> Term Source REF` must be a valid source reference (declared in IDF) | |

## Protocol Node Checks

|Ref |Modality|Type|Title|Details|
|----|--------|----|-----|-----------|
|PN01|**error**|All|A protocol node must have non empty name | |
|PN02|warning|All|A protocol node should have non empty `Date` attribute value | |
|PN03|**error**|All|Non empty `Date` attribute value must be in YYYY-MM-DD format | |
|PN04|warning|All|A protocol node should have non empty `Term Source REF` attribute value | |
|PN05|**error**|All|A protocol node must have valid `Term Source REF` attribute value (declared in IDF) | |
|PN06|warning|MA|A protocol node should have non empty `Performer` attribute value | |
|PN06|**error**|HTS|A protocol node should have non empty `Performer` attribute value | |
|PN07|warning|All|If the list of `Parameter Value` attributes of a protocol node is not empty, then its elements should not be empty | |

+ Parameter Value Attribute Checks

## Parameter Value Attribute Checks

|Ref |Modality|Type|Title|Details|
|----|--------|----|-----|-----------|
|PV01|warning|All|Name of `Parameter Value` attribute node should not be empty | |
|PV02|warning|All|Name of `Parameter Value >> Unit` attribute node should not be empty | |

+ Unit Attribute Checks

## Factor Value Attribute Checks

|Ref |Modality|Type|Title|Details|
|----|--------|----|-----|-----------|
|FV01|warning|All|Name of `Factor Value` attribute node should not be empty | |
|FV02|warning|All||Value of `Factor Value >> Term Source REF` should not be empty | |
|FV03|warning|All|Value of `Factor Value >> Term Source REF` should be a valid term source reference (declared in IDF) | |
|FV07|**error**|All|Experimental factors must have variable values. If values of experimental factor types 'compound' or 'irradiate' do not vary check that the "corresponding" experimental factor type 'dose' vary | | 

+ Unit Attribute Checks

## Assay Node Checks
|Ref |Modality|Type|Title|Details|
|----|--------|----|-----|-----------|
|AS01|**error**|All|Name of an assay node must not be empty | |
|AS02|**error**|All|An assay node must have a `Technology Type` attribute node | |
|AS03|**error**|MA|If `Technology Type` value = 'array assay' then incoming nodes must be `Labeled Extract` nodes only | |  
|AS04|**error**|MA|If `Technology Type` value = 'array assay' then incoming `Labeled Extract` nodes must have distinct labels | | 
|AS05|**error**|HTS|An assay node must be described by a 'sequencing' protocol | |

+ Technology Type Attribute Checks

## Technology Type Attribute Checks

|Ref |Modality|Type|Title|Details|
|----|--------|----|-----|-----------|
|TT01|**error**|All|Name of a `Technology Type` attribute node must not be empty | |
|TT02|warning|All|Value of a `Technology Type >> Term Source REF` should not be empty | |
|TT03|warning|All|Value of a `Technology Type >> Term Source REF` should be a valid term source reference (declared in IDF) | |

## Scan Node Checks

|Ref |Modality|Type|Title|Details|
|----|--------|----|-----|-----------|
|SC01|warning|All|Name of a scan node should be non empty | |
|SC02|**error**|HTS|List of scan nodes must be non empty | |

## Normalization Node Checks

|Ref |Modality|Type|Title|Details|
|----|--------|----|-----|-----------|
|NN01|warning|All|Name of a normalization node should not be empty ||

## Array Design Attribute Checks

|Ref |Modality|Type|Title|Details|
|----|--------|----|-----|-----------|
|AD04|**error**|HTS|There are must not be any array design nodes in HTS experiment ||
|AD01|**error**|All|Name of an array design node must not be empty ||
|AD02|warning|All|An array design node should have non empty `Term Source REF` attribute value ||
|AD03|warning|All|An array design node should have valid `Term Source REF` attribute value (declared in IDF) ||

## Array Data Node Checks

|Ref |Modality|Type|Title|Details|
|----|--------|----|-----|-----------|
|DA01|**error**|All|Name of an array data node must not be empty ||
|DA02|**error**|All|Name of an array data node must be a valid file location ||
|DA03|**error**|All|An array node should be described by a protocol ||

## Derived Array Data Checks

|Ref |Modality|Type|Title|Details|
|----|--------|----|-----|-----------|
|DDA01|**error**|All|Name of a derived array data node must not be empty ||
|DDA02|**error**|All|Name of a derived array data node must be a valid file location ||
|DDA03|warning|All|A derived array data node should be described by a protocol ||

## Array Data Matrix Node Checks

|Ref |Modality|Type|Title|Details|
|----|--------|----|-----|-----------|
|DM01|**error**|All|Name of an array data matrix node must not be empty ||
|DM02|**error**|All|Name of an array data matrix node must must be a valid file location ||
|DM03|**error**|All|All node names (Source or Sample or Extract or Labeled Extract or Hybridization or Assay) that are mapped by a data matrix file must be within column names of the matrix||
|DM04|warning|All|Values of columns 'value', 'Value', 'VALUE', 'Signal', 'signal', 'ratio' should be numeric || Warning||
|DM05|warning|All|All data matrix values should be non empty ||
|DM06|warning|All|An array data matrix node should be described by a protocol ||

## Derived Array Data Matrix Node Checks

|Ref |Modality|Type|Title|Details|
|----|--------|----|-----|-----------|
|DDM01|**error**|All|Name of a derived array data matrix node must not be empty ||
|DDM02|**error**|All|Name of a derived array data matrix node must be a valid file location ||
|DDM03|**error**|All|All node names (Source or Sample or Extract or Labeled Extract or Hybridization or Assay) that are mapped by a data matrix file must be within column names of the matrix||||
|DDM04|warning|All|Values of columns 'value', 'Value', 'VALUE', 'Signal', 'signal', 'ratio' should be numeric ||
|DDM05|warning|All|All data matrix values should be non empty ||
|DDM06|warning|All|A derived array data matrix node should be described by a protocol ||
