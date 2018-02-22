Each classification and crosswalk has to be registered in a table called ConceptSchemes_Correspondences.csv. The table consists of the following columns:
- ConceptScheme: The identificator of the classification as described in [[Specification for classifications]]. If a crosswalk should be registered by this row, this is the identificator of the source classification.
- prefLabel: The label for this ConceptScheme. (Empty if a crosswalk is registered by this row.)
- Correspondence: If a crosswalk should be registered by this row, this is the identificator of the target classification.
- coreContentNote: Description of the classification or the crosswalk. 
- source_overview: URL of the source with additional information.
- source_direct: URL of the used table (deep link).

The file has to comply also to [[Specification for all tables]].  
The file has to be added in file `derivescores.pkg`.