# About OdeNet

OdeNet is a contribution to the Global WordNet developed at the [Hochschule Darmstadt](https://ikum.mediencampus.h-da.de/), Germany by Prof. Dr. Melanie Siegel. It is a comparatively young project and is still under development. Work in progress includes checking and correction of synsets (synonym sets) and ili links (links to the multilingual concepts) and adding German definitions.

The first version of OdeNet was created completely automatically, based on two existing resources: [OpenThesaurus](https://www.openthesaurus.de/) and the Open Multilingual WordNet English (http://compling.hss.ntu.edu.sg/omw/) which in turn is based on the Princeton WordNet of English (PWN). Cf. [Ein deutscher Beitrag zur "Multilingual Open WordNet Initiative"](http://www.ontologenkreis.org/docs/2018-01/201801_OdeNet.pdf) (PDF, in German).

# Getting started

OdeNet can be downloaded as a zip-archive containing an xml file (deWordNet.xml) from [GitHub](https://github.com/hdaSprachtechnologie/odenet). The xml file is in [WordNet LMF-Format](https://globalwordnet.github.io/schemas/). You can use the converter at http://server1.nlp.insight-centre.org/gwn-converter/ to convert the data to RDF. Create an Ontolex project in VocBench3 and import the RDF file.  
