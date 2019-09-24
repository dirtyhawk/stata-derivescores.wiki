There are 6 columns:
- ConceptScheme: The identificator of a classification. As is it used as an identificator and a file name (see below) use only letters (a-z, A-Z, case-sensitive), numbers (0-9), hyphen (-) and underscore (_). Stay as close as possible to the official (short) name. Use the underscore to add suffixes for versions or variants.
- labelStyle: Use the label style to differentiate multiple languages (e.g. by a two-letter-code or other other forms like short vs. long, male vs. female or neutral). Examples: en, de_short. Take care that for each label style all concepts (s. below) have to be specfied.
- Concept: The identificator for a concept, a code or a category, e.g. an occupation or an occupational group. As is it used as an identificator use only letters (a-z, A-Z, case-sensitive), numbers (0-9), hyphen (-) and underscore (_). Stay as close as possible to the (official) source of the classification in order to maintain interoperability with other data.
- prefLabel: The preferred label of this concept (within the labelStyle).
- sortorder: Use this sortorder (numeric) to store the (official) order of the categories within the classification. Start with 1.
- prefValue: As the identificator of the category (in column Concept) is not always numeric, but statistical software tends to have numeric values which are labeled, a prefered value can be stored here and is used if one wants to switch from the string to the numeric representation.

Only sortorder and prefValue are numeric. The other columns contain strings and have to be enclosed by quotes.

Variables ConceptScheme, labelStyle, Concept and prefLabel **must** be the first 4 columns in the table; the order of all other variables (sortorder, prefValue) is arbitrary.

The name of the file has to be the content of ConceptScheme, the file name extension has to be "csv".

The file has to comply also to [[Specification for all tables]].

The csv files for classifications can be imported to Stata with `import delimited <file>, encoding(utf8) stringcols(1 2 3 4) numericcols(5 6) case(preserve) clear`.

The names of the columns are inspired by [XKOS](http://www.ddialliance.org/Specification/RDF/XKOS).