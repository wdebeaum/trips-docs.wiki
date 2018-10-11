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
TRIPS uses its TextTagger module to preprocess text before sending it to the Parser. If you want to customize this preprocessing (with or without using TextTagger), you should look at the [TextTagger documentation](http://trips.ihmc.us/TextTagger/docs/README.xhtml), specifically [section 5.8, How to write and/or integrate your own tagger in TextTagger](http://trips.ihmc.us/TextTagger/docs/README.xhtml#sec-5.8.).