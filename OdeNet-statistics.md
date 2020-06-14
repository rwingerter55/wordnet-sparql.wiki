Task concerning ILIs:

- Existing ILIs need to be checked for correctness. 
- Add ILIs to concepts that do not have an ILI

FWIW, here are some statistics of items in the database. The download I have installed is about one year old, but I think the counts give an approximate impression. 


function | item | result | percentage | task
-- | -- | -- | -- | --
count | LexicalConcept | 36198 | 100% |  
count | LexicalConcept with ILI | 19802 | 55% | check for correctness
count | LexicalConcept without ILI | 16396 | 45% | add ILI

The next table shows the number of ILIs assigned to multiple concepts. 

function | item | result | percentage
-- | -- | -- | --
count distinct | ILI | 13795 | 100%
count | ILI assigned to multiple concepts | 3712 | 27%
count | ILI assigned to 1 concept | 10083 | 73%
