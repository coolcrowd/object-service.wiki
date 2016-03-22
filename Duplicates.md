Duplicates
==========

CrowdControl tries to identify duplicates among the submitted answers.

The goal is to avoid paying and rating the duplicated answer.

Detection of duplicates
-----------------------

Duplicates are identified based on a hash comparison among all answers of an experiment,  
thus duplicates are only experiment local.

After an answer has been submitted a hash value will be calculated based on its type and compared to the hashes of all other answers of the same experiment.  
If two hashes are very similar, the newer answer is considered being a duplicate. 
The duplicate's quality is set to zero and it is marked with a duplicate flag.  
CrowdControl won't show duplicates to workers in the rating view, furthermore duplicates do not count to the
number of required answers of an experiment.  
Additionally, duplicates are highlighted in control UI's answers presentation of an experiment.

### Hashing

The hash of a string answer is calculated via a simhash algorithm:  
The answer string is split into ngrams of a certain size, all of which will be hashed using a SHA algorithm. The answer's hash is constructed out of the hashes of the ngrams.

The hash of an image answer is based on the color averages of image segments compared to the image's overall color average.
