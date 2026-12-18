The `DOCUMENTATION/` directory, located at the root of the portability archive, gathers all the elements that allow the receiving LGC to interpret and integrate the received data autonomously, without any prior exchange with the sending LGC.

This documentation may include, in particular, the files described below.

#### Data dictionary

The data dictionary describes the data exported in a structured proprietary format, for which no public reference specification exists that would allow the receiving LGC to infer its structure and semantics. Data exported in accordance with a CI-SIS profile or a published standard (CDA R2, FHIR, LOINC, etc.) does not require a data dictionary: in this case, the file mapping refers directly to the applicable specifications.

For each data element within its scope, the dictionary covers at least:

- its label and business definition;
- its cardinality;
- its type;
- the associated terminology if it is a coded element (reference terminologies or dictionary of proprietary terminologies);
- the conventions adopted to distinguish entered data, negative data and non-entered data, where the distinction applies;
- whether or not the data belongs to the pivot scope;
- the historical depth.

The format of the data dictionary is free. It must nevertheless be readable without proprietary software and be accompanied by a description of its own structure if that structure is not self-describing.

#### File mapping

The file mapping is centered on the files present in the archive. For each file or file type produced in the archive, it specifies:

- the file name or naming scheme;
- the technical format (CDA R2 L1 or L3, JSON, CSV, ICS, etc.);
- the file encoding;
- the data covered, by reference to the corresponding entries of the data dictionary for a proprietary format, or to the version of the CI-SIS profile for a standardized format;

For files exported in a proprietary format, the mapping also specifies the interpretation rules necessary for their use.

#### Technical schema

For data exported in a structured proprietary format, the sending vendor may provide technical schemas describing the structure of the files concerned (XSD, JSON Schema or equivalent). These schemas constitute, like the data dictionary, an implementation resource for the receiving system: they allow it to understand the organization of the received data and to adapt its processing accordingly. 
As for the data dictionary, files compliant with a CI-SIS profile or a published standard do not require an additional schema: in this case, the file mapping refers to the applicable specifications.

#### Sample set

The sending vendor may provide, for each type of structured document or file present in the archive, an anonymized example illustrating the expected structure and content. This sample set facilitates integration by the receiving system.

#### Configuration parameters

Where certain vendor configuration parameters condition the interpretation, display, processing or production of the exported data, the sending vendor may provide a description of these parameters.

This description allows the receiving vendor to identify application behaviors likely to have an impact on the use of the data and, where applicable, to reconfigure its own system in order to ensure a consistent functional recovery.

The format of this description is free. It must be readable without proprietary software and allow unambiguous identification of the parameters that affect the understanding or processing of the data.
