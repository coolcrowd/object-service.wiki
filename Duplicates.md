Duplicates
==========

CrowdControl tries to identify duplicates among the submitted answers. We avoid paying for and rating the duplicated answer.

Detection of duplicates
-----------------------

Duplicates are identified based on a hash comparison among all answers of an experiment,  
thus duplicates are only experiment local.

After an answer has been submitted, a hash value will be calculated based on its type and compared to the hashes of all other answers of the same experiment.  

If two hashes are very similar, the newer answer is considered being a duplicate. 
The quality of the duplicate is set to zero and it is marked with a duplicate flag.  

CrowdControl won't show duplicates to workers in the rating view, furthermore duplicates do not count to the
number of required answers of an experiment. Additionally, duplicates are grayed out in the control-ui.


