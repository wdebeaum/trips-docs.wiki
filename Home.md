# TRIPS documentation

Work in progress!

## Getting the Parser

We have many different TRIPS systems that include the parser with different settings and other modules. Some of them are:

 - step
 - cogent
 - drum
 - bob
 - cabot
 - musica
 - cwms

### github

    git clone https://github.com/wdebeaum/$TRIPS_SYSTEM.git

### CVS

You can only do this if you have an account on our CVS server.

    cvs -d $USER@trips.cs.rochester.edu:/p/cvs/trips checkout -P $TRIPS_SYSTEM

## Using Texttagger
See TextTagger documentation at `src/TextTagger/docs/README.xhtml` in any TRIPS checkout.

## Using the Parser
### web APIs
 - [web parser index](http://trips.ihmc.us/parser/)
 - [web API documentation](http://trips.ihmc.us/parser/api.html)
 - [LF documentation](http://trips.ihmc.us/parser/LF%20Documentation.pdf)
 - [WebParser component](https://github.com/wdebeaum/WebParser)

## Customizing the Parser
### key parameters  
### domain sense preferences  
### domain specific lexicon
### stop list (?)  But we only have a central stoplist.  
### Using your own preprocessing

## Using TRIPS for Information Extraction 
### ontology mapping tool
 - [tool](http://trips.ihmc.us/ontology-mapper/ontology-mapper.html)
 - [README](http://trips.ihmc.us/ontology-mapper/doc/README.html)

### extraction rules  


## The TRIPS Ontology
### ontology documentation (we don't have one!)  
### online browsers
 - [original](http://www.cs.rochester.edu/research/trips/lexicon/browse-ont-lex.html)
 - [DSL](http://www.cs.rochester.edu/research/trips/lexicon/dsl/ONT::root.xml)

### downloads in various formats

We have several XML versions of the TRIPS ontology (and lexicon):

 - The files behind the [DeepSemLex](https://github.com/wdebeaum/DeepSemLex) (DSL) version of the ontology browser, e.g. [ONT::geographic-region](http://www.cs.rochester.edu/research/trips/lexicon/dsl/ONT%3A%3Ageographic-region.xml). These include both ontology and lexicon data, but are organized by ONT type only (there are no W::\*.xml files in this set). They include information on inherited ONT types, up to the root of our hierarchy, in each file.
 - [One big DSL XML file for the whole ontology](http://www.cs.rochester.edu/research/trips/lexicon/dsl/trips-ont-dsl.xml). This has only the ontology, no lexicon, but includes all of the ONT types in one file, in more or less the same format as the individual DSL ONT type XML files.
 - The old non-DSL lex/ont browser files, e.g. [W::word](http://www.cs.rochester.edu/research/trips/lexicon/data/W%3A%3Aword.xml) and [ONT::geographic-region](http://www.cs.rochester.edu/research/trips/lexicon/data/ONT%3A%3Ageographic-region.xml). These are in a different XML format that predates DSL and was developed specifically for the lex/ont browser. The W::\*.xml files therefore include the list of words under the same ONT type, and the list of ancestor ONT types, for each ONT type the word is in. The ONT::\*.xml files only have information on that specific ONT type, including its semantic features, arguments, children, words, and
WordNet mappings.
 - The corresponding [one big ontology file](http://www.cs.rochester.edu/research/trips/lexicon/data/TRIPS-ontology.xml). This has just the ONT types, their wordnet mappings, and words (no
arguments or features). The nesting of the <ONTTYPE> elements reflects the type hierarchy.

All of the above are automatically made every night at 1:41 AM (sqrt(2) o'clock), when the URCS-hosted web tools (including the lex/ont browsers) are updated. The automatic update also pushes these files to [mrmechko/flaming-tyrion](https://github.com/mrmechko/flaming-tyrion), after renaming them to replace "::" with "_":

In the past we have also made an OWL/XML version of the ontology, but
we've been moving away from OWL.

## Knowledge Representations
### AKRL
### EKB

## Dialogue Management
### CPSA flowchart
### CPS acts google doc  
### abstract task representation

## Testing 
### test scripts/data (?)  Sentences and dialogues we test before updates  
### simulation based testing

## Publications
