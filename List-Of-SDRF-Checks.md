## Source Node Checks
|Ref |Modality|Type|Title|Details|
|----|--------|----|-----|-----------|
|SR01|**error**|All|A source node must have name specified | Name of a source node must be non empty |
|SR02|warning|All|A source node should have 'Material Type' attribute specified | A source node should have non empty `MaterialType` attribute |
|SR03|warning|All|A source node should have 'Provider' attribute specified | A source node should have non empty `Provider` attribute | |
|SR04|**error**|All|A source node must have an 'Organism' characteristic specified|A source node must have an `Organism` characteristic (i.e `'[oO]rganism'.matches(node.type) && node.termSource = <NCBI Taxonomy>`)|
|SR05|warning|All|A source node should have more than 2 characteristic attributes | The number of characteristic attributes in source node should be grater than 2 |
|SR07|warning|All|A source node should be described by a protocol| If it's not a root node, it should have incoming protocol nodes |

\+ Material Type Attribute Checks

\+ Characteristic Attribute Checks

## Sample Node Checks
|Ref |Modality|Type|Title|Details|
|----|--------|----|-----|-----------|
|SM01|warning|All|A sample node must have name specified | Name of a sample node should be non empty |
|SM02|warning|All|A sample node should have 'Material Type' attribute specified | A sample node should have non empty `Material Type` attribute |
|SM03|warning|All| A sample node should be described by a protocol| If it's not a root node, it should have incoming protocol nodes |

\+ Material Type Attribute Checks

\+ Characteristic Attribute Checks

## Extract Node Checks
|Ref |Modality|Type|Title|Details|
|----|--------|----|-----|-----------|
|EX01|**error**|All|An extract node must have name specified | Name of an extract node must not be empty |
|EX02|warning|All| An extract node should have 'Material Type' attribute specified | An extract node should have non empty `Material Type` attribute |
|EX03|warning|All|An extract node should be described by a protocol| If it's not a root node, it should have incoming protocol nodes |

\+ Material Type Attribute Checks

\+ Characteristic Attribute Checks

