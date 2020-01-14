# The TRIPS Ontology
## ontology documentation (we don't have one!)  
## online browsers
 - [original lex/ont browser](http://www.cs.rochester.edu/research/trips/lexicon/browse-ont-lex.html). This shows you ONT types and words defined in TRIPS itself.
 - [TRIPS+WN lex/ont browser](http://trips.ihmc.us/parser/cgi/lex-ont). This additionally shows you WordNet synsets and senses grafted onto the TRIPS ontology where we have mappings for them. Slower than the others since its responses are generated on-demand.
 - [DSL ont browser](http://www.cs.rochester.edu/research/trips/lexicon/dsl/ONT::root.xml). An alternative ontology browser built using the [DeepSemLex](https://github.com/wdebeaum/DeepSemLex) library and its XML format.

## downloads in various formats

We have several XML versions of the TRIPS ontology (and lexicon):

 - The files behind the DSL version of the ontology browser, e.g. [ONT::geographic-region](http://www.cs.rochester.edu/research/trips/lexicon/dsl/ONT%3A%3Ageographic-region.xml). These include both ontology and lexicon data, but are organized by ONT type only (there are no W::\*.xml files in this set). They include information on inherited ONT types, up to the root of our hierarchy, in each file.
 - [One big DSL XML file for the whole ontology](http://www.cs.rochester.edu/research/trips/lexicon/dsl/trips-ont-dsl.xml). This has only the ontology, no lexicon, but includes all of the ONT types in one file, in more or less the same format as the individual DSL ONT type XML files.
 - [One even bigger, but zipped, DSL XML file for the whole ontology, with inheritance precomputed](http://www.cs.rochester.edu/research/trips/lexicon/dsl/trips-ont-dsl-inh.zip). This is like the above, except features and roles of ancestor ONT types are also included in their descendants where appropriate. The Lisp-format version is also included in the zip file.
 - The old non-DSL lex/ont browser files, e.g. [W::word](http://www.cs.rochester.edu/research/trips/lexicon/data/W%3A%3Aword.xml) and [ONT::geographic-region](http://www.cs.rochester.edu/research/trips/lexicon/data/ONT%3A%3Ageographic-region.xml). These are in a different XML format that predates DSL and was developed specifically for the lex/ont browser. The W::\*.xml files therefore include the list of words under the same ONT type, and the list of ancestor ONT types, for each ONT type the word is in. The ONT::\*.xml files only have information on that specific ONT type, including its semantic features, arguments, children, words, and
WordNet mappings.
 - The corresponding [one big ontology file](http://www.cs.rochester.edu/research/trips/lexicon/data/TRIPS-ontology.xml). This has just the ONT types, their wordnet mappings, and words (no
arguments or features). The nesting of the <ONTTYPE> elements reflects the type hierarchy.

All of the above are automatically made every night at 1:41 AM (sqrt(2) o'clock), when the URCS-hosted web tools (including the lex/ont browsers) are updated. The automatic update also pushes these files to [mrmechko/flaming-tyrion](https://github.com/mrmechko/flaming-tyrion), after renaming them to replace "::" with "_":

We also have a new [OWL (Manchester syntax) version of the TRIPS ontology](http://www.cs.rochester.edu/research/trips/lexicon/data/trips-ont.omn). This has the ONT types, their semantic roles, and required semantic features. It has only the ontology, not the lexicon. And unlike previous OWL versions of the TRIPS ontology, it does not include annotations for semantic feature defaults, or other features of LF syntax like indicators and `:start`/`:end` arguments. If you want OWL in XML format (or another format), you can load the Manchester syntax version into Protege and save it in your format of choice.