## Labeled Extract Node Checks
|Ref |Modality|Type|Title|Details|
|----|--------|----|-----|-----------|
|LE01|**error**|HTS|There are must not be any Labeled Extract nodes in HTS experiments | |
|LE02|**error**|MA|A labeled extract node must have name specified|Name of a labeled extract node must be non empty|
|LE03|warning|MA|A labeled extract node should have 'Material Type' attribute specified|A labeled extract node should have non empty `Material Type` attribute |
|LE04|**error**|MA|A labeled extract node must have 'Label' attribute specified|A labeled extract node must have non empty `Label` attribute |
|LE05|warning|MA|A labeled extract node (if it's not a root node) should be described by a protocol | |

\+ Material Type Attribute Checks

\+ Characteristic Attribute Checks

\+ Label Attribute Checks

## Material Type Attribute Checks
|Ref |Modality|Type|Title|Details|
|----|--------|----|-----|-----------|
|MT01|warning|All|A material type attribute should have name specified | Name of `Material Type` attribute node should not be empty |
|MT02|warning|All|A material type attribute should have term source specified | Value of `Material Type >> Term Source REF` should not be empty |
|MT03|**error**|All|Term source of a material type attribute must be defined in IDF|Value of `Material Type >> Term Source REF` must be a valid term source reference (declared in IDF)| 

## Characteristic Attribute Checks
|Ref |Modality|Type|Title|Details|
|----|--------|----|-----|-----------|
|CA01|warning|All|A characteristic attribute should have name specified | Name of `Characteristic` attribute node should not be empty |
|CA02|warning|All|A characteristic attribute should have term source specified | Value of `Characteristic >> Term Source REF` should not be empty |
|CA03|**error**|All|Term source of a characteristic attribute must be declared in IDF | Value of `Characteristic >> Term Source REF` must be a valid term source reference (declared in IDF) |

\+ Unit Attribute Checks

## Unit Attribute Checks
|Ref |Modality|Type|Title|Details|
|----|--------|----|-----|-----------|
|UA01|warning|All| A unit attribute should have name specified | Name of `Unit` attribute node should not be empty |
|UA02|warning|All| A unit attribute should have term source specified | Value of `Unit >> Term Source REF` should not be empty |
|UA03|**error**|All| Term source of a unit attribute must be declared in IDF | Value of `Unit >> Term Source REF` should be a valid term source reference (declared in IDF) |

## Label Attribute Checks
|Ref |Modality|Type|Title|Details|
|----|--------|----|-----|-----------|
|L01|warning|MA|A label attribute should have name specified| Name of `Label` attribute should be non empty|
|L02|warning|MA|A label attribute should have term source specified | Value of `Label >> Term Source REF` should be non empty |
|L03|**error**|MA|Term source of a label attribute must be defined in IDF| Value of `Label >> Term Source REF` must be a valid source reference (declared in IDF) |

## Protocol Node Checks
|Ref |Modality|Type|Title|Details|
|----|--------|----|-----|-----------|
|PN01|**error**|All|A protocol node must have name specified | A protocol node must have non empty name |
|PN02|warning|All|A protocol node should have date specified | A protocol node should have non empty `Date` attribute value |
|PN03|**error**|All|A protocol's date must be in 'YYYY-MM-DD' format | Non empty `Date` attribute value must be in YYYY-MM-DD format |
|PN04|warning|All| A protocol node should have term source specified | A protocol node should have non empty `Term Source REF` attribute value |
|PN05|**error**|All| Term source value of a protocol node must be defined in IDF | A protocol node must have valid `Term Source REF` attribute value (declared in IDF) |

\+ Parameter Value Attribute Checks

## Parameter Value Attribute Checks
|Ref |Modality|Type|Title|Details|
|----|--------|----|-----|-----------|
|PV01|warning|All| A parameter value attribute (of a protocol) should have name specified | Name of `Parameter Value` attribute node should not be empty |
|PV02|warning|All| A parameter value attribute (of a protocol) should have unit specified | Name of `Parameter Value >> Unit` attribute node should not be empty |

\+ Unit Attribute Checks

## Factor Value Attribute Checks
|Ref |Modality|Type|Title|Details|
|----|--------|----|-----|-----------|
|FV01|warning|All| A factor value attribute should have name specified | Name of `Factor Value` attribute node should not be empty |
|FV02|warning|All| A factor value attribute should have term source specified | Value of `Factor Value >> Term Source REF` should not be empty |
|FV03|warning|All|Term source of a factor value attribute must be declared in IDF | Value of `Factor Value >> Term Source REF` should be a valid term source reference (declared in IDF) |
 
\+ Unit Attribute Checks

## Assay Node Checks
|Ref |Modality|Type|Title|Details|
|----|--------|----|-----|-----------|
|AS01|**error**|All|An assay node must have name specified | Name of an assay node must be non empty |
|AS02|**error**|All|An assay node must have 'Technology Type' attribute specified | An assay node must have  non empty `Technology Type` attribute |

\+ Technology Type Attribute Checks

## Technology Type Attribute Checks
|Ref |Modality|Type|Title|Details|
|----|--------|----|-----|-----------|
|TT01|**error**|All|Technology type attribute must have name specified | Name of a `Technology Type` attribute node must not be empty |
|TT02|warning|All|Technology type attribute should have term source specified | Value of a `Technology Type >> Term Source REF` should not be empty |
|TT03|warning|All|Term source of a technology type attribute must be defined in IDF | Value of a `Technology Type >> Term Source REF` should be a valid term source reference (declared in IDF) |

## Scan Node Checks
|Ref |Modality|Type|Title|Details|
|----|--------|----|-----|-----------|
|SC01|warning|All|A scan node should have name specified | Name of a scan node should be non empty | |
|SC02|**error**|HTS|An SDRF graph must have at least one scan node | |

## Normalization Node Checks
|Ref |Modality|Type|Title|Details|
|----|--------|----|-----|-----------|
|NN01|warning|All|A normalization node should have a name| Name of a normalization node should be non empty |

## Array Design Attribute Checks
|Ref |Modality|Type|Title|Details|
|----|--------|----|-----|-----------|
|AD04|**error**|HTS|There are must not be any array design attributes in HTS experiment | |
|AD01|**error**|All| An array design attribute must have name specified | Name of an array design node must be non empty |
|AD02|warning|All| An array design should have term source specified | An array design node should have non empty `Term Source REF` attribute value |
|AD03|warning|All| Term source of an array design attribute must be declared in IDF | An array design node should have valid `Term Source REF` attribute value (declared in IDF) |

## Array Data Node Checks
|Ref |Modality|Type|Title|Details|
|----|--------|----|-----|-----------|
|DA01|**error**|All|An array data node must have a name | Name of an array data node must not be empty ||
|DA02|**error**|All|Name of an array data node must be a valid file location | |
|DA03|warning|All|An array data node should be described by a protocol | |

## Derived Array Data Checks
|Ref |Modality|Type|Title|Details|
|----|--------|----|-----|-----------|
|DDA01|**error**|All| A derived array data node must have name specified | Name of a derived array data node must be non empty |
|DDA02|**error**|All|Name of a derived array data node must be a valid file location| |
|DDA03|warning|All|A derived array data node should be described by a protocol ||

## Array Data Matrix Node Checks
|Ref |Modality|Type|Title|Details|
|----|--------|----|-----|-----------|
|DM01|**error**|All|An array data matrix node must have name specified | Name of an array data matrix node must be non empty |
|DM02|**error**|All|Name of an array data matrix node must be valid file location ||
|DM03|warning|All|An array data matrix node should be described by a protocol ||

## Derived Array Data Matrix Node Checks
|Ref |Modality|Type|Title|Details|
|----|--------|----|-----|-----------|
|DDM01|**error**|All|A derived array data matrix node must have name specified | Name of a derived array data matrix node must be non empty |
|DDM02|**error**|All|Name of derived data matrix node must be valid file location ||
|DDM03|warning|All|A derived array data matrix node should be described by protocol ||